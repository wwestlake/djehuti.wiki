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

**Methods:**
1. Email + password (bcrypt or Argon2 hash stored in database)
2. OAuth via Google
3. OAuth via GitHub

**Session:** JWT stored in `HttpOnly` secure cookie; can be sent with `SameSite=Lax`

**Bot protection on signup:** hCaptcha (required on the `/register` form)

### Why this approach

- **Email + password:** straightforward, no third-party dependencies for the core login path
- **OAuth:** convenience for users with existing Google or GitHub accounts; reduces password fatigue
- **No Firebase:** eliminates one more SaaS dependency; full control over user data and credentials in our PostgreSQL instance
- **JWT in HttpOnly cookie:** stateless backend, immune to XSS cookie theft (browser cannot access), works across subdomains and separate frontends

---

## 4. Frontend Architecture

### `AuthProvider` and `useAuth`

A React context provider wraps each app that participates in auth. The hook returns:

```ts
type AuthState =
  | { kind: 'anonymous' }                                   // no user logged in
  | { kind: 'loading' }                                     // checking session on load
  | { kind: 'pending';   user }                             // logged in, profile incomplete
  | { kind: 'suspended'; user }                             // logged in, account blocked
  | { kind: 'active';    user }                             // logged in, normal use
```

`anonymous` is the default state on every page load. The dashboard renders fully in `anonymous`. The social app renders the feed in `anonymous` but disables write actions.

The JWT is read from the cookie automatically on page load; no manual token management needed.

### Login link (header)

- **Anonymous:** "Sign In" link
- **Active:** avatar + display name button → dropdown with "Profile", "Settings", "Sign Out"
- **Pending:** "Complete Profile" callout
- **Suspended:** "Account Suspended" notice with contact link

### Login flow (email + password)

1. User clicks "Sign In" → modal opens (not a full-page screen, since auth is optional)
2. Click "Email" tab → enter email + password → tap "Sign In"
3. On success, JWT cookie is set; `AuthContext` polls for the new session and updates state
4. Modal closes; header updates to show profile menu

### OAuth flow (Google or GitHub)

1. User clicks "Google" or "GitHub" button
2. Browser redirects to `POST /api/auth/google/authorize` or `/api/auth/github/authorize` (backend generates authorization URL)
3. Backend returns redirect URL; frontend navigates to the provider
4. Provider redirects back to `https://lagdaemon.com/auth/callback?code=...&state=...`
5. Frontend calls `POST /api/auth/callback` with the code; backend exchanges it for a JWT
6. JWT cookie is set, user is logged in
7. Browser back to homepage; `AuthContext` sees the new session

A user who only wants to read does not need to see any of step 1 at all.

---

## 5. Backend Integration

### JWT verification

Every authenticated request includes the JWT in a cookie (automatic, handled by browser). The F# API extracts it, verifies the signature, and checks expiration. On success, the verified claims include `userId` and `role`.

**Token shape** (claims):
```json
{
  "sub": "user-id-uuid",
  "email": "user@example.com",
  "display_name": "Alice",
  "role": "user",
  "iat": 1719100000,
  "exp": 1719103600
}
```

**Lifetime:** 1 hour (short); on expiration, frontend automatically calls `POST /api/auth/refresh` to get a new token without requiring re-login. Refresh tokens (longer-lived) are issued separately and also stored in `HttpOnly` cookies.

### Endpoints

| Method | Path | Purpose | Auth |
|---|---|---|---|
| `POST` | `/api/auth/register` | Register a new email+password account | open |
| `POST` | `/api/auth/login` | Exchange email+password for JWT | open |
| `POST` | `/api/auth/logout` | Invalidate the session (clear token) | required |
| `POST` | `/api/auth/refresh` | Refresh an expired JWT | required (via refresh token) |
| `POST` | `/api/auth/google/authorize` | Get authorization URL for Google OAuth | open |
| `POST` | `/api/auth/github/authorize` | Get authorization URL for GitHub OAuth | open |
| `POST` | `/api/auth/callback` | Handle OAuth redirect from provider | open |
| `POST` | `/api/auth/verify-email` | Confirm email address via link | open |
| `POST` | `/api/auth/password-reset` | Initiate password reset (send email) | open |
| `POST` | `/api/users/me` | Fetch / update the caller's profile | required |
| `GET`  | `/api/users/{id}` | Public read of a profile | open |

