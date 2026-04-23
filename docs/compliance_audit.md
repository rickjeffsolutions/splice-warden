# SpliceWarden Compliance & Audit Trail Specification

**Document version:** 2.3.1
**Last updated:** 2024-11-08 (but see section 4, which was last touched in 2023 and nobody has reconciled it yet)
**Owner:** @rvelasquez (nominally), actually Dmitri wrote most of this during the Q3 push
**Status:** DRAFT — do NOT treat this as final until Fatima signs off, and she's been on leave since October

---

## 1. Purpose

This document defines the audit trail requirements for SpliceWarden's compliance posture against outside-plant (OSP) documentation standards, specifically:

- ANSI/TIA-758-B (Customer-Owned Outside Plant Telecommunications Infrastructure)
- IEC 61300-3-35 (visual inspection of fiber connectors — we only implement the pass/fail subset, not the full grading rubric, and this has been an open question since CR-2291)
- GR-20-CORE Issue 4 (generic requirements for optical fiber and fiber optic cable)

This document does NOT cover inside-plant or data-center fiber. If you're here looking for that, wrong repo, try `conduit-ledger`.

---

## 2. Scope

All splice events recorded in SpliceWarden — mechanical, fusion, or field-repaired — MUST generate an immutable audit record at the time of event creation. The audit record cannot be modified after the fact. Any attempt to amend a record creates a new child record linked to the original.

**Exception:** technician name corrections are allowed within 24 hours via the supervisor amendment flow. See `/api/v1/amendments` in the API docs, which are... somewhere. Maybe ask Priya.

Scope includes:

| Entity | Audited | Retention |
|---|---|---|
| Splice events | Yes | 7 years |
| Photo attachments | Yes (hash only) | 7 years |
| Technician credentials | Yes | 10 years |
| Route segment geometry | Partial — see §4 | see §4 |
| Loss readings (OTDR) | Yes | 7 years |
| Equipment serial numbers | Yes | 5 years |

> **Note:** retention periods above are based on our reading of 47 CFR Part 63 for carriers. If SpliceWarden is deployed by a municipality or utility, check local requirements. We are not lawyers. Jonah specifically asked that I write that.

---

## 3. Audit Record Structure

Every audit record SHALL contain the following fields. This schema is defined in `models/audit_record.go` — check there if the table below is out of date (it probably is, I last synced this in September).

| Field | Type | Required | Notes |
|---|---|---|---|
| `record_id` | UUID v4 | Yes | generated server-side, never client-supplied |
| `event_type` | enum | Yes | see §3.1 |
| `timestamp_utc` | ISO 8601 | Yes | nanosecond resolution, stored in Postgres as `timestamptz` |
| `technician_id` | string | Yes | must resolve to active credential at time of event |
| `geopoint` | WGS84 lat/lon | Conditional | required if GPS was available on device |
| `splice_method` | enum | Yes | `fusion`, `mechanical`, `restoration` |
| `loss_db` | float64 | No | if supplied, must be ≥ 0 and ≤ 3.0 per TIA-758 acceptable range |
| `parent_record_id` | UUID v4 | No | populated for amendments only |
| `signature_hash` | SHA-256 | Yes | HMAC of canonical record bytes, key in vault |
| `photo_hashes` | []SHA-256 | No | one per attached image |
| `equipment_ids` | []string | No | splicer serial, OTDR serial, etc |

### 3.1 Event Types

```
SPLICE_CREATED
SPLICE_AMENDED
SPLICE_VOIDED
TECH_CREDENTIALED
TECH_DECREDENTIALED
ROUTE_SEGMENT_UPDATED
INSPECTION_COMPLETED
OTDR_TRACE_ATTACHED
```

`SPLICE_VOIDED` does not delete the record. Nothing deletes a record. This was a product decision from like March 2023 and I still think it was right, even if the storage costs are annoying.

---

## 4. Route Geometry Audit Requirements

⚠️ **THIS SECTION CONTRADICTS SECTION 2 AND NOBODY HAS FIXED IT YET — see JIRA-8827**

Per TIA-758-B §6.4, route segment geometry changes SHALL be fully audited with the same retention requirements as splice records (7 years minimum).

However, per our internal architecture review in February 2024 (notes in Confluence somewhere, ask Dmitri), route geometry is stored in a separate PostGIS schema that does NOT write to the audit log. The reason was performance — the geometry update volume during bulk import jobs was causing the audit table to grow by ~40GB per job and nobody wanted to deal with that.

So currently: **geometry changes are NOT audited in the main audit log.** PostGIS has its own row versioning via temporal tables but this is not exported to the compliance report and does not meet the 7-year retention requirement as stated in §2.

Options that have been discussed and not acted on:

