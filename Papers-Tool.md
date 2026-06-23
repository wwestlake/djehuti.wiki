# Papers Tool

The Papers Tool is a collaborative research workspace that allows users to author data-driven papers and reports. It integrates directly with Djehuti datasets, the analytics API, and an AI agent to assist with analysis and writing.

---

## Access

| User Type | Permissions |
|-----------|-------------|
| Anonymous | Read published papers |
| Registered User | Create paper projects, collaborate on invited projects |
| Admin | Full access |

There is no module-level role for Papers — access is controlled at the **project level**.

---

## Project Structure

A **Paper Project** is the top-level unit of work:

- Owned by a single registered user (the creator)
- Has one or more **collaborators** (registered users with assigned roles)
- May list **credited authors** (non-users — name and affiliation only)
- Has a **status**: Draft, In Review, Published

### Project Collaborator Roles

| Role | Permissions |
|------|-------------|
| `owner` | Full control — edit, invite, publish, delete |
| `editor` | Edit content, run analyses |
| `viewer` | Read-only access to the project |

---

## Authoring Features

- **Sections** — structured paper outline (Abstract, Introduction, Methods, Results, Discussion, References)
- **Markdown** editor with live preview
- **Dataset access** — browse and query datasets from the Djehuti Data Library
- **Analytics tools** — run the full suite of Djehuti analytics API tools within the paper context
- **AI agent** — an AI assistant scoped to the paper project that can:
  - Suggest analyses based on the research question
  - Run queries against linked datasets
  - Generate narrative from query results
  - Review and improve writing
- **Image/chart embedding** — embed analysis outputs, charts, and visualizations inline
- **References** — manage citations and bibliography

---

## Collaboration Features

- **Invite collaborators** by email (registered user) or by name/affiliation (credited author, no account required)
- **Change history** — track edits by collaborator
- **Comments** — inline comments on sections for review feedback

---

## Publishing

- Published papers are publicly readable by anonymous users
- DOI or permanent link generation (future)
- Export to PDF or structured formats (future)

---

## Data Model (planned)

```sql
paper_projects          -- id, owner_id, title, abstract, status, created_at, updated_at
paper_collaborators     -- id, project_id, user_id, role (owner/editor/viewer), invited_at, accepted_at
paper_credited_authors  -- id, project_id, name, affiliation, order
paper_sections          -- id, project_id, title, content (markdown), position, created_at, updated_at
paper_datasets          -- id, project_id, dataset_id (link to Data Library)
paper_media             -- id, project_id, section_id, s3_key, url, content_type, created_at
paper_comments          -- id, project_id, section_id, user_id, content, resolved, created_at
```

---

## AI Agent Integration

The Papers AI agent uses the same underlying model and tool infrastructure as the Djehuti analyst but is scoped to the paper project context:

- Aware of the paper's research question and outline
- Can read and query datasets linked to the project
- Can call analytics API tools and interpret results
- Outputs are inserted into sections or cited as figures

See [[AI Connections]] and [[Backend API]] for the underlying tool and agent infrastructure.
