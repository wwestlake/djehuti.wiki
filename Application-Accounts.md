# Application Accounts

## Overview

Application Accounts enable individual applications (DjeLab, Architect, Learn, etc.) to register themselves with the LiteSemRAG semantic system. This allows:

1. **App-aware semantic search** — Results are filtered by application context
2. **User-scoped retrieval** — Each user gets different search results based on their session and app registrations
3. **Semantic richness** — Apps provide instructions and examples to guide the semantic index

## Architecture

### Components

- **RagApiClient** — C# client for interacting with LiteSemRAG endpoints (Djehuti.DjeLab/Services/RagApiClient.cs)
- **RagApi.fs** — Backend endpoints that handle app context registration and user-scoped semantic retrieval (Djehuti.Api/RagApi.fs)
- **SemanticGraphRepository** — Executes the actual semantic searches with user filtering

### Registration Flow

```
App Init (OnAfterRenderAsync)
    ↓
RegisterAppContextAsync() → POST /api/semantic/app-context/{appName}
    ↓
Backend validates auth & writes app metadata + instructions to semantic index
    ↓
Semantic search now filters by app and user
```

### Search Flow

```
User query in tool-calling loop (e.g., search_math_references)
    ↓
SearchMathReferencesAsync() → RagClient.GetContextAsync()
    ↓
GET /api/semantic/context?query=...&app=DjeLab&limit=5
    ↓
Backend retrieves auth claims (userId from cookie/bearer token)
    ↓
SemanticGraphRepository.searchChunks with userId filter
    ↓
Results scoped to user + app context
```

## Implementation: DjeLab / Seshat

### 1. Inject RagApiClient

In **Program.cs**:

```csharp
builder.Services.AddScoped<RagApiClient>();
```

### 2. Inject into ChatPane

In **ChatPane.razor**:

```csharp
@inject RagApiClient RagClient
```

### 3. Register on Init

In **OnAfterRenderAsync**:

```csharp
if (firstRender && _isSeshatPane)
{
    await RagClient.RegisterAppContextAsync("DjeLab",
        version: "1.0",
        instructions: "Seshat is the BYOK math professor...",
        examples: new List<string> { "Explain Spinoza", ... },
        checksum: "seshat-1.0");
}
```

### 4. Update Tool Handler

In **SearchMathReferencesAsync**:

```csharp
var results = await RagClient.GetContextAsync(query, appName: "DjeLab", limit: 5);
```

The endpoint automatically extracts userId from the auth token and filters results.

## API Reference

### POST /api/semantic/app-context/{appName}

Registers an app with the semantic system.

**Request:**
```json
{
  "version": "1.0",
  "instructions": "Human-readable description of this app's role",
  "examples": ["example query 1", "example query 2"],
  "checksum": "version-identifier"
}
```

**Response:**
```json
{
  "appName": "DjeLab",
  "version": "1.0",
  "checksum": "seshat-1.0",
  "indexed": true,
  "timestamp": "2026-07-20T12:34:56Z"
}
```

**Auth:** Bearer token or djehuti_auth cookie required.

### GET /api/semantic/context

Retrieves user-scoped semantic context.

**Query Parameters:**
- `query` (required) — Search text
- `app` (optional) — Filter by app name (e.g., "DjeLab")
- `limit` (optional) — Max results, 1-50, default 5

**Response:**
```json
{
  "query": "damped oscillator",
  "appName": "DjeLab",
  "chunks": [
    {
      "sourceType": "code-example",
      "sourceKey": "spinoza-recursion-tutorial",
      "title": "Recursion Patterns in Spinoza",
      "content": "let rec countdown n = if n <= 0 then 0 else emit([n]) in countdown(n-1)",
      "similarity": 0.92,
      "position": 0
    }
  ],
  "count": 1
}
```

**Auth:** Bearer token or djehuti_auth cookie required. **userId is automatically extracted from the auth token; each user gets different results.**

## Database Storage

Application context is stored in PostgreSQL, indexed by:

```sql
CREATE TABLE app_contexts (
    app_name TEXT PRIMARY KEY,
    version TEXT NOT NULL,
    instructions TEXT NOT NULL,
    examples TEXT[] NOT NULL,
    checksum TEXT NOT NULL,
    indexed_at TIMESTAMP NOT NULL
);
```

User-scoped search happens in **SemanticGraphRepository.searchChunks()** which filters semantic graph nodes by userId.

## Best Practices

1. **Register once per app lifecycle** — Call RegisterAppContextAsync in OnAfterRenderAsync(firstRender) or during app initialization. Subsequent calls are idempotent.

2. **Provide clear instructions** — The instructions field helps the semantic index understand the app's domain (e.g., "math simulation environment", "learning curriculum").

3. **Include relevant examples** — Examples guide semantic indexing: ["Explain Spinoza syntax", "Review this code", "Debug performance"].

4. **Use app name consistently** — Keep the appName parameter consistent across registration and search calls (case-sensitive).

5. **Handle registration failures gracefully** — If RegisterAppContextAsync throws, semantic search still works but without app-specific context:

```csharp
try
{
    await RagClient.RegisterAppContextAsync(...);
}
catch
{
    // Non-fatal; search will still work, just less context-aware
}
```

## Planned Extensions

- **App versioning** — Track multiple versions and allow version-specific searches
- **Hot reload** — Update app context without redeploying
- **Telemetry** — Track which apps are registering and how often they search
- **Context blending** — Multi-app searches that combine contexts (e.g., "show DjeLab + Learn resources")
- **User permissions** — Fine-grained control over which apps a user can search within

## Related

- [[LiteSemRAG]] — Semantic retrieval system
- [[DjeLab]] — Math workbench using Seshat + Application Accounts
- [[Spinoza]] — DSL that benefits from semantic references
