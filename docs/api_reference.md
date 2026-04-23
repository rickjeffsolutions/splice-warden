# SpliceWarden REST API Reference

**Last updated: 2026-04-22** — Kofi finally forced me to write this, happy now??

Base URL: `https://api.splicewarden.io/v2`

Auth header on every request: `Authorization: Bearer <token>`

---

## Authentication

We use JWT tokens. Get one from `/auth/token`. They expire in 8 hours. Yes 8 hours, not 24, ask Marcus why, I dare you.

```
POST /auth/token
Content-Type: application/json

{
  "client_id": "your-client-id",
  "client_secret": "your-secret"
}
```

Response:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR...",
  "expires_at": "2026-04-22T22:00:00Z"
}
```

---

## Splice Records

### Create Splice Record

`POST /v2/splices`

Ingest a new splice record. Required for every fusion splice performed in the field. Compliance thing — don't ask me, it's in the SOW somewhere.

**Request body:**

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `job_id` | string | yes | Maps to dispatch ticket |
| `technician_id` | string | yes | Must be a valid cert'd tech, see /certs below |
| `splice_type` | string | yes | `fusion`, `mechanical`, `cleave_only` |
| `fiber_count` | integer | yes | |
| `location_lat` | float | no | We added this in v2.1 but half the apps still don't send it |
| `location_lng` | float | no | same |
| `splice_loss_db` | float | yes | Per IEC 61300-3-4 or whatever |
| `timestamp` | ISO8601 | yes | Field timestamp, NOT server receipt time |
| `notes` | string | no | Free text, max 2000 chars |

**Example:**

```json
POST /v2/splices
Authorization: Bearer eyJhb...

{
  "job_id": "JOB-20260421-0094",
  "technician_id": "tech_8821b",
  "splice_type": "fusion",
  "fiber_count": 12,
  "location_lat": 5.6037,
  "location_lng": -0.1870,
  "splice_loss_db": 0.08,
  "timestamp": "2026-04-21T14:33:00+00:00",
  "notes": "Splice tray 3, buffer tube 2. Humidity was brutal."
}
```

**Response `201 Created`:**

```json
{
  "splice_id": "spl_9f3a1c82d7",
  "status": "accepted",
  "created_at": "2026-04-21T14:35:11Z"
}
```

**Errors:**

- `400` — Missing required fields. Check your `technician_id` especially, this is the most common one
- `401` — Token expired or malformed
- `403` — Tech cert expired, see /certs endpoint
- `409` — Duplicate splice_id (idempotency key collision, retry with different job context)
- `422` — splice_loss_db out of acceptable range. Above 0.3 dB we reject it. Talk to Priya if you have a legitimate exception, there's a bypass flag we don't document publicly

---

### Get Splice Record

`GET /v2/splices/{splice_id}`

Returns full record. Nothing fancy.

```json
{
  "splice_id": "spl_9f3a1c82d7",
  "job_id": "JOB-20260421-0094",
  "technician_id": "tech_8821b",
  "technician_name": "Kwame Asante",
  "splice_type": "fusion",
  "fiber_count": 12,
  "splice_loss_db": 0.08,
  "timestamp": "2026-04-21T14:33:00Z",
  "otdr_attachments": [],
  "status": "verified",
  "audit_trail": [
    {
      "event": "created",
      "at": "2026-04-21T14:35:11Z",
      "by": "tech_8821b"
    }
  ]
}
```

---

### List Splices

`GET /v2/splices`

Query params:

| Param | Type | Notes |
|-------|------|-------|
| `job_id` | string | Filter by job |
| `technician_id` | string | Filter by tech |
| `from` | ISO8601 date | |
| `to` | ISO8601 date | |
| `page` | int | Default 1 |
| `per_page` | int | Default 50, max 200 |

Returns paginated list. `X-Total-Count` header has the full count. Yes I know that's not standard, no I'm not changing it, JIRA-8827.

---

## OTDR Attachments

### Upload OTDR Trace

`POST /v2/splices/{splice_id}/otdr`

Multipart upload. File must be `.sor` or `.pdf`. Max 25MB per file, max 4 attachments per splice record.

> **NOTE:** As of yesterday this endpoint is returning 500 intermittently. Yusuf is looking at it. Do not open more tickets about this, we know. CR-2291.

```
POST /v2/splices/spl_9f3a1c82d7/otdr
Authorization: Bearer eyJhb...
Content-Type: multipart/form-data

