# Organiser Events API (partners / integrations)

Agent-oriented guide for building against the **organiser** Events REST API on the TiQR backend.

> **SDK status:** `apis.tiqr` does **not** wrap these endpoints yet. Call HTTP directly with `fetch` / axios / etc. Participant (buyer) APIs remain under `tiqr.participant` — see [EVENTS.md](./EVENTS.md).

**Base path:** `{BASE_URL}/organiser/…`  
Example `BASE_URL`: `https://api.example.com/api/be` (same origin rewrite as the SDK’s `baseUrl`).

**Auth for almost all organiser routes:** `Authorization: Bearer <access_token>`  
**Exception:** `POST /organiser/authenticate/session/` is public (exchanges the session secret for a JWT).

---

## Quick start for coding agents

Copy this checklist into your plan:

1. The **organiser downloads a session key from the TiQR UI** (one-time JSON download). You do **not** create or manage keys via API.
2. From that JSON, take `session_id` and store it in your secrets vault. Treat it as a long-lived credential.
3. Exchange `session_id` at `POST /organiser/authenticate/session/` → receive `access_token` (JWT).
4. Call organiser endpoints with `Authorization: Bearer <access_token>`.
5. On `401`, re-exchange the same `session_id` for a fresh JWT (until the organiser revokes/expires the key in the UI).
6. Use `event_id` you already know (from the organiser / dashboard). Tickets and discounts nest under `/organiser/event/{event_id}/…`.
7. Treat monetary `amount` / `ticket_amount` values as **integers in the same units as ticket `amount`** on this API (not floats).

Do **not** send `session_id` as a Bearer token on organiser routes. Always exchange it for a JWT first.

---

## Credentials (UI-managed)

| Concept | What it is |
|---------|------------|
| Session key file | JSON the organiser downloads **once** from the TiQR dashboard |
| `session_id` | UUID inside that file — the secret your integration stores |
| JWT (`access_token`) | Short-lived token from the authenticate endpoint; send as `Authorization: Bearer …` |

Organisers create, download, and revoke keys **only in the UI**. This document does not cover key-management HTTP APIs.

Typical download payload the organiser shares with you:

```json
{
  "session_id": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
  "name": "Partner integration",
  "authenticate_url": "/organiser/authenticate/session/"
}
```

If the secret is lost, the organiser creates a new key in the UI and gives you a new `session_id`. If they revoke the key in the UI, authenticate starts returning **400** `Session expired`.

```mermaid
sequenceDiagram
    actor Org as Organiser
    participant UI as TiQR dashboard (UI)
    participant Partner as Partner integration
    participant Auth as POST /organiser/authenticate/session/
    participant API as /organiser/event/{id}/…

    Org->>UI: Create + download session key
    UI-->>Org: JSON with session_id (once)
    Org->>Partner: Hand off session_id (vault)

    Partner->>Auth: {session_id, lifetime_in_days?}
    Auth-->>Partner: {access_token, user}
    Partner->>API: Authorization: Bearer access_token
```

---

## 1. Exchange `session_id` → JWT

```http
POST /organiser/authenticate/session/
Content-Type: application/json
```

No `Authorization` header.

### Request

```json
{
  "session_id": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
  "lifetime_in_days": 30
}
```

| Field | Type | Required | Default |
|-------|------|----------|---------|
| `session_id` | UUID string | yes | — |
| `lifetime_in_days` | number | no | `30` |

### Success `200`

```json
{
  "access_token": "<jwt>",
  "user": { "id": 123, "email": "organiser@example.com" }
}
```

Use:

```http
Authorization: Bearer <access_token>
```

on all subsequent organiser calls.

### Errors `400`

| Condition | Body |
|-----------|------|
| Missing `session_id` | `{ "message": "session_id is required" }` |
| Unknown / expired / archived session | `{ "message": "Session expired" }` |

### Integration snippet (TypeScript)

```typescript
const BASE = process.env.TIQR_API_BASE_URL!; // e.g. https://…/api/be
const SESSION_ID = process.env.TIQR_ORGANISER_SESSION_ID!; // from downloaded JSON

async function getOrganiserAccessToken(): Promise<string> {
  const res = await fetch(`${BASE}/organiser/authenticate/session/`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ session_id: SESSION_ID, lifetime_in_days: 30 }),
  });
  if (!res.ok) {
    throw new Error(`auth failed: ${res.status} ${await res.text()}`);
  }
  const data = (await res.json()) as { access_token: string };
  return data.access_token;
}

async function organiserFetch(path: string, init: RequestInit = {}) {
  const token = await getOrganiserAccessToken(); // or cache until near expiry
  const res = await fetch(`${BASE}${path}`, {
    ...init,
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${token}`,
      ...(init.headers ?? {}),
    },
  });
  return res;
}
```

**Caching tip:** reuse `access_token` until it fails with `401`, then re-exchange. The `session_id` can be exchanged repeatedly until the organiser revokes or expires the key in the UI.

---

## 2. Tickets (organiser)

Nested under an event you can edit (owner or accepted collaborator with edit rights).

Prefix: `/organiser/event/{event_id}/ticket/`

| Action | Method | Path | Auth |
|--------|--------|------|------|
| List | `GET` | `/organiser/event/{event_id}/ticket/` | Bearer |
| Create | `POST` | `/organiser/event/{event_id}/ticket/` | Bearer |
| Retrieve | `GET` | `/organiser/event/{event_id}/ticket/{ticket_id}/` | Bearer |
| Update | `PUT` / `PATCH` | `/organiser/event/{event_id}/ticket/{ticket_id}/` | Bearer |
| Delete | `DELETE` | `/organiser/event/{event_id}/ticket/{ticket_id}/` | Bearer |

List returns a lighter ticket shape; create/retrieve/update return the full ticket payload (including nested `form` / `event` on read).

### Create / update body (common fields)

```json
{
  "type": "General Admission",
  "description": "Entry to main hall",
  "amount": 499,
  "has_limit": true,
  "limit": 200,
  "sale_start_date": "2026-04-01T00:00:00Z",
  "sale_end_date": "2026-04-10T18:00:00Z",
  "fee_paid_by_buyer": true,
  "allow_bulk_booking": false,
  "minimum_booking": 1,
  "maximum_booking": 10,
  "form": 42,
  "message": "Show this QR at the gate",
  "sequence": 1,
  "whatsapp_group_link": "",
  "per_user_limit": 0,
  "collect_individual_booking_information": false,
  "allow_waitlist": false,
  "supports_custom_amount": false,
  "minimum_custom_amount": 0
}
```

| Field | Type | Notes |
|-------|------|-------|
| `type` | string | Ticket name / label (not an enum) |
| `amount` | int | Price. Paid tickets (`amount > 0` or `supports_custom_amount`) require organiser KYC provisional or approved |
| `has_limit` / `limit` | bool / int | Inventory cap. Lowering `limit` below sold+reserved → **400** |
| `form` | int? | Registration form id. If omitted on create, the event’s registration form is attached automatically |
| `sale_start_date` / `sale_end_date` | ISO datetime | Sale window |
| `fee_paid_by_buyer` | bool | Who pays platform fee |
| `allow_bulk_booking` | bool | Multi-attendee checkout |
| `minimum_booking` / `maximum_booking` | int | Per-order quantity bounds |
| `sequence` | int | Display order |
| `supports_custom_amount` / `minimum_custom_amount` | bool / int | Pay-what-you-want style tickets |

`event` is injected from the URL (`event_id`); you do not need to send it (write-only if present).

### Example: create ticket

```http
POST /organiser/event/123/ticket/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "type": "Stag",
  "description": "Single entry",
  "amount": 999,
  "has_limit": true,
  "limit": 100,
  "sale_start_date": "2026-04-01T00:00:00Z",
  "sale_end_date": "2026-04-10T18:00:00Z",
  "fee_paid_by_buyer": true,
  "allow_bulk_booking": false,
  "minimum_booking": 1,
  "maximum_booking": 4,
  "sequence": 1
}
```

### Example: list tickets

```http
GET /organiser/event/123/ticket/
Authorization: Bearer <access_token>
```

Response items include `remaining_tickets` (`-1` if unlimited), `addons`, fee fields, etc.

### Permissions / errors

| Case | Typical status |
|------|----------------|
| Not owner/collaborator on event | **400** on create (validation), **404** on update of foreign ticket |
| Paid ticket + organiser KYC not provisional/approved | **400** on `amount` |
| Limit below sold+reserved | **400** on `limit` |

Related nested routes (out of scope for this doc’s deep dive, but available):

- `/organiser/event/{event_id}/ticket/{ticket_id}/addon/` — per-ticket addons  
- `/organiser/event/{event_id}/addon/` — event-level addons linked to tickets  

---

## 3. Discount coupons (organiser)

Prefix: `/organiser/event/{event_id}/discount_coupon/`

Requires event **read** access to list/retrieve; **edit** access to create/update/delete.

| Action | Method | Path | Auth |
|--------|--------|------|------|
| List | `GET` | `/organiser/event/{event_id}/discount_coupon/` | Bearer |
| Create | `POST` | `/organiser/event/{event_id}/discount_coupon/` | Bearer |
| Retrieve | `GET` | `/organiser/event/{event_id}/discount_coupon/{id}/` | Bearer |
| Partial update | `PATCH` | `/organiser/event/{event_id}/discount_coupon/{id}/` | Bearer |
| Delete | `DELETE` | `/organiser/event/{event_id}/discount_coupon/{id}/` | Bearer |

Pagination: limit/offset (default limit **50**, max **100**). List responses also include top-level `stats`.

### Discount types

| `type` value | Meaning |
|--------------|---------|
| `coupon` | Code-based discount (buyer enters `code`) — most common for partners |
| `flat` | Auto-applied flat discount on tickets |
| `group` | Quantity / group pricing (`minimum_usage`) |
| `referral` | Requires `referral_user_email` on create |

Unique together: `(event, code, type)`.

### List query params

| Param | Values | Notes |
|-------|--------|-------|
| `search` | string | Case-insensitive match on `code` |
| `status` | `all` \| `active` \| `paused` | `paused` = `available_to` in the past |
| `usage` | `all` \| `limited` \| `unlimited` | Unlimited ≈ `max_number_of_uses >= 100000` |
| `limit` / `offset` | int | Pagination |

### List response shape

```json
{
  "count": 2,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 10,
      "type": "coupon",
      "code": "SAVE10",
      "available_from": "…",
      "available_to": "…",
      "max_number_of_uses": 10,
      "number_of_uses": 2,
      "applicable_tickets": [
        {
          "ticket": { "id": 55, "type": "Stag" },
          "amount_after_discount": 899
        }
      ]
    }
  ],
  "stats": { "total": 2, "active": 1, "paused": 1 }
}
```

`stats` is computed on the **unfiltered** event coupon set (ignores `search` / `usage` filters).

### Create body

```json
{
  "event": 123,
  "type": "coupon",
  "code": "SAVE10",
  "max_number_of_uses": 100,
  "minimum_usage": 1,
  "available_from": "2026-04-01T00:00:00Z",
  "available_to": "2026-04-10T18:00:00Z",
  "ticket_amount": {
    "55": 899,
    "56": 1499
  },
  "affiliate_users": ["partner@example.com"],
  "referral_user_email": "referrer@example.com"
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `event` | int | yes | Must match `{event_id}` in the URL |
| `type` | string | yes | One of `coupon` \| `flat` \| `group` \| `referral` |
| `code` | string ≤30 | for `coupon` | Buyer-facing code |
| `ticket_amount` | `{ [ticketId: string]: number }` | yes on create | **Price after discount** per ticket id (integer). Not a percent off |
| `max_number_of_uses` | int | no | Default `100000` ≈ unlimited |
| `minimum_usage` | int | no | Used by `group` type |
| `available_from` / `available_to` | ISO datetime | no | If omitted, defaults to `from=now`, `to=event.end_date` |
| `affiliate_users` | email[] | no | Matched to existing users |
| `referral_user_email` | email | **required if** `type=referral` | Creates/gets user by email |

### Example: create code coupon

```http
POST /organiser/event/123/discount_coupon/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "event": 123,
  "type": "coupon",
  "code": "EARLYBIRD",
  "max_number_of_uses": 50,
  "ticket_amount": { "55": 799 }
}
```

### Partial update (`PATCH`) — allowed fields only

```json
{
  "available_from": "2026-04-01T00:00:00Z",
  "available_to": "2026-04-05T00:00:00Z",
  "max_number_of_uses": 25,
  "minimum_usage": 1
}
```

You **cannot** change `code`, `type`, or `ticket_amount` via PATCH. To change pricing mapping, create a new coupon (and optionally delete/pause the old one by setting `available_to` to now).

### Pause a coupon

```http
PATCH /organiser/event/123/discount_coupon/10/
Authorization: Bearer <access_token>
Content-Type: application/json

{ "available_to": "2026-03-01T00:00:00Z" }
```

(Use a timestamp in the past or “now”.)

### Buyer-side validation (participant)

Partners who need to **apply** a code at checkout use the public participant API (also in SDK):

`GET /participant/event/{event_id}/discount_coupon/{code}/?ticket_id=&quantity=`

See [EVENTS.md](./EVENTS.md#discounts--tiqrparticipantdiscounts). Pass returned coupon `id` as `applied_discount` when creating a booking.

---

## 4. End-to-end partner recipe

```text
A. Organiser (TiQR UI, once)
   1. Creates + downloads a session key in the dashboard
   2. Shares the JSON (session_id) with the partner vault
   3. Notes event_id = 123

B. Partner service (runtime)
   1. POST /organiser/authenticate/session/ { session_id }
   2. Cache access_token
   3. GET  /organiser/event/123/ticket/           → inventory
   4. POST /organiser/event/123/ticket/          → add tier (optional)
   5. POST /organiser/event/123/discount_coupon/ → create EARLYBIRD
   6. On 401 → repeat step 1

C. Revocation (organiser UI)
   Organiser revokes/archives the key in the dashboard
   → partner authenticate starts failing with Session expired
```

---

## 5. Error cheat sheet

| Status | When |
|--------|------|
| `400` | Validation (ticket/discount fields), missing/expired/revoked `session_id` on authenticate |
| `401` | Missing/invalid Bearer JWT on protected routes |
| `403` | No edit access on event for discount/ticket write |
| `404` | Unknown id / ticket not visible to this user |

---

## 6. Related docs

| Doc | Contents |
|-----|----------|
| [EVENTS.md](./EVENTS.md) | Participant discovery, tickets read, coupon validate, bookings |
| [PARTICIPANT.md](./PARTICIPANT.md) | Short buyer recipes + SDK |
| [API.md](./API.md) | Full `apis.tiqr` SDK table (no organiser client yet) |
