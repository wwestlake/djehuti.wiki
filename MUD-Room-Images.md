# MUD Room Images

Room images are stored and served without any database schema changes. The room's id is the only thing that ties an image to a room — everything else is convention.

## Storage convention

- Bucket: same S3 bucket already used for the generic media system (avatars, forum/blog images, MUD character portraits) — see the "Epic 6: S3 media storage" work and the S3 credentials wired into the deploy pipeline (2026-07-06).
- Key: exactly `Rooms/{roomId}` — the room's UUID, no file extension.
  - S3 serves whatever `Content-Type` was set on the object at upload time, independent of the key name, so the browser renders the image correctly with no extension needed.
  - Uploading a new image for a room overwrites the same key. There is exactly one image per room, always at a predictable address.
- URL: `https://{S3_BUCKET}.s3.{S3_REGION}.amazonaws.com/Rooms/{roomId}` — fully deterministic from data the server already has (the room's id plus the same `S3_BUCKET`/`S3_REGION` env vars `MediaService.fs` already reads). No lookup, no extra table, no extra S3 API call needed to construct it.

## "Does this room have an image?"

There is no existence flag anywhere. The room state response can simply always include the deterministic URL, and the **client discovers existence by trying to load it**: the `<img>` tag either loads (show the button/panel) or fires `onError` (hide it). Zero extra network round trips server-side, zero cost, zero DB.

## Upload path (admin-only, not yet built)

Reuses the same presigned-PUT pattern as the existing generic media system (`/api/media/upload-url` + direct browser PUT to S3), but does **not** go through the `media` table — a small dedicated admin endpoint hands back a presigned PUT for the exact deterministic key `Rooms/{roomId}` instead of a random generated key. This slots into the room editor already present in the Admin Console's MUD World Editor.

## Display (open design question)

Two options under consideration:
- A click-to-open modal (reusing the `.modal-overlay`/`.modal` pattern already built for the realm roster popup) — same component on both mobile and desktop, just sized differently.
- A persistent side panel on desktop, always visible next to the room text, versus a popup only on mobile.

Not yet decided — revisit before building the frontend piece.

## Planned: automated room illustration (design stage, not built)

Idea: a background worker (matching the existing `BackgroundService` pattern used by `GameWorldWorker`/`HeartbeatWorker`/`SemanticIngestionWorker`) that runs roughly hourly:

1. Pick one room.
2. Check whether `Rooms/{roomId}` already exists in S3 (a single HeadObject call — this is the one place an S3 existence check actually happens, since the worker has no other bookkeeping/state to know what it already covered).
3. If missing, read the room's description, its realm, and its permanent contents (non-portable `mud_items` in the room, any `mud_vendors` present) to build an image-generation prompt, using the realm aesthetic guide already built for the AI builder agents (`realmAestheticGuide` in `GameWorldWorker.fs`) as the shared style reference so images stay visually consistent within a realm.
4. Generate the image (OpenAI image API — model choice and prompt template still to be decided) and PUT it directly to `Rooms/{roomId}` using the server's own AWS credentials (no presigning needed since this is a server-side upload, not a browser upload).

This means: once a room is built (by a human admin or by the AI builder agents), it simply picks up an image on its own within about an hour, with no manual step and no schema change. Cost at current scale (~180 rooms) is on the order of a few dollars total to catch up, then a handful of cents per day as new rooms get built — using a current (non-deprecated) image model in the few-cents-per-image range.

Not yet built. Revisit alongside the display design question above.
