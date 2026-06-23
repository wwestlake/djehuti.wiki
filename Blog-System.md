# Blog System

The Djehuti blog provides an editorial publishing platform for long-form articles. Anonymous users may read; only users with the `author` or `editor` role may create and publish content.

---

## Access

| User Type | Permissions |
|-----------|-------------|
| Anonymous | Read published articles |
| Registered User | Read published articles, leave comments |
| Author | All user actions + create/edit own drafts, submit for review |
| Editor | All author actions + publish/unpublish any article, edit any draft |
| Admin | Full access |

Authors and Editors are **scoped** — a user may be an author in one blog section and not another.

---

## Publishing Workflow

```
Draft → Submitted → Published
                 └→ Rejected (back to Draft)
```

1. Author creates and edits a **Draft**
2. Author submits for review — status becomes **Submitted**
3. Editor reviews and either **Publishes** or returns to Draft with feedback

Authors may also publish directly if no editorial review is configured for their section.

---

## Article Features

- **Markdown** content with live preview
- **Image embedding** — images uploaded to S3, embedded by URL in markdown
- **Chart/visualization embedding** — embed snapshots or live outputs from the Djehuti data tools
- **Tags** — freeform tagging for discoverability
- **Comments** — registered users may comment on published articles (moderated)
- **Sections** — articles organized into sections (e.g., "Tutorials", "Research", "Announcements")

---

## Data Model (planned)

```sql
blog_sections    -- id, name, slug, description
blog_articles    -- id, section_id, author_id, title, slug, content (markdown), status, published_at, created_at, updated_at
blog_tags        -- id, name, slug
blog_article_tags -- article_id, tag_id
blog_comments    -- id, article_id, user_id, content, created_at, deleted_at
blog_media       -- id, article_id, uploader_id, s3_key, url, content_type, created_at
```

---

## Roles (scoped via user_roles table)

| Role | Scope |
|------|-------|
| `author` | `blog_sections.id` |
| `editor` | `blog_sections.id` |

See [[Authentication and Identity]] for the role and permission system.
