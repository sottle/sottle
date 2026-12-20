# Sottle Local Push API (`v1`)

Sottle runs a local-only RESTful HTTP server on `127.0.0.1:43822` while the desktop app is open. It powers the **Sottle Capture** browser extension and also lets you push items from `curl`, Raycast, Apple Shortcuts, webhooks, or custom scripts directly into your local Sottle archive with immediate local semantic indexing.

> **Loopback-only & authenticated:** The server binds exclusively to `127.0.0.1:43822` (never exposed to LAN), rejects non-loopback `Host` headers to prevent DNS rebinding, restricts CORS to browser extensions, and requires your personal Bearer token on every request.

---

## Authentication

1. Open **Sottle → Settings → Sources → Capture**.
2. Copy the **Pairing Token** (`stl_...`). You can rotate it at any time; the new token takes effect immediately.
3. Pass the token in the `Authorization` header (preferred) or `X-Sottle-Token`:

```http
Authorization: Bearer stl_your_token_here
```

> Free Mode note: `GET /v1/health` always responds when the bridge is running; all other endpoints require an active trial or license (`403 license_required` in Free Mode).

---

## Quick Start (`curl`)

### 1. Check health

```bash
curl -sS http://127.0.0.1:43822/v1/health \
  -H "Authorization: Bearer $SOTTLE_TOKEN"
```

```json
{
  "status": "ok",
  "app": "Sottle",
  "protocolVersion": 4,
  "counts": { "x": 142, "arxiv": 28, "bookmark": 64 },
  "capabilities": {
    "agentCurationAvailable": true,
    "activeAgentName": "Claude Code",
    "visualEmbeddingAvailable": true,
    "licenseActive": true
  },
  "bundledExtensionVersion": "1.0.0"
}
```

### 2. Push custom items (`POST /v1/items`)

```bash
curl -sS -X POST http://127.0.0.1:43822/v1/items \
  -H "Authorization: Bearer $SOTTLE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "sourceType": "readwise",
    "items": [
      {
        "sourceId": "hl-90210",
        "identifier": "martin-kleppmann/ddia-ch5",
        "url": "https://dataintensive.net/",
        "title": "Designing Data-Intensive Applications — Replication Notes",
        "description": "Leaderless replication, quorums, and sloppy quorums.",
        "author": "Martin Kleppmann",
        "savedAt": "2026-12-14T06:00:00Z",
        "rawContent": "## Quorum Reads and Writes\n\nWith `w + r > n`, at least one replica has the latest value...",
        "contentFormat": "markdown",
        "tags": ["distributed-systems", "databases"]
      }
    ]
  }'
```

```json
{
  "sourceType": "readwise",
  "added": 1,
  "updated": 0,
  "total": 1,
  "ids": ["readwise:hl-90210"],
  "curation": "none"
}
```

### 3. Save an arXiv or Hugging Face Paper (`POST /v1/arxiv/papers`)

```bash
curl -sS -X POST http://127.0.0.1:43822/v1/arxiv/papers \
  -H "Authorization: Bearer $SOTTLE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://arxiv.org/abs/2502.14802" }'
```

---

## Endpoint Reference

Base URL: `http://127.0.0.1:43822` · Max request payload: **20 MB** · Content-Type: `application/json`.

| Method | Path | Purpose |
| :--- | :--- | :--- |
| `GET` | `/v1/health` | Bridge health, protocol version, X/arXiv counts, bundled extension version |
| `GET` | `/v1/items` | List items (`?source=<slug>&limit=50`) or batch-check existing `sourceId`s (`?source=<slug>&source_ids=a,b,c`) |
| `POST` | `/v1/items` | Upsert one or more normalized items into a custom source + compute local embeddings |
| `GET` / `HEAD` | `/v1/items/:id` | Fetch an item summary (`200`) or check existence (`204` / `404`) by ID (`source:sourceId`) or identifier |
| `DELETE` | `/v1/items/:id` | Delete a specific item from the local archive (`204 No Content`) |
| `GET` | `/v1/x/posts` | List X posts (`?limit=50`) or batch-check existing tweet IDs (`?ids=123,456`) |
| `POST` | `/v1/x/posts` | Import X Likes/Bookmarks (accepts JSON array or `{ tweets: [...] }` / archive export format) |
| `POST` | `/v1/arxiv/papers` | Fetch & archive an arXiv / Hugging Face paper by `{ "url": "..." }` or `{ "id": "2502.14802" }` |
| `GET` / `HEAD` | `/v1/arxiv/papers/:arxivId` | Fetch archived paper summary (`200`) or check existence (`204` / `404`) |
| `POST` | `/v1/logs` | Forward client diagnostic logs into Sottle's log viewer (`~/Library/Logs/Sottle/agent.log`) |

---

## Payload Schemas

### `POST /v1/items`

```json
{
  "sourceType": "bookmark",
  "pluginId": "capture.web",
  "curate": true,
  "items": [ ... ]
}
```

- **`sourceType`** *(required)*: Lowercase slug identifying the source (e.g. `"bookmark"`, `"readwise"`, `"raindrop"`). Pushing directly into protected built-in sources (`github`, `obsidian`, `session`) returns `403 forbidden_source`.
- **`pluginId`** *(optional)*: Defaults to `push.<sourceType>`.
- **`curate`** *(optional, boolean, default `false`)*: When `true` and a local Agent is active, Sottle persists the items synchronously, queues them for async background Agent curation, and returns **`202 Accepted`** with `"curation": "queued"` (poll `GET /v1/items/:id` for `isCurated: true`, `aiSummary`, and `aiTags`). In Local-Only Mode or without an active Agent, Sottle gracefully skips curation and returns `201 Created` / `200 OK` with `"curation": "skipped"`.

