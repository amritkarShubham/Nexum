# Nexum — Security & Bug Audit

Audit of `apps/backend` (Flask + Socket.IO), `apps/web` (React Router 7) and `apps/mobile` (Expo 54).
Severity: 🔴 critical · 🟠 high · 🟡 medium · ⚪ low.

---

## 1. Security loopholes

| # | Sev | Where | Problem | Impact |
|---|-----|-------|---------|--------|
| S1 | 🔴 | `apps/backend/.env`, `apps/web/.env` | Both `.env` files are **committed to git** (Supabase URL + key, Flask `SECRET_KEY`, project token). `.gitignore` lists `.env`, but the files were already tracked. | Anyone with repo access has your DB credentials. **Rotate all keys**, then `git rm --cached` the files. They remain in git history until it is rewritten. |
| S2 | 🔴 | `backend/app.py` (every route) | **No authentication at all.** Every endpoint trusts a `user_id` from the request body or URL. | Anyone can read any user, any couple, or any subscription. |
| S3 | 🔴 | `mobile/src/app/index.jsx` "login" | Login is just `GET /api/users/by-email/<email>`, with no password, OTP or token. | **Account takeover**: type someone's email and you are logged in as them. |
| S4 | 🔴 | `POST /api/subscription/upgrade` | Accepts `{user_id, plan}` from the client with no payment check. | Anyone can upgrade to Eclipse (₹999/mo) for free. |
| S5 | 🔴 | `web/dashboard` plan badge + upgrade banner | `setPlan(upgrade.target)` changes the plan on click with no payment. | The paid tier is unlocked by one click in the UI. |
| S6 | 🟠 | `POST /api/couples/join` | `partner_joined` is broadcast with `socketio.emit(...)` to **every connected client**, not to the couple's room. | Leaks couple IDs and codes to all users. |
| S7 | 🟠 | Socket handlers (`join_call_room`, `chat_message`, `webrtc_*`, `player_action`) | Any socket can join any room name and receives all of that room's traffic. There is no check that the user belongs to the couple. | Anyone can eavesdrop on chat or call signalling, or inject messages. |
| S8 | 🟠 | Couple codes `NX-XXXXXX` | 24 bits of entropy, no expiry, no rate limiting on `/join`. | Codes can be brute-forced to join a stranger's couple. |
| S9 | 🟠 | `/api/usage/track`, `/api/usage/check` | The client reports its own usage and can skip calling it. | Free-tier limits are not enforced. |
| S10 | 🟡 | `database.py get_couple_by_user` | `or_(f"user1_id.eq.{user_id},...")` interpolates user input into a PostgREST filter. | Filter injection, for example `x,user1_id.neq.null` returns other couples. |
| S11 | 🟡 | `socketio = SocketIO(cors_allowed_origins=CORS_ORIGIN or "*")` | Falls back to `*`, and REST CORS and socket CORS are configured differently. | Cross-site socket hijacking if the env var is missing. |
| S12 | 🟡 | `apps/web/src/app/api/auth/token`, `__create/*` | Leftover "Anything/Create" scaffold routes (Auth.js, Neon, Stripe shims) that the app does not use. | Extra attack surface. `AUTH_URL.startsWith` crashes if the env var is unset. |
| S13 | ⚪ | `__pycache__/*.pyc` committed | Build artefacts are in git. | Noise, and can leak paths. |

## 2. Functional bugs

### Calls (video and voice): currently broken end-to-end
| # | Sev | Where | Problem |
|---|-----|-------|---------|
| B1 | 🔴 | `web/hooks/useVideoCall.js`, `useVoiceCall.js` | Call pages **never emit `join_call_room`**, so signalling sent `to=room` reaches nobody. Calls only "work" if you happened to open Watch Together first. |
| B2 | 🔴 | same | Room is hard-coded to `'test_couple_room'`, so **every couple on the platform shares one room**. |
| B3 | 🔴 | same | Both sides call `startCall()` on mount, so both send offers (offer glare). The second offer replaces the first `RTCPeerConnection` and the call never connects. There is no caller/callee role or ring/accept flow. |
| B4 | 🟠 | same | `toggleMute` / `toggleCamera` set `t.enabled = !isMuted`. When unmuted, that sets `enabled = true` (a no-op), so **the mute button doesn't mute** (logic is inverted). |
| B5 | 🟠 | same | `setCallDuration(d => d + 1)`, but the store setter is `set({ callDuration })`, so it stores a *function*. The timer renders `NaN:NaN`. |
| B6 | 🟠 | same | ICE candidates arriving before `setRemoteDescription` are dropped (errors swallowed). There is no TURN server, so calls fail behind most mobile or corporate NATs. |
| B7 | 🟠 | `useVoiceCall` | The remote stream is never attached to an `<audio>` element, so **you can't hear your partner**. |
| B8 | 🔴 | `mobile/video-call.jsx`, `voice-call.jsx` | **Fake screens**: a timer plus placeholder UI, with no WebRTC or Agora at all. |
| B9 | 🟡 | `lib/agora.js` | Agora is configured (and described in the README) but never used. |