--boundary
Content-Disposition: form-data; name="file"; filename="trace_b2_t3.sor"
Content-Type: application/octet-stream

<binary data>
--boundary
Content-Disposition: form-data; name="wavelength_nm"

1550
--boundary
Content-Disposition: form-data; name="direction"

a_to_b
--boundary--
```

**Fields:**

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `file` | binary | yes | `.sor` or `.pdf` only |
| `wavelength_nm` | int | no | 850, 1310, or 1550. Defaults to 1310 |
| `direction` | string | no | `a_to_b` or `b_to_a`. Defaults to `a_to_b` |
| `equipment_id` | string | no | OTDR unit serial. We started tracking this in March, still optional for now |

**Response `201 Created`:**

```json
{
  "attachment_id": "att_7d2e9f01c4",
  "splice_id": "spl_9f3a1c82d7",
  "filename": "trace_b2_t3.sor",
  "size_bytes": 183492,
  "wavelength_nm": 1550,
  "uploaded_at": "2026-04-21T15:02:44Z",
  "download_url": "https://cdn.splicewarden.io/otdr/att_7d2e9f01c4.sor?token=..."
}
```

Download URLs expire in 1 hour. If you need persistent access use the storage integration, see the separate doc that Kofi keeps meaning to write. 還沒寫，大家都知道。

---

### List OTDR Attachments

`GET /v2/splices/{splice_id}/otdr`

```json
{
  "splice_id": "spl_9f3a1c82d7",
  "attachments": [
    {
      "attachment_id": "att_7d2e9f01c4",
      "filename": "trace_b2_t3.sor",
      "wavelength_nm": 1550,
      "direction": "a_to_b",
      "uploaded_at": "2026-04-21T15:02:44Z"
    }
  ]
}
```

---

## Technician Certification Lookup

### Get Technician Cert Status

`GET /v2/certs/{technician_id}`

Checks whether a technician has a valid cert on file. We pull from the national registry nightly at 02:00 UTC — so a cert issued today might not show until tomorrow. Yusuf says we can do real-time but nobody has had time to implement it since February.

```
GET /v2/certs/tech_8821b
Authorization: Bearer eyJhb...
```

**Response:**

```json
{
  "technician_id": "tech_8821b",
  "name": "Kwame Asante",
  "cert_status": "active",
  "cert_level": "fusion_advanced",
  "cert_number": "GHA-FTTH-2024-00441",
  "issued_date": "2024-03-01",
  "expiry_date": "2027-03-01",
  "issuing_body": "Ghana Telecommunications Training Centre",
  "last_verified": "2026-04-22T02:14:33Z"
}
```

**cert_status values:**

- `active` — good to go
- `expired` — cannot create splice records, will get 403
- `suspended` — do not use this tech, call the cert office
- `not_found` — tech ID doesn't match registry. Either wrong ID or they haven't been synced yet

---

### Bulk Cert Lookup

`POST /v2/certs/bulk`

```json
{
  "technician_ids": ["tech_8821b", "tech_0043a", "tech_1197x"]
}
```

Returns same structure as single lookup but wrapped in a `results` array. Max 50 IDs per call. If you need more than 50 at once something is wrong with your workflow, honestly.

---

## Webhooks

We support webhooks for splice events. Configure in the dashboard (Settings → Integrations → Webhooks). Payload signing uses HMAC-SHA256.

Events emitted:
- `splice.created`
- `splice.verified`
- `splice.flagged` — triggered when loss_db exceeds threshold or cert check fails post-submission
- `otdr.uploaded`

Retry policy: exponential backoff, 5 attempts, then we give up and log it. Your endpoint must return 2xx within 10 seconds or we count it as a failure. This has caused issues. #441.

---

## Rate Limits

`X-RateLimit-Limit` and `X-RateLimit-Remaining` on every response. 

Default limits per API token:
- 1000 req/min for reads
- 100 req/min for writes

Bulk OTDR uploads count as 10 writes. Learned this the hard way during the Takoradi rollout.

If you hit limits you get `429`. Back off. Please. The logs from last Thursday were not great.

---

## Changelog (recent)

| Date | Change |
|------|--------|
| 2026-04-22 | Documented bulk cert endpoint, added equipment_id to OTDR upload |
| 2026-03-14 | Added location_lat/lng fields to splice record |
| 2026-02-28 | v2 launched, deprecated /v1 (still alive, won't be forever) |
| 2026-01-09 | Cert sync moved to nightly, was previously weekly |

---

*Questions: #api-support in Slack or find me. — Ade*