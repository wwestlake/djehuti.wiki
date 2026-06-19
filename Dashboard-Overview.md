# Dashboard Overview

`Djehuti.Dashboard` is the interactive visualization workbench for the measurement instrument.

It is built with React, Vite, TanStack Table, Lucide icons, and Three.js.

## Development Address

The dashboard normally runs at:

```text
http://127.0.0.1:5173/
```

Vite proxies API calls from `/api` to:

```text
http://localhost:5087
```

## Top-Level Modes

The dashboard is organized into product-level modes:

- **Analyze**: replay datasets, run `/api/analyze`, inspect metrics, timelines, feature finder, 3D geometry, JSON, and the embedded Analyst AI panel.
- **Live Lab**: run a vanilla client-side provider chat, capture prompt-response turns, analyze each completed turn, and log warning conditions.
- **MLMCE**: configure Multi-LLM Moderated Conversation Engine sessions, participants, moderator behavior, turn-taking protocols, thresholds, and interferometer runs.
- **Reports**: collect analysis artifacts, analyst notes, warning logs, and future exports.
- **Settings**: local dashboard defaults such as live model and endpoint. Provider experiment keys are intentionally not persisted.

## Analyze Areas

### Top Bar

In **Analyze**, the top bar contains:

- the hamburger navigation menu
- dataset selector
- **Load Data**
- **Analyze JSON**

The dataset selector loads entries from the data library manifest. Manual JSON can also be pasted directly into the text area.

### Run Summary

The summary tiles show:

- turn count
- velocity count
- average prompt-response cosine
- gap count

These are quick health indicators for the current analysis.

### 3D Phase Space

The 3D scene maps the conversation trajectory into a visible measurement space:

- X axis: integer logical time
- Y axis: prompt-response cosine alignment
- Z axis: velocity from the previous turn

It supports multiple render modes, including point, tube, envelope, and deformation views.

### Metric Timelines

The timeline panel shows major metrics over integer time:

- prompt-response cosine
- velocity
- Jaccard similarity
- word delta
- response length

This view is useful for finding turning points, drift, discontinuities, or stable regions.

### Feature Finder

The feature finder detects notable points in the conversation using rule-based signals over text and metrics.

It provides:

- severity counts
- a time rail
- clickable feature markers
- a feature evidence table

Clicking a feature selects the corresponding turn in the inspector.

### JSON Input

The JSON text area shows the currently loaded dataset. Users may edit it directly and run analysis again.

### Velocity Chart

The velocity chart plots transition distance over logical time. It gives a focused view of how sharply the conversation changes turn by turn.

### Turn Metrics Table

The table shows turn-level analysis. Selecting a row updates the turn inspector.

### Turn Inspector

The inspector shows the selected turn's prompt, response, and key metrics.

### Visualization Map

The visualization map lists planned or active visualization concepts. It acts as a lightweight roadmap for future analytical views.

### Analyst AI

The right-side tool panel contains the embedded analyst. It sends the current analyzed run to the backend analyst endpoint, renders Markdown responses, and shows the evidence labels supplied to the model.

## Live Lab

Live Lab is a client-side experiment surface.

It lets the experimenter:

- enter a provider key in browser state
- choose a model and endpoint
- start a vanilla conversation with no Djehuti system context
- collect each prompt-response turn
- analyze the captured transcript through Djehuti after each response
- log warning conditions as the run evolves

Only the captured prompt-response transcript goes to the Djehuti backend. The experiment provider key is not sent to the Djehuti API.

## MLMCE

The MLMCE workspace configures multi-model moderated sessions.

It currently includes editors for:

- participant ids, role labels, and model ids
- moderator model and Djehuti analyst profile version
- sequential, prompted, and broadcast turn modes
- sequential dialogue and forked interferometer session kinds
- seed prompt
- intervention thresholds
- structured session preview JSON

The typed core model and UI configuration are in place. Protocol execution controls will land here next.

## Dashboard Philosophy

The dashboard is not meant to hide the data. It should expose the data from multiple angles:

- raw JSON
- summary statistics
- per-turn table
- metric timelines
- detected features
- geometric projection

The goal is to make the conversation measurable, inspectable, and discussable.
