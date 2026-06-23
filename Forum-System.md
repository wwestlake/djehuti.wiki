# Forum System

The Djehuti forum provides a community discussion space organized into topics. Anonymous users may read; registered users may post.

---

## Structure

```
Categories
  └── Forums
        └── Threads
              └── Posts
```

| Level | Description |
|-------|-------------|
| **Category** | Top-level grouping (e.g., "Data Analysis", "Research Methods") |
| **Forum** | Sub-area within a category (e.g., "Time Series", "Bayesian Methods") |
| **Thread** | A discussion started by a registered user |
| **Post** | A reply within a thread |

---

## Access

| User Type | Permissions |
|-----------|-------------|
| Anonymous | Read threads and posts |
| Registered User | Create threads, post replies, edit own posts |
| Moderator | All user actions + lock/unlock threads, pin threads, delete any post, move threads |
| Admin | All moderator actions + manage categories and forums |

Moderators are **scoped** — a moderator may be assigned to a specific Category or Forum, not necessarily the entire forum system.

---

## Thread Features

- **Pinned** — Thread stays at the top of the forum listing
- **Locked** — No new replies allowed (moderator/admin only)
- **Thread metadata** — Post count, last reply timestamp, author

---

## Post Features

- **Markdown** content
- **Edit** by original author (edit history optional)
- **Delete** by author (soft delete) or moderator (hard delete)
- **Upvotes** — registered users can upvote posts
- **Mark as Answer** — thread starter can mark a reply as the accepted answer (Q&A style)

---

## Data Model (planned)

```sql
forum_categories    -- id, name, description, position
forum_forums        -- id, category_id, name, description, position
forum_threads       -- id, forum_id, author_id, title, is_pinned, is_locked, created_at
forum_posts         -- id, thread_id, author_id, content (markdown), created_at, updated_at, deleted_at
forum_post_votes    -- id, post_id, user_id, created_at
```

---

## Roles (scoped via user_roles table)

| Role | Scope |
|------|-------|
| `moderator` | `forum_categories.id` or `forum_forums.id` |

See [[Authentication and Identity]] for the role and permission system.