Social-surface endpoints will be specified in a separate document when that component is scoped.

### Roles

| Role | Granted to | Capabilities |
|---|---|---|
| `anonymous` | implicit, no token | read open surfaces |
| `user` | any registered email or OAuth account | post / comment / vote on social; edit own profile |
| `admin` | manually promoted in DB | user management, moderation, system actions |

Role is stored on the backend profile row, never derived from the JWT token. The JWT token proves *who*; the database row decides *what they can do*.

---

## 6. User Profile Data Model

### Required (set by system)

- `id` — internal UUID
- `email` — unique; used as login identifier for email+password accounts
- `email_verified_at` — timestamp of when email was confirmed; NULL if unverified
- `password_hash` — bcrypt or Argon2 hash; NULL for OAuth-only accounts
- `role` — `user` | `admin`
- `status` — `pending` | `active` | `suspended`
- `created_at`
- `updated_at`

### Optional persona fields (user-editable)

- `display_name` — shown in social posts and the header menu
- `avatar_url` — small image; stored in Firebase Storage or on-server media bucket
- `bio` — short free-form text
- `pronouns`
- `location` — free-text only, not validated
- `external_links` — array of `{label, url}` (e.g. personal site, ORCID, Mastodon)
- `notify_by_email` — boolean

### Privacy and visibility

- `email` is **never** exposed in public profile reads
- Everything else under "Optional persona fields" is public when the profile is referenced from a post
- `email_verified_at`, `password_hash`, `role`, `status` are always private

---

## 7. External Identity Linking

The `user_identities` table links a local `users` row to external OAuth providers:

```sql
CREATE TABLE user_identities (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    provider        TEXT NOT NULL  -- 'google', 'github'
    subject_id      TEXT NOT NULL  -- provider's stable user ID
    email           TEXT,           -- from provider, may differ from users.email
    display_name    TEXT,           -- from provider
    avatar_url      TEXT,           -- from provider
    linked_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    UNIQUE (provider, subject_id)
);
```

This allows:
- A single user to link multiple OAuth providers
- Account recovery (if a user signs up with Google, then later with GitHub, they can link both to the same profile)
- Pre-filling profile fields on first signup (pull `display_name` and `avatar_url` from the provider)

---

## 8. Database Schema

To live in the existing PostgreSQL instance, alongside the dataset and social tables.

```sql
CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email               TEXT NOT NULL UNIQUE,
    email_verified_at   TIMESTAMPTZ,
    password_hash       TEXT,  -- NULL if OAuth-only
    display_name        TEXT,
    avatar_url          TEXT,
    bio                 TEXT,
    pronouns            TEXT,
    location            TEXT,
    external_links      JSONB DEFAULT '[]'::jsonb,
    notify_by_email     BOOLEAN NOT NULL DEFAULT FALSE,
    role                TEXT NOT NULL DEFAULT 'user'
                        CHECK (role IN ('user', 'admin')),
    status              TEXT NOT NULL DEFAULT 'active'
                        CHECK (status IN ('pending', 'active', 'suspended')),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_identities (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    provider        TEXT NOT NULL,  -- 'google', 'github'
    subject_id      TEXT NOT NULL,  -- provider's stable user ID
    email           TEXT,
    display_name    TEXT,
    avatar_url      TEXT,
    linked_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    UNIQUE (provider, subject_id),
    INDEX idx_user_provider (user_id, provider)
);

CREATE TABLE email_verification_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token           TEXT NOT NULL UNIQUE,
    expires_at      TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE password_reset_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token           TEXT NOT NULL UNIQUE,
    expires_at      TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_user_identities_user_id ON user_identities(user_id);
CREATE INDEX idx_email_verification_tokens_user_id ON email_verification_tokens(user_id);
CREATE INDEX idx_password_reset_tokens_user_id ON password_reset_tokens(user_id);
```

