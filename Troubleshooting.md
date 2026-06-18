# Troubleshooting

This page covers common development problems when running the Djehuti app.

## API Port Locked Or DLL In Use

Symptom:

```text
Unable to copy file ... Djehuti.Core.dll ... because it is being used by another process
```

Likely cause:

The API is already running in another terminal.

Fix:

1. Find the terminal running `dotnet run --project src/Djehuti.Api`.
2. Stop it with `Ctrl+C`.
3. Run the build or tests again.

## Dashboard Loads But Analyze Does Nothing

Likely causes:

- API is not running
- dashboard proxy cannot reach `localhost:5087`
- request timed out
- JSON is malformed

Checks:

```text
http://localhost:5087/api/health
```

If health does not return `ok`, restart the API.

## Load Data Does Nothing

Likely causes:

- no dataset selected
- API is not running
- manifest entry points to a missing file
- dataset JSON is invalid

Check:

- `data/datasets/manifest.json`
- the `file` value in the manifest
- that the target file exists under `data/datasets`

## Page Becomes Unresponsive

Large datasets can stress the browser if every point or table row is rendered.

The dashboard already samples some views and limits table rows, but very large pasted JSON can still be heavy.

Try:

- use a smaller dataset
- load from the data library instead of pasting huge JSON
- check that the dataset is valid and not duplicated many times
- restart the browser tab

## 3D View Is Blank

Likely causes:

- no analysis has been run
- WebGL failed in the browser
- the canvas did not resize correctly

Try:

1. Click **Analyze JSON**.
2. Switch between 3D modes.
3. Reload the page.
4. Check browser console errors.

## Dataset Has Gaps

The summary tile shows a gap count when integer logical time is missing sequence indexes.

Example:

```text
t = 0, 1, 2, 4
```

Missing:

```text
t = 3
```

Fix the source JSON if a continuous trajectory is required.

## Duplicate Or Out-Of-Order Turns

Djehuti expects integer logical time to be ordered and unique.

Each interaction should have one `sequenceIndex`.

Avoid:

- duplicate indexes
- non-integer indexes
- records sorted differently than their logical sequence

## Tests Do Not Match Wiki Count

The test count changes as the project evolves.

Run:

```text
dotnet test Djehuti.sln
```

Treat the command output as authoritative.