Each entry in **`items`** (`NormalizedPluginItem`):

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `sourceId` | `string` | Yes | Stable unique ID within `sourceType`. Item ID becomes `<sourceType>:<sourceId>`. |
| `identifier` | `string` | Yes | Short monospace label shown on cards & headers (e.g. `author/slug`). |
| `url` | `string` | Yes | Canonical `https://` URL (or deep link). |
| `title` | `string` | Yes | Human-readable title. |
| `description` | `string` | No | Concise 1–2 sentence summary. |
| `author` | `string` | No | Author name or handle. |
| `primaryLanguage` | `string` | No | Language / category badge (e.g. `"Rust"`, `"Markdown"`). |
| `popularityScore` | `number` | No | Integer score (stars, likes, upvotes). |
| `savedAt` | `string` | No | ISO-8601 timestamp (defaults to current time). |
| `rawContent` | `string` | No | Full Markdown or HTML body for Sottle's offline reader & full-text search. |
| `contentFormat` | `"markdown" \| "html"` | No | Defaults to `"markdown"`. |
| `userNote` | `string` | No | Personal annotation persisted to `userNotes` and included in search & Agent curation context. |
| `coverImageUrl` | `string` | No | Public `https://` cover image URL. |
| `coverImageBase64` | `string` | No | Inline base64-encoded JPEG, PNG, or WebP screenshot (≤ 2 MB, with or without `data:image/...;base64,` prefix). Stored durably under `~/Library/Application Support/Sottle/captures/` as `sottle-capture://<sha256>.<ext>` and indexed for multimodal visual recall. |
| `tags` | `string[]` | No | Source tags for filtering & knowledge-graph concept hubs (merged losslessly on re-clip). |
| `fields` | `Array<{ label, value, url? }>` | No | Structured metadata rows rendered in the detail inspector. |
| `actions` | `Array<{ label, kind, target }>` | No | Quick buttons (`kind`: `"openURL"` \| `"revealPath"` \| `"copyText"`). |

### `POST /v1/logs`

Accepts either a single entry or a batch (up to 100 entries):

```json
{
  "entries": [
    { "level": "info", "source": "my-script", "message": "Pushed 12 bookmarks" }
  ]
}
```

Valid `level` values: `"info"`, `"debug"` / `"trace"`, `"error"`. Returns `202 Accepted`.

---

## Error Responses

All error responses share a consistent JSON envelope:

```json
{
  "error": {
    "code": "unauthorized",
    "message": "Invalid or missing Sottle bearer token."
  }
}
```

| HTTP Status | Code | Meaning |
| :---: | :--- | :--- |
| `400` | `invalid_json` | Request body could not be decoded as expected JSON |
| `401` | `unauthorized` | Missing or invalid Bearer / `X-Sottle-Token` |
| `403` | `forbidden_host` | Non-loopback `Host` header rejected (DNS rebinding guard) |
| `403` | `license_required` | Sottle is in Free Mode; activate a license to use the local bridge |
| `403` | `forbidden_source` | Attempted to push into protected built-in source (`github`, `obsidian`, `session`) |
| `404` | `not_found` | Unknown endpoint or item/paper not in archive |
| `405` | `method_not_allowed` | HTTP method not supported on this route (check `Allow` header) |
| `413` | `payload_too_large` | Body exceeded 20 MB limit |
| `422` | `validation_error` / `invalid_image` / `invalid_arxiv_id` / `arxiv_fetch_failed` | Invalid field values, unsupported/oversized base64 image, or upstream arXiv fetch failure |
| `500` | `internal_error` | Unexpected local SQLite or runtime error |

---

## Debugging & Logs

Every write (`POST` / `DELETE`) and every `4xx` / `5xx` failure is logged under the `[local-api]` prefix inside Sottle's log viewer (**top-right agent status popover → View Full Log**) and persisted to:

```text
~/Library/Logs/Sottle/agent.log
```

Bearer tokens are never written to logs. Read-only health checks and existence probes (`GET /v1/health`, `HEAD`, `OPTIONS`) stay silent on success so logs remain focused on real activity and errors.

---

## Example: Python Push Script

```python
import os, json, urllib.request

TOKEN = os.environ["SOTTLE_TOKEN"]
BASE = "http://127.0.0.1:43822"

payload = {
    "sourceType": "web-clipper",
    "items": [
        {
            "sourceId": "sqlite-wal-2026",
            "identifier": "sqlite.org/wal",
            "url": "https://sqlite.org/wal.html",
            "title": "Write-Ahead Logging in SQLite",
            "description": "Concurrency, checkpointing, and durability tradeoffs of WAL mode.",
            "tags": ["sqlite", "storage"],
            "rawContent": "## Overview\n\nWAL provides significantly more concurrency as readers do not block writers."
        }
    ]
}

req = urllib.request.Request(
    f"{BASE}/v1/items",
    data=json.dumps(payload).encode("utf-8"),
    headers={
        "Authorization": f"Bearer {TOKEN}",
        "Content-Type": "application/json",
    },
    method="POST",
)
with urllib.request.urlopen(req) as resp:
    print(resp.status, resp.read().decode("utf-8"))
```