---

## 9. Email Configuration

The backend sends transactional emails (verification, password reset) via lagdaemon.com's existing email system. Configuration:

```
SMTP_HOST=
SMTP_PORT=
SMTP_USERNAME=
SMTP_PASSWORD=
SMTP_FROM_ADDRESS=noreply@lagdaemon.com
```

These go into the systemd service environment and GitHub Secrets (for CI).

Email templates:
- **Email verification** — "Click here to confirm your address" (link to `/auth/verify-email?token=...`)
- **Password reset** — "Click here to set a new password" (link to `/auth/password-reset-form?token=...`)

---

## 10. OAuth Configuration

### Google OAuth

1. Create or reuse a Google Cloud project at [console.cloud.google.com](https://console.cloud.google.com)
2. Enable the "Google+ API"
3. Create OAuth 2.0 credentials (type: Web application)
   - Authorized JavaScript origins: `https://lagdaemon.com`, `http://localhost:5180`
   - Authorized redirect URIs: `https://lagdaemon.com/auth/callback`, `http://localhost:5180/auth/callback`
4. Store client ID and secret in GitHub Secrets and `.env.local`:
   ```
   GOOGLE_CLIENT_ID=
   GOOGLE_CLIENT_SECRET=
   ```

### GitHub OAuth

1. Go to GitHub Settings → Developer settings → OAuth Apps
2. Create a new OAuth App
   - Authorization callback URL: `https://lagdaemon.com/auth/callback`
3. Store client ID and secret in GitHub Secrets and `.env.local`:
   ```
   GITHUB_CLIENT_ID=
   GITHUB_CLIENT_SECRET=
   ```

---

## 11. Frontend Environment Variables

```
VITE_HCAPTCHA_SITE_KEY=  # public; embedded in signup form
```

hCaptcha site key is public (it's meant to be in the client bundle). The secret key stays in `.env` on the backend.

---

## 12. Phasing

This spec is intentionally broader than the next implementation step. Recommended order:

1. **Phase 1 — Identity scaffolding** (no user-visible surface)
   - `users`, `user_identities`, `email_verification_tokens`, `password_reset_tokens` tables
   - Email SMTP plumbing
   - JWT generation and verification
   - `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `POST /api/auth/refresh`
   - `POST /api/auth/verify-email`, `POST /api/auth/password-reset`
   - `AuthContext` + `LoginModal` (not yet wired into header)

2. **Phase 2 — Optional login on lagdaemon.com**
   - "Sign In" link in the homepage nav
   - `LoginModal` with Email and OAuth tabs
   - Profile menu when signed in
   - Profile-edit page

3. **Phase 3 — Admin panel** (separate route, role-gated)
   - User list, suspend/restore, role assignment
   - Audit log

4. **Phase 4 — Social surface** (new component)
   - Public read feed (anonymous-readable)
   - Authenticated post / comment / vote
   - Profile pages public

The Djehuti dashboard itself is touched by **none** of these phases — it stays login-free.

---

## 13. Open Questions

These need decisions before Phase 1 starts:

1. **Avatar storage** — Firebase Storage or a separate media bucket on the EC2 host? (Decision #34)
2. **Social handle** — separate `@handle` field for mentions, or `display_name` only? (Decision #36)
3. **Email system details** — what SMTP credentials are configured for lagdaemon.com? (host, port, username, from-address)

---

## See also

- [[Privacy Policy]] (TBD as wiki page; currently in `Lagdaemon.Web` modal)
- [[Acceptable Use Policy]] (TBD as wiki page; currently in `Lagdaemon.Web` modal)
- [[System Architecture]]
- [[Backend API]]
