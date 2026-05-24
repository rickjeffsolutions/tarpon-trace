# TarponTrace API Reference
**v2.4.1** — REST + WebSocket endpoints for tournament software integrators

> ⚠️ **NOTE**: this doc is slightly behind the actual implementation. If something doesn't match, the code wins. File a ticket or ping me on Slack. — R.

Last updated: 2026-05-09 (I keep forgetting to update this)

---

## Authentication

All requests require a Bearer token in the Authorization header. Tokens are issued per tournament org.

```
Authorization: Bearer tt_live_xK9mP3qR7tW2yB8nJ5vL1dF6hA4cE0gI3k
```

Token format is `tt_live_` prefix + 40-char alphanumeric. Staging tokens use `tt_stg_` prefix.

> **TODO**: OAuth2 flow — Mireille has been asking about this since February, JIRA-8413, still blocked on legal

Tokens expire after 90 days. There is no refresh endpoint yet. You have to re-issue. Yes, I know.

---

## Base URL

```
https://api.tarpontrace.io/v2
```

Staging:
```
https://staging.api.tarpontrace.io/v2
```

Do NOT hit production for testing. I mean it. Ask Benedikt what happened in April.

---

## Rate Limits

- 1000 req/min per token (burst up to 1200 for < 3 seconds)
- WebSocket: max 50 concurrent connections per org
- Weigh submission endpoint: 200 req/min (separate bucket, not negotiable — 847ms avg processing time, calibrated against our 2024-Q1 SLA commitments)

Headers returned on every response:

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 847
X-RateLimit-Reset: 1716916423
```

---

## Endpoints

### Tournaments

#### GET /tournaments

Returns a paginated list of tournaments visible to your org token.

**Query params:**

| param | type | default | notes |
|-------|------|---------|-------|
| `page` | int | 1 | |
| `per_page` | int | 50 | max 200 |
| `status` | string | `all` | `active`, `completed`, `upcoming` |
| `region` | string | — | ISO 3166-2 code |

**Response:**

```json
{
  "tournaments": [
    {
      "id": "trn_4kXmP9qR",
      "name": "Boca Grande Tarpon Classic 2026",
      "status": "active",
      "start_date": "2026-05-18",
      "end_date": "2026-05-24",
      "org_id": "org_7tY3wB",
      "weigh_method": "live_release",
      "species": ["tarpon"],
      "region": "US-FL"
    }
  ],
  "page": 1,
  "per_page": 50,
  "total": 3
}
```

---

#### GET /tournaments/:id

Single tournament detail. Includes division config, scoring rules, entry count.

<!-- TODO: add `scoring_formula` field to response — CR-2291 — this is on me -->

---

#### GET /tournaments/:id/leaderboard

Returns current standings. Cached with a 15-second TTL on our end, don't hammer it.

**Response:**

```json
{
  "tournament_id": "trn_4kXmP9qR",
  "updated_at": "2026-05-24T03:12:44Z",
  "entries": [
    {
      "rank": 1,
      "angler_id": "ang_Xb2Kp",
      "team_id": "team_8rNv",
      "display_name": "Castillo / Reyes",
      "total_score": 3142,
      "fish_count": 7,
      "largest_mm": 1840
    }
  ]
}
```

Score is in points, not length. Length is stored in millimeters. We had an embarrassing unit inconsistency in v1, don't ask.

---

### Anglers

#### GET /anglers/:id

```json
{
  "id": "ang_Xb2Kp",
  "name": "Rodrigo Castillo",
  "license_number": "FL-2026-00441",
  "verified": true,
  "team_id": "team_8rNv",
  "tournaments_entered": ["trn_4kXmP9qR"]
}
```

#### POST /anglers

Register a new angler into the system. Your org must have `angler:write` scope.

Body:
```json
{
  "name": "string",
  "email": "string",
  "license_number": "string",
  "team_id": "string (optional)"
}
```

Duplicate license numbers will be rejected with 409. The frontend does a pre-check but the API enforces it too — don't rely on the frontend check, we've had issues (#441 was exactly this).

---

### Catches

#### POST /catches

Submit a catch for scoring. This is the hot path. Don't make it weird.

**Required scope:** `catch:write`

Body:
```json
{
  "tournament_id": "trn_4kXmP9qR",
  "angler_id": "ang_Xb2Kp",
  "species": "tarpon",
  "length_mm": 1620,
  "girth_mm": 680,
  "photo_token": "pht_9xKmBv3qR",
  "gps_lat": 26.7489,
  "gps_lng": -82.2514,
  "caught_at": "2026-05-24T07:33:00Z",
  "release_confirmed": true
}
```

Photo token comes from the `/media/upload` endpoint. You MUST upload the photo first. We verify the geotag on the photo against `gps_lat/gps_lng`. Discrepancy > 500m returns 422. No exceptions — that's the whole point of this app.

<!-- обратите внимание: we also silently flag if the EXIF timestamp and caught_at differ by more than 8 minutes. we don't tell cheaters we flagged them. -->

**Response (201):**
```json
{
  "catch_id": "ctch_7rBnK2mP",
  "status": "pending_review",
  "estimated_score": 284,
  "flags": []
}
```

`estimated_score` is not final until `status` becomes `confirmed`. Don't display it as final to the angler.

**Error codes:**

| code | meaning |
|------|---------|
| 400 | malformed body |
| 401 | bad token |
| 409 | duplicate submission (same angler, same GPS, within 4 minutes) |
| 422 | photo geotag mismatch or timestamp anomaly |
| 429 | rate limited |
| 451 | flagged for manual review, submission held |

451 is my favorite status code. It fits here surprisingly well.

---

#### GET /catches/:id

Get a specific catch record. Includes full flag history if your org has `admin` scope, otherwise flags field is omitted.

---

#### GET /tournaments/:id/catches

All catches for a tournament. Accepts `?angler_id=` and `?status=` filters. Paginated same as above.

---

### Media

#### POST /media/upload

Upload a catch photo. Returns a `photo_token` for use in `/catches`.

- Max file size: 15MB
- Accepted formats: JPEG, HEIC (we convert HEIC server-side, merci Thierry pour ça)
- Must include EXIF GPS data or upload will be rejected
- EXIF stripping is NOT supported — we need the metadata

```
Content-Type: multipart/form-data

