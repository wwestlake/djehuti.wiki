# Dashboard Tutorial

This tutorial walks through running the app, loading data, analyzing it, and reading the main views.

## 1. Start The Backend

From the repository root:

```text
dotnet run --project src/Djehuti.Api
```

The API should run at:

```text
http://localhost:5087
```

Check health:

```text
http://localhost:5087/api/health
```

Expected response:

```text
ok
```

## 2. Start The Dashboard

In a second terminal:

```text
npm run dev --prefix src/Djehuti.Dashboard
```

Open:

```text
http://127.0.0.1:5173/
```

## 3. Load A Dataset

Open **Analyze** from the left menu.

Use the dataset selector in the top bar.

Then click:

```text
Load Data
```

The JSON input area should fill with the selected dataset.

If no dataset is selected, the dashboard can still analyze the sample JSON already present in the text box.

## 4. Run Analysis

Click:

```text
Analyze JSON
```

The dashboard sends the JSON to `/api/analyze`.

When analysis succeeds, the summary tiles, timelines, table, feature finder, and 3D graph update.

## 5. Read The Summary

Start with the summary tiles:

- turns: number of prompt-response interactions
- velocities: number of measured transitions
- average prompt-response cosine: rough alignment level
- gaps: missing integer sequence positions

High gap count usually means the dataset needs repair before deeper interpretation.

## 6. Inspect Metric Timelines

Use the timeline panel to look for:

- sudden velocity spikes
- low alignment regions
- response length shifts
- word-delta discontinuities

These are often the best first clues about where the conversation changed behavior.

## 7. Use The Feature Finder

The feature finder marks notable turns.

Click a marker or table row to select the corresponding turn in the inspector.

Use this workflow:

1. Look for clusters on the rail.
2. Click a high-severity feature.
3. Read the evidence.
4. Inspect the prompt and response.
5. Compare with timelines and 3D geometry.

## 8. Explore The 3D View

Use the mouse to rotate and zoom the 3D graph.

Try each render mode:

- Points
- Solid
- Hybrid
- Envelope
- Deform

Each mode shows a different interpretation of the same turn-level measurements.

## 9. Edit And Re-run

The JSON input is editable.

After changing the JSON, click **Analyze JSON** again.

This is useful for:

- fixing malformed records
- testing small examples
- removing suspicious turns
- comparing partial vs complete datasets

## 10. When Something Looks Wrong

Check these first:

- Is the API still running?
- Does `/api/health` return `ok`?
- Is the dashboard running on port `5173`?
- Does the JSON contain ordered `sequenceIndex` values?
- Are there duplicate sequence indexes?
- Are prompt and response fields present?

See [[Troubleshooting]] for common problems.

## 11. Use Live Lab

Open **Live Lab** from the left menu.

Enter a provider key, model, and endpoint. The key remains in browser state and is not sent to the Djehuti backend.

Send a prompt to begin a vanilla provider conversation. After each response, Djehuti converts the captured prompt-response pair into dataset JSON, analyzes the run, and updates warning logs.

If the provider blocks browser-origin requests, Live Lab will show a provider connectivity error. In that case, the security boundary still holds: the experiment key did not go to the Djehuti server.

## 12. Review MLMCE

Open **MLMCE** from the left menu.

The current page is the configuration editor for the Multi-LLM Moderated Conversation Engine.

You can edit:

- participant ids, role labels, and model ids
- moderator model and profile version
- turn mode
- session kind
- seed prompt
- intervention thresholds

The session preview shows the structured configuration shape that will feed the protocol planner. The typed core model and UI configuration are in place now; executable session orchestration is the next implementation slice.
