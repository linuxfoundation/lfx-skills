<!-- Copyright The Linux Foundation and each contributor to LFX. -->
<!-- SPDX-License-Identifier: MIT -->

# V2 update semantics: PUT, PATCH, and ETag policy

Use this reference when adding or changing a `PUT` or `PATCH` endpoint in a V2 service, when reviewing one, or when
deciding how a V2 proxy should expose an ITX update. It states what the platform expects. The owning repo's design
files and docs still hold the concrete contract for each endpoint.

## Rules

### PUT is full replacement

- A `PUT` replaces the whole writable representation of the resource.
- Every writable field is required, unless it has an explicit `null` or empty clear contract.
- A `GET` representation must be safe to send back as a `PUT` by a client that changed nothing. If a field in the `GET`
  body cannot be sent back, it is read-only and the design should say so.
- A server-side exception is allowed only when it is documented in the endpoint description. For example, a field that
  only the server may change is kept from the stored record rather than taken from the request.

### PATCH is partial merge

- A `PATCH` changes only the fields the client sends.
- An omitted (nil) field is left unchanged. An explicit empty value or `null` clears it.
- Where the design language cannot tell "omitted" from "empty", do not guess. Use an explicit field mask or a
  dedicated operation type.

### Concurrency: ETag and If-Match

- Every mutable V2-owned resource returns an ETag and requires `If-Match` on external mutation.
- Exceptions are idempotent actions that the endpoint description documents as such, and internal-only endpoints.
- The ETag is returned on `GET` only. Create and update responses carry no ETag, so a client reads the resource again
  before its next update.
- ETag and `If-Match` travel in headers. They are never part of a request or response body.
- Treat the ETag as opaque. A service may derive it from a stored revision, but clients never parse it.

### Status codes

| Situation | Status |
| --- | --- |
| `If-Match` does not match the stored revision | `412 Precondition Failed` |
| `If-Match` is missing on a V2 endpoint that requires it | `428 Precondition Required` |
| `If-Match` is malformed | `400 Bad Request` |

`412` also lets a client tell a stale ETag apart from a `409` "already exists" conflict.

Some services predate this table and return different codes: committee-service and project-service return `409` for a
stale revision, and project-service returns `400` for a missing one. This is deliberate. Changing it is a breaking
change and needs a versioned contract change, so do not align it as a side effect of other work. New endpoints follow
the table.

### Proxy APIs

- A V2 proxy over an ITX API defines its own V2-facing semantics. "The backend decides" is not a contract.
- When ITX stores a revision for the resource, the V2 proxy maps it to the ETag on `GET` and to `If-Match` on `PUT`.
- ITX keeps the expected revision optional, because other clients call ITX directly:
  - Every ITX write bumps the revision, whether or not the caller sent an expected revision.
  - A write that carries an expected revision is applied conditionally and fails on a mismatch.
  - A write without one is applied unconditionally, as before.
- Existing ITX callers never send a revision, so their behavior does not change. The V2 proxy is where `If-Match` is
  enforced.
- When one V2 resource spans more than one ITX record, the V2 service derives a composite ETag from the records'
  revisions and does not store it. For example, `i7.a3` for an invitee at revision 7 and an attendee at revision 3.
- Rollout order matters. Deploy the ITX change first, then the V2 proxy, and do not let a client send `If-Match` until
  ITX is on production with the revision.

### No silent semantic changes

An endpoint never moves from merge to replace, or from replace to merge, without a version change. Treat either move as
a breaking change.

## Known deviations

These endpoints predate the policy and do not follow it. Each states its actual behavior in its Goa description. Do not
copy them into new endpoints.

- **Project base and settings `PUT`**: full replace, except that omitted `industry`, `technology` and
  `technical_activity_type` (base) and omitted `mentorship_program_admins` and `formation_lead` (settings) keep their
  stored values. An explicit empty list clears them.
- **Committee settings `PUT`**: a mix of replace and merge. Writers, auditors, the chat webhook URL and the review pair
  are merged; the review fields are tied to each other and to an import principal.
- **Committee member `PUT`**: full replace, but omitted fields take defaults (status and `appointed_by`) and the service
  fills in profile data.
- **If-Match status codes**: committee and project return 409 for a stale value and 400 for a missing one, not 412 and
  428.

Callers that update these resources should fetch, change the fields they own and send the whole document back with the
ETag from the `GET`. The platform's own clients already do this. Moving any of these endpoints to strict replace or
`PATCH`, or to 412 and 428, is a breaking change and needs a new API version.

## Annotating a Goa PUT

Every `PUT` in a Goa design states its semantics in the method description, so the generated OpenAPI shows it. Cover:

1. Whether it is a full replace or a merge.
2. Which fields, if any, the server keeps from the stored record or rejects.
3. Whether `If-Match` is required, optional, or not applicable, and which status codes a stale or missing value returns.

Example for a full-replace endpoint:

```go
Description("Replace the resource. This is a full replacement: every writable field must be sent, except fields " +
    "documented as clearable, which are cleared when omitted or null. Send the ETag from GET in If-Match; a " +
    "stale value returns 412 and a missing value returns 428.")
```

A `PUT` that is really a merge should become a `PATCH`. If it cannot change yet, say in the description that it merges
today, and track the move to the policy as its own issue rather than leaving the description silent.

## Review checklist

For a new or changed `PUT` or `PATCH`:

- The description states full replace or merge.
- Every required field is declared required in the design, not only validated in the handler.
- A `GET` body can be sent back unchanged.
- `If-Match` and the ETag are headers. A new endpoint on a V2-owned resource declares `412` and `428`; a changed
  existing endpoint keeps the status codes it returns today (see the note under the status table).
- A proxy to ITX maps the ITX revision rather than inventing its own, and ITX is deployed first.
- Nothing changes an existing endpoint between merge and replace.