Field: file (binary)
Field: tournament_id (string)
```

Response:
```json
{
  "photo_token": "pht_9xKmBv3qR",
  "expires_at": "2026-05-24T09:33:00Z",
  "width": 4032,
  "height": 3024,
  "exif_gps": {
    "lat": 26.7491,
    "lng": -82.2516
  }
}
```

Photo tokens expire in 2 hours. Use them.

---

## WebSocket API

Connect to receive real-time leaderboard and catch events. Useful for live scoring displays at tournament headquarters.

### Connection

```
wss://api.tarpontrace.io/v2/ws?token=tt_live_xK9mP3qR7tW2yB8nJ5vL1dF6hA4cE0gI3k&tournament_id=trn_4kXmP9qR
```

We handshake with a ping/pong within 5 seconds of connection. If you don't respond to pings we drop the connection. Don't make me explain why, it was a bad day.

### Event Types

All events are JSON objects with a `type` field.

#### `leaderboard.update`

```json
{
  "type": "leaderboard.update",
  "tournament_id": "trn_4kXmP9qR",
  "ts": 1716918000,
  "top_10": [ ... ]
}
```

Sent whenever the leaderboard changes. Debounced to max 1 update/2 seconds.

#### `catch.submitted`

```json
{
  "type": "catch.submitted",
  "catch_id": "ctch_7rBnK2mP",
  "angler_id": "ang_Xb2Kp",
  "tournament_id": "trn_4kXmP9qR",
  "ts": 1716918000
}
```

Note: flagged catches will NOT emit this event until they clear review. Intentional.

#### `catch.confirmed`

```json
{
  "type": "catch.confirmed",
  "catch_id": "ctch_7rBnK2mP",
  "final_score": 284,
  "ts": 1716918000
}
```

#### `catch.rejected`

```json
{
  "type": "catch.rejected",
  "catch_id": "ctch_7rBnK2mP",
  "reason": "photo_geotag_mismatch",
  "ts": 1716918000
}
```

#### `tournament.status_change`

```json
{
  "type": "tournament.status_change",
  "tournament_id": "trn_4kXmP9qR",
  "new_status": "completed",
  "ts": 1716918000
}
```

### Reconnection

Use exponential backoff starting at 1s. We'll maintain your subscription state for up to 30 seconds on disconnect. After that you'll need to re-subscribe and may miss events — replay is on the roadmap, blocked since March 14, ticket JIRA-9102.

---

## Webhook Delivery

If you prefer push over WebSocket, configure a webhook endpoint in your org settings. We POST events as they happen.

Payload is same JSON structure as WebSocket events.

We sign each request:

```
X-TarponTrace-Signature: sha256=abc123...
```

Compute HMAC-SHA256 of raw request body using your webhook secret. Reject anything that doesn't match. Please actually do this. We've seen integrators skip it. No.

Retries: up to 5 attempts with exponential backoff. After 5 failures we disable the webhook and email your org admin. You've been warned.

---

## SDKs

- **JavaScript/TypeScript**: `npm install @tarpontrace/sdk` — maintained, mostly up to date
- **Python**: `pip install tarpontrace` — exists, barely maintained if I'm being honest
- **Go**: planned, nobody's written it yet — если хочешь помочь, напиши мне

---

## Changelog

### v2.4.1 (2026-05-09)
- Fixed 451 edge case where flagged catches would sometimes bleed into leaderboard cache

### v2.4.0 (2026-04-22)
- HEIC photo support
- Tightened geotag tolerance from 750m to 500m (retroactive for active tournaments — yeah it was a thing)
- Added `girth_mm` field to catch submissions (optional, used in bonus scoring formula for some tournaments)

### v2.3.x
- see CHANGELOG.md, I got tired of maintaining two places

---

*Questions: api-support@tarpontrace.io or find me in #integrations on the partner Slack. Response time varies. I'm usually awake.*