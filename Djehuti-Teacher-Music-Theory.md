# Djehuti Teacher — Music Theory Section

Companion to [[Djehuti Teacher|Djehuti-Teacher]], [[Djehuti Teacher Tech Spec|Djehuti-Teacher-Tech-Spec]], and [[Djehuti Teacher Curriculum|Djehuti-Teacher-Curriculum]]. Those cover the app in general; this page specs a new, distinct section of it: **music theory**.

## What this is

A new "Music" area of Djehuti Teacher, alongside Catalog/Your Lessons/AI Setup in the nav. It teaches **music theory** — reading notes, scales, intervals, chords, key signatures — not performance. No audio, no playback, no instrument sound. The AI already knows music theory the same way it knows algebra: as symbols and relationships, not sound. Everything here is visual and clickable, same spirit as the math classroom board already in this app.

Three visual tools, all sharing one idea — **click something, ask about it, the AI can also point things out or highlight back**:

1. **Sheet music view** — notes and lyrics on a staff, clickable.
2. **Fretboard and piano key diagrams** — visual maps of notes, clickable.
3. **Circle of fifths** — the standard key-relationship wheel, clickable.

## Where it lives

Reuses everything Djehuti Teacher already has — the catalog, "Your Lessons," the topic sidebar, the chat panel next to the content. The only new thing: a lesson topic can now be a **notation topic** instead of a plain text topic, and when it is, the board shows the sheet-music/diagram tool instead of markdown. Nothing about navigation, publishing, or lesson organization changes.

## The core idea: one shared "score" the AI and the screen both use

Notes, lyrics, and highlights are stored as plain data (which note, which beat, what lyric syllable goes under it, is it highlighted) — not a picture. A rendering library called **VexFlow** turns that data into actual sheet music on screen. Because it's just data:

- **The AI can read it** — it always knows what's currently on the page.
- **The AI can write to it** — add notes, add lyrics, highlight a note it's talking about.
- **Clicking a note tells the AI about it** — same chat you already use, just triggered by a click instead of typing.

This is the same "AI can point at content and change what's on screen" idea we flagged as future work back when we built the math classroom board — this is where that actually gets built.

The fretboard, piano keys, and circle of fifths work the same way — each is just a picture with named positions the AI or a click can highlight.

## Build order

1. Sheet music display (view-only) with lyrics underneath.
2. Click a note → sends a message to the AI chat about that note.
3. AI can highlight notes back (answering "point to the notes in a C major scale").
4. Fretboard and piano key diagrams, same click-and-highlight pattern.
5. Circle of fifths diagram, same pattern.
6. AI can add/edit notes on the staff, not just highlight (full read/write).

Each step works on its own and can ship separately — nothing later blocks something earlier.

## First course (once built)

A short "Music Theory Basics" course, same shape as Algebra/Calculus: reading the staff, note names, scales, intervals, key signatures, basic chords, and the circle of fifths — topic list to be finalized when we get there.