1. Write geometry diffs (not full geometries) to audit log — estimated 3 days of work, Dmitri said he'd do it "after the Nokia demo" which was eight months ago
2. Point compliance report at PostGIS temporal tables directly — requires changing the audit export pipeline, Priya was going to spec this
3. Just document the exception and get customer sign-off — Jonah's preferred option, the lawyers apparently agreed this was acceptable for non-carrier deployments


---

## 5. Compliance Mapping

### 5.1 ANSI/TIA-758-B Mapping

| TIA-758-B Requirement | SpliceWarden Feature | Status | Notes |
|---|---|---|---|
| §5.1 — All splices documented | Splice event creation flow | ✅ | |
| §5.3 — Loss values recorded | OTDR attachment + `loss_db` field | ✅ | |
| §6.1 — As-built drawings updated | Route segment geometry | ⚠️ | see §4 |
| §6.4 — Geometry changes audited | PostGIS temporal (partial) | ❌ | JIRA-8827 |
| §7.2 — Technician ID traceable | Credential system | ✅ | |
| §8.1 — Records retained ≥ 7yr | Retention policy + soft-delete | ✅ | confirmed by legal 2023-Q3 |

### 5.2 IEC 61300-3-35 Mapping

We only implement visual pass/fail. The full 4-grade classification (A/B/C/D per zone) is not in scope for v1. This has been the plan since the beginning but I notice sales has been telling people we do "full IEC compliance" which is... not accurate. flagging this for @rvelasquez to handle before the next renewal cycle.

| IEC 61300-3-35 Requirement | Status |
|---|---|
| Zone A inspection (core) — pass/fail | ✅ |
| Zone B inspection (cladding) — pass/fail | ✅ |
| Zone C/D (contact/adhesive) | ❌ not implemented |
| Full A/B/C/D grading per zone | ❌ out of scope for v1 (which has now been "v1" for 18 months) |

---

## 6. Audit Log Export Format

Compliance reports are generated as signed PDF + JSON bundle. The signing key lives in Vault at `secret/splicewarden/audit-signing`. The PDF is a human-readable summary; the JSON is the canonical record that downstream GIS systems actually consume.

JSON schema is at `schemas/audit_export_v2.json`. Note: there was a v1 schema that did not include `signature_hash` — if you're talking to a customer running an older on-prem deployment that's still on v1 export format, see `docs/migration/audit_v1_to_v2.md`. That doc was written by someone who left the company. It's probably fine.

Export endpoint: `GET /api/v1/reports/compliance?from=&to=&format=json|pdf|bundle`

Authentication for export requires the `AUDIT_EXPORT` permission scope. This scope is intentionally NOT included in the default technician or supervisor roles — only the compliance officer role gets it. This was done deliberately after the thing that happened in March. You know what thing. If you don't know, ask Jonah in private.

---

## 7. Signature Chain Verification

Each audit record is HMAC-SHA256 signed. The canonical byte representation used for signing is:

```
record_id || timestamp_utc || event_type || technician_id || splice_method || loss_db || parent_record_id
```

Fields are pipe-delimited, null fields are empty string. The HMAC key rotates quarterly. Historical records remain verifiable because we store the key version with each record — see `crypto/hmac_verify.go` line 94 (approximately, I keep renaming things, ctrl+F for `verifyWithVersion`).

Verification endpoint: `POST /api/v1/audit/verify` — accepts a record bundle, returns pass/fail + key version used.

> // TODO: the verification endpoint doesn't actually check the photo hashes yet. it just validates the primary record fields. this has been TODO since august. someone will notice eventually.

---

## 8. Known Gaps / Open Items

| Item | Owner | Priority | Status |
|---|---|---|---|
| JIRA-8827: geometry audit gap (§4 vs §2 contradiction) | Dmitri / Priya | High | stalled |
| IEC full grade classification | nobody assigned | Low | probably v2 |
| Photo hash verification in `/verify` endpoint | @rvelasquez | Medium | TODO since Aug |
| Sales-compliance accuracy (§5.2 note) | @rvelasquez | High | yikes |
| v1→v2 export migration doc review | someone | Low | written by ghost |
| Clarify retention for municipality deployments | Jonah + legal | Medium | open since Q1 |

---

## 9. Change Log

| Version | Date | Who | What |
|---|---|---|---|
| 2.3.1 | 2024-11-08 | rvelasquez | added §5.2 gap note, updated table in §5.1 |
| 2.3.0 | 2024-09-22 | dmitri.o | §7 signature chain, started §8 |
| 2.2.0 | 2024-06-14 | rvelasquez | first full draft of §4, added JIRA-8827 ref |
| 2.1.x | 2023–2024 | various | 너무 많은 변경사항 — see git log |
| 1.0 | 2023-03-04 | dmitri.o | initial skeleton |

---

*ну и хватит на сегодня — rvelasquez, 23:47*