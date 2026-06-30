# User Settings System — Requirements Specification

## 1. Overview

The User Settings System provides a single, unified interface for managing all personal preferences across the Djehuti platform and its sub-applications (Forum, Blog, Papers). Settings are surfaced through a slide-in panel accessible from the profile dropdown on any page. Sub-applications may carry their own contextual "Settings" shortcut that opens the same panel with only the relevant section expanded.

---

## 2. UX Architecture

### 2.1 Entry Points

| Entry Point | Behaviour |
|---|---|
| Profile dropdown → **Settings** | Opens panel with General section active |
| Forum header → **Forum Settings** | Opens panel with Forum section active, all others collapsed |
| Blog header → **Blog Settings** | Opens panel with Blog section active, all others collapsed |
| Papers header → **Papers Settings** | Opens panel with Papers section active, all others collapsed |

### 2.2 Panel Behaviour

- **Presentation**: Right-side slide-in drawer, overlaying the current page with a dimmed backdrop.
- **Width**: 480px on desktop; full-width on mobile.
- **Close**: Click backdrop, press Escape, or click the × button.
- **Sections**: Vertically stacked accordions. When opened from a sub-app shortcut, the target section is expanded and all others are collapsed. When opened from the profile dropdown, General is expanded by default.
- **Save model**: Each section has its own **Save** button. Changes within a section are local until saved. Navigating away from a section with unsaved changes prompts a discard confirmation.

### 2.3 Section Navigation

Sections displayed in order:
1. General
2. Notifications
3. Forum
4. Blog
5. Papers
6. Privacy & Account

---

## 3. Settings Sections & Fields

### 3.1 General

Replaces the standalone profile edit form. Profile page becomes read-only display; editing is done here.

| Field | Type | Notes |
|---|---|---|
| Display Name | Text | Max 80 chars |
| Avatar URL | Text / Upload | URL or file upload |
| Bio | Textarea | Max 500 chars |
| Pronouns | Text | Max 40 chars |
| Location | Text | Max 100 chars |
| External Links | Repeatable URL list | Max 5 links; label + URL pairs |

---

### 3.2 Notifications

#### Email Notifications

| Preference Key | Label | Default |
|---|---|---|
| `email_notify_replies` | Email me when someone replies to a thread I'm watching | false |
| `email_notify_mentions` | Email me when I'm @mentioned | true |
| `email_notify_achievements` | Email me when I earn a badge | true |
| `email_notify_announcements` | Email me platform announcements | false |
| `email_notify_blog_comments` | Email me when someone comments on my blog post | true |
| `email_notify_paper_collaborators` | Email me when a collaborator edits a paper I own | true |

#### In-App Notifications

| Preference Key | Label | Default |
|---|---|---|
| `inapp_notify_replies` | Notify me in-app for thread replies | true |
| `inapp_notify_mentions` | Notify me in-app for @mentions | true |
| `inapp_notify_achievements` | Notify me in-app when I earn a badge | true |
| `inapp_notify_announcements` | Notify me in-app for announcements | true |

---

### 3.3 Forum

| Preference Key | Label | Type | Default |
|---|---|---|---|
| `forum_default_subscription` | Default watch level when I post | Select: watching / tracking / muted | `tracking` |
| `forum_show_bot_posts` | Show AI Persona posts in threads | Toggle | true |
| `forum_show_achievements_on_profile` | Display my earned badges on my public profile | Toggle | true |
| `forum_compact_view` | Use compact thread list (no previews) | Toggle | false |
| `forum_signature` | Post signature appended to all replies | Textarea, max 200 chars | empty |

---

### 3.4 Blog

| Preference Key | Label | Type | Default |
|---|---|---|---|
| `blog_default_visibility` | New post visibility | Select: public / members-only / draft | `public` |
| `blog_autosave_interval` | Draft auto-save interval | Select: 30s / 1min / 5min / off | `1min` |
| `blog_allow_comments` | Allow comments on new posts by default | Toggle | true |
| `blog_comment_notify` | Notify me of new comments via the notification bell | Toggle | true |
| `blog_editor_mode` | Preferred editor | Select: rich / markdown | `rich` |

---

### 3.5 Papers

| Preference Key | Label | Type | Default |
|---|---|---|---|
| `papers_default_visibility` | New paper visibility | Select: public / collaborators-only / private | `private` |
| `papers_collab_notify` | Notify me when a collaborator makes edits | Toggle | true |
| `papers_comment_notify` | Notify me of inline comments on my papers | Toggle | true |
| `papers_show_word_count` | Show live word count in editor | Toggle | true |
| `papers_citation_style` | Default citation format | Select: APA / MLA / Chicago / IEEE | `APA` |

---

### 3.6 Privacy & Account

| Preference Key | Label | Type | Notes |
|---|---|---|---|
| `privacy_show_online_status` | Show my online status to other members | Toggle | Default true |
| `privacy_show_profile_public` | Allow non-members to view my profile | Toggle | Default true |
| `privacy_index_posts` | Allow my posts to appear in search results | Toggle | Default true |
| — | **Change Password** | Action button | Opens inline form |
| — | **Delete Account** | Action button | Requires confirmation + password |

---

## 4. Data Schema

### 4.1 Migration

```sql
CREATE TABLE IF NOT EXISTS user_preferences (
    user_id   UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    prefs     JSONB NOT NULL DEFAULT '{}',
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

All preference keys are stored as a single JSONB document per user. Missing keys resolve to the documented defaults at read time — the table row may be absent for users who have never opened settings.

### 4.2 JSONB Document Shape (example)

```json
{
  "email_notify_replies": false,
  "email_notify_mentions": true,
  "email_notify_achievements": true,
  "email_notify_announcements": false,
  "email_notify_blog_comments": true,
  "email_notify_paper_collaborators": true,
  "inapp_notify_replies": true,
  "inapp_notify_mentions": true,
  "inapp_notify_achievements": true,
  "inapp_notify_announcements": true,
  "forum_default_subscription": "tracking",
  "forum_show_bot_posts": true,
  "forum_show_achievements_on_profile": true,
  "forum_compact_view": false,
  "forum_signature": "",
  "blog_default_visibility": "public",
  "blog_autosave_interval": "1min",
  "blog_allow_comments": true,
  "blog_comment_notify": true,
  "blog_editor_mode": "rich",
  "papers_default_visibility": "private",
  "papers_collab_notify": true,
  "papers_comment_notify": true,
  "papers_show_word_count": true,
  "papers_citation_style": "APA",
  "privacy_show_online_status": true,
  "privacy_show_profile_public": true,
  "privacy_index_posts": true
}
```

---

## 5. API Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/users/me/preferences` | Required | Returns merged prefs (stored + defaults) |
| `PATCH` | `/api/users/me/preferences` | Required | Partial update; merges into existing JSONB |
| `PATCH` | `/api/users/me/profile` | Required | Updates General section fields (display_name, bio, etc.) |

### PATCH Preferences — Request Body

Accepts any subset of preference keys. Only supplied keys are updated; others are unchanged.

```json
{ "email_notify_achievements": true, "forum_default_subscription": "watching" }
```

---

## 6. Frontend Architecture

### 6.1 Component Structure

```
SettingsPanel (drawer, portal-mounted)
  ├── SettingsSection — General
  ├── SettingsSection — Notifications
  ├── SettingsSection — Forum
  ├── SettingsSection — Blog
  ├── SettingsSection — Papers
  └── SettingsSection — Privacy & Account
```

### 6.2 Deep-Link Behaviour

`SettingsPanel` accepts an optional `initialSection` prop. Each sub-app passes the relevant section key when rendering its own settings shortcut:

```tsx
<SettingsPanel initialSection="forum" />
<SettingsPanel initialSection="blog" />
```

When `initialSection` is set, that accordion opens and all others close on mount.

### 6.3 State Management

- Preferences are loaded once on panel open via `GET /api/users/me/preferences`.
- Each section maintains local draft state.
- Section Save calls `PATCH /api/users/me/preferences` with only that section's keys.
- Profile Save calls `PATCH /api/users/me/profile`.
- Saved preferences are written to a lightweight context (`UserPrefsContext`) so consuming components (e.g. `NotificationDropdown`, `ForumPage`) can react without a page reload.

---

## 7. Deprecation Notes

- The existing `notify_by_email` column on the `users` table is superseded by the granular keys in `user_preferences`. It should be ignored by new code. A future migration may drop it.
- The profile edit form currently embedded in `ProfilePage.tsx` should be replaced with a "Edit Profile" button that opens `SettingsPanel` with `initialSection="general"`.

---

## 8. Prerequisites for Achievement Engine

The `email_notify_achievements` and `inapp_notify_achievements` preference keys defined here are the specific fields required by the Batch-Processed Achievement Engine before it can be implemented. The achievement worker reads these flags from `user_preferences` to determine dispatch routing on badge unlock.