### Auth, onboarding and data
| # | Sev | Where | Problem |
|---|-----|-------|---------|
| B10 | 🔴 | `web/onboarding/page.jsx` | There are **no email or name inputs**. Registration fires automatically with `user@nexum.app` / `You`, so the 2nd web user ever gets `409 user already exists` and onboarding breaks for everyone. |
| B11 | 🔴 | web (all) | `userId` / couple are never persisted (no store, no localStorage). A page refresh loses the session, and the dashboard always shows "You" and "Partner". |
| B12 | 🟠 | web onboarding | The "Skip" button bypasses registration and pairing entirely. |
| B13 | 🟠 | `backend/requirements.txt` | `psycopg2` is missing, so `USE_SUPABASE=false` (the default in `.env.example`) crashes on import. |
| B14 | 🟠 | `web/lib/supabase.js` | Imports `@supabase/supabase-js`, which is not in `web/package.json`. |
| B15 | 🟡 | `database.py join_couple` | A user can join their *own* code (user1 == user2), and a user can create unlimited couples. |
| B16 | 🟡 | `database.py increment_daily_usage` (Supabase path) | Read-then-write race condition, so usage counts are lost under concurrency. |
| B17 | 🟡 | `check_usage_limit` | Streaming limit is `return True  # simplified`, and call-minute limits are never checked. |
| B18 | 🟡 | `date.today()` | Uses server-local date, not UTC or the user's timezone. |

### Chat, mood, games, watch
| # | Sev | Where | Problem |
|---|-----|-------|---------|
| B19 | 🔴 | chat (web + mobile) | **Web and mobile use incompatible payloads**: web sends `{message:{...}}` and reads `data.message`, while mobile sends `{text}` and reads `data.text`. Cross-platform chat shows `undefined`. |
| B20 | 🟠 | chat | Messages are never saved, even though a `messages` table exists. History is hard-coded demo text and is lost on refresh. No typing indicator, despite the README. |
| B21 | 🟠 | dashboard mood | Mood is only stored locally. `mood_update` is never emitted, and the `moods` table is never written. |
| B22 | 🟠 | trivia / truth-or-dare / WYR | **Games are single-player**. Trivia Round 2 has you "guess your partner" by comparing against *your own* Round 1 answers. Nothing is sent over the socket, and the 1-game/day limit is never checked. |
| B23 | 🟡 | watch-together | Sync only reacts to button clicks, not to the native player's play/pause/seek, so it drifts. The 200 ms debounce drops legitimate events. Reactions are not sent to the partner. |
| B24 | 🟡 | `useWatchSync` | `joinedRef` prevents re-joining after a socket reconnect, so sync silently dies after any network blip. |

### Hard-coded and fake data
- `streak: 47`, `daysSinceStart` from `2024-06-15`, the "2yr anniversary" stat, the "Partner answered 2h ago" label, the `RECENT` activity feed, the "Listening to music" status, the chat badge `2`, and `partnerOnline: true` are all hard-coded.
- Mobile default user is `'Alex'`.

## 3. Project and structure issues
- The README describes Node/Express, Capacitor, Vercel and Agora. The code is actually Flask, Expo, React Router and raw WebRTC.
- There are two separate frontends (web plus Expo) with duplicated stores and logic that have already diverged (see B19).
- `apps/web` has about 60 unused dependencies from the scaffolding tool (Stripe, Neon, Three.js, Chakra, Google Maps, argon2…), plus `__create/*` dev shims.
- There are no tests, no CI, and no DB migration tooling. Plain `print()` is used for logging.
- Flask runs on the Werkzeug dev server (`allow_unsafe_werkzeug`), and there is no gunicorn/eventlet worker config for Socket.IO in production.
- `SECRET_KEY` falls back to `os.urandom`, so a random key is generated on every restart (fine today only because it is unused).
