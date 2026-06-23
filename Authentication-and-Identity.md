# Authentication and Identity

This page specifies how identity, login, and user profiles work across the Djehuti project.

The defining principle: **the research instrument is open by default**. Authentication exists to support administrative actions and an upcoming social-media surface, not to gate the measurement workbench.

---

## 1. Scope

This spec covers:

1. **Djehuti Cyberscope AI+ dashboard** (`src/Djehuti.Dashboard`) — measurement instrument
2. **lagdaemon.com homepage** (`src/Lagdaemon.Web`) — public research site
3. **Social/community surface** (future, separate component — provisional name `src/Lagdaemon.Social`)
4. **Admin functions** — anywhere a privileged action is exposed

It does **not** cover:

- API keys for upstream LLM providers (those stay in browser local storage, never on our backend — see Privacy Policy)
- The F# API's machine-to-machine auth (none required today; the API is reachable from the trusted frontend over HTTPS)

---

## 2. Identity Boundaries

| Surface | Read | Write / Side Effects | Identity Required |
|---|---|---|---|
| Djehuti dashboard (Analyze, Live Lab, MLMCE, Reports, Settings) | open | open (using user's own API keys) | **never** |
| lagdaemon.com homepage | open | n/a | **never** |
| Social — feed, posts, threads | open | n/a for read | **never to read** |
| Social — post, comment, vote, follow, profile-edit | n/a | requires identity | **yes** |
| Admin panel — user management, content moderation, system status | gated | gated | **yes (admin role)** |

**Key consequence:** the dashboard never shows a "Sign In Required" wall. A login link may appear in the header, but it is purely optional and used only to access an account profile if one exists.

---

## 3. Authentication Mechanism

**Provider:** Firebase Authentication
**Method:** Phone number + SMS one-time passcode (OTP)
**Bot protection:** Firebase invisible reCAPTCHA v2

### Why phone-only

- Strong identity anchor (one number, one human in most cases)
- No password storage burden
- No email-deliverability problems
- Matches the established pattern in [KwestKarz-Maintenance](https://github.com/wwestlake/KwestKarz-Maintenance) — same Firebase project conventions, same backend exchange flow, reusable code

### Reference implementation

The KwestKarz-Maintenance repo holds the canonical patterns. Files to mirror:

- `src/react/src/firebase.ts` — Firebase app init from `VITE_FIREBASE_*` env vars
- `src/react/src/AuthContext.tsx` — React context, state machine, Firebase ID token exchange
- `src/react/src/components/LoginScreen.tsx` — phone → OTP two-step flow with invisible reCAPTCHA

Djehuti's implementation will adapt these (not copy verbatim) because Djehuti's auth flow is **optional**, not gating.

---

## 4. Frontend Architecture

### `AuthProvider` and `useAuth`

A React context provider wraps each app that participates in auth. The hook returns:

```ts
type AuthState =
  | { kind: 'anonymous' }                                   // no Firebase user
  | { kind: 'loading' }                                     // Firebase resolving session
  | { kind: 'pending';   firebaseUser; profile }            // signed in, profile not yet complete
  | { kind: 'suspended'; firebaseUser; profile }            // signed in, account blocked
  | { kind: 'active';    firebaseUser; profile }            // signed in, normal use
```

`anonymous` is the default state on every page load. The dashboard renders fully in `anonymous`. The social app renders the feed in `anonymous` but disables write actions.

### Login link (header)

- **Anonymous:** "Sign In" link
- **Active:** avatar + display name button → dropdown with "Profile", "Settings", "Sign Out"
- **Pending:** "Complete Profile" callout
- **Suspended:** "Account Suspended" notice with contact link

### Login flow

1. User clicks "Sign In" → modal opens (not a full-page screen, since auth is optional)
2. Enter phone number with country code → tap "Send code"
3. Invisible reCAPTCHA validates the request
4. Firebase sends SMS
5. User enters OTP → tap "Verify"
6. On success, `AuthContext` calls `POST /api/users/me` with the Firebase ID token to register or fetch the backend profile
7. Modal closes; header updates to show profile menu

A user who only wants to read does not need to see step 1 at all.

---

## 5. Backend Integration

### Token verification

Every authenticated request includes:

```
Authorization: Bearer <Firebase ID token>
```

The F# API verifies the token via the Firebase Admin SDK (planned `Djehuti.Auth` module). On success, the verified `firebaseUid` is the canonical identity for that request.

### Endpoints

| Method | Path | Purpose | Auth |
|---|---|---|---|
| `POST` | `/api/users/me` | Register-or-fetch the caller's profile; creates a row on first call | required |
| `GET`  | `/api/users/me` | Fetch the caller's profile | required |
| `PATCH`| `/api/users/me` | Update editable profile fields | required |
| `DELETE`| `/api/users/me` | Delete the caller's account and associated profile content | required |
| `GET`  | `/api/users/{id}` | Public read of a profile (display name, avatar, public bio) | open |

Social-surface endpoints will be specified in a separate document when that component is scoped.

### Roles

| Role | Granted to | Capabilities |
|---|---|---|
| `anonymous` | implicit, no token | read open surfaces |
| `user` | any verified phone | post / comment / vote on social; edit own profile |
| `admin` | manually promoted in DB | user management, moderation, system actions |

Role is stored on the backend profile row, never derived from the Firebase token. The Firebase token proves *who*; the database row decides *what they can do*.

---

## 6. User Profile Data Model

The phone number is the identity anchor. Everything else is optional and editable by the user.

### Required (set by system)

- `id` — internal UUID
- `firebase_uid` — from verified token
- `phone` — from verified token
- `role` — `user` | `admin`
- `status` — `pending` | `active` | `suspended`
- `created_at`
- `updated_at`

### Optional persona fields (user-editable)

- `display_name` — shown in social posts and the header menu
- `avatar_url` — small image; stored in Firebase Storage or equivalent
- `bio` — short free-form text
- `pronouns`
- `location` — free-text only, not validated
- `external_links` — array of `{label, url}` (e.g. personal site, ORCID, Mastodon)
- `email_address` — for optional notifications only; not used for auth
- `notify_by_email` — boolean

### Privacy and visibility

- `phone` is **never** exposed in public profile reads
- `email_address` is **never** exposed in public profile reads
- Everything else under "Optional persona fields" is public when the profile is referenced from a post

---

## 7. Database Schema

To live in the existing PostgreSQL instance, alongside the dataset tables.

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    firebase_uid    TEXT NOT NULL UNIQUE,
    phone           TEXT NOT NULL UNIQUE,
    display_name    TEXT,
    avatar_url      TEXT,
    bio             TEXT,
    pronouns        TEXT,
    location        TEXT,
    external_links  JSONB DEFAULT '[]'::jsonb,
    email_address   TEXT,
    notify_by_email BOOLEAN NOT NULL DEFAULT FALSE,
    role            TEXT NOT NULL DEFAULT 'user'    -- 'user' | 'admin'
                    CHECK (role IN ('user', 'admin')),
    status          TEXT NOT NULL DEFAULT 'active'  -- 'pending' | 'active' | 'suspended'
                    CHECK (status IN ('pending', 'active', 'suspended')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_users_firebase_uid ON users(firebase_uid);
```

Future social tables (posts, comments, follows, votes) will FK to `users.id`.

---

## 8. Firebase Project Configuration

### Environment variables (frontend, all apps)

```
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

These are not secrets — they are public Firebase project identifiers safe to ship in client bundles.

### Environment variables (backend)

```
FIREBASE_PROJECT_ID=
FIREBASE_SERVICE_ACCOUNT_JSON=   # base64-encoded service account key, kept in GitHub Secrets
```

The service account key **is** secret and must never be committed.

### Firebase console setup checklist

1. Create or reuse a Firebase project (likely a fresh `djehuti` project, separate from KwestKarz)
2. Enable Authentication → Sign-in methods → **Phone**
3. Add `lagdaemon.com` and the local dev hosts to **Authorized domains**
4. Configure quota and billing (phone SMS has a per-month free tier; budget alerts required)
5. Configure App Check (reCAPTCHA v3) on the project to discourage automated abuse
6. Generate a service account key for the backend; store the JSON in GitHub Secrets

---

## 9. Operational Concerns

- **SMS cost** — phone OTP costs money per send. App Check + a server-side rate limit on `/api/users/me` reduce exposure.
- **Recovery** — phone number changes mean the user loses access. Document a manual admin path: contact `wwestlake@lagdaemon.com`, prove identity, admin updates `firebase_uid` and `phone`.
- **Account deletion** — `DELETE /api/users/me` must also call Firebase Admin's `deleteUser` so the Firebase auth record is removed.
- **Audit** — every admin-only action writes a row to an `admin_audit_log` table (out of scope here, but reserve the name).

---

## 10. Phasing

This spec is intentionally broader than the next implementation step. Recommended order:

1. **Phase 1 — Identity scaffolding** (no user-visible surface)
   - Firebase project + env vars wired into `Lagdaemon.Web`
   - Backend `users` table + `POST/GET/PATCH /api/users/me`
   - `AuthContext` + `LoginModal` components live but not yet linked from any header
2. **Phase 2 — Optional login on lagdaemon.com**
   - "Sign In" link appears in the homepage nav
   - Profile menu when signed in
   - Profile-edit page
3. **Phase 3 — Admin panel** (separate route, role-gated)
   - User list, suspend/restore, role assignment
4. **Phase 4 — Social surface** (new component)
   - Public read feed (anonymous-readable)
   - Authenticated post / comment / vote
   - Profile pages public

The Djehuti dashboard itself is touched by **none** of these phases — it stays login-free.

---

## 11. Open Questions

These need a decision before Phase 1 starts:

1. **Firebase project boundary** — share the KwestKarz Firebase project, or a fresh one for Djehuti? (Fresh is cleaner for billing, quotas, audit; shared is one less console to manage.)
2. **Avatar storage** — Firebase Storage (matches the auth stack) or a `media` table + S3-style bucket already on the EC2 host?
3. **Phone number formatting** — accept any E.164 or whitelist a country list?
4. **Username/handle** — do we need a separate `@handle` field for social mentions, or is `display_name` enough? (Mastodon-style `@handle` is more robust against display-name collisions.)

---

## See also

- [[Privacy Policy]] (TBD as wiki page; currently in `Lagdaemon.Web` modal)
- [[Acceptable Use Policy]] (TBD as wiki page; currently in `Lagdaemon.Web` modal)
- [[System Architecture]]
- [[Backend API]]
