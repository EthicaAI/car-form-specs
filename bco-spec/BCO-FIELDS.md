# Complete BCO Field Reference

This document lists all fields in the Buyer Counter Offer (BCO) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts` (`offerDocumentSchema`)
**Last Updated:** 2026-02-07

---

## Field Categories

- [Counter Offer Identification](#counter-offer-identification)
- [Reference Document](#reference-document)
- [Property & Parties](#property--parties)
- [Counter Offer Terms](#counter-offer-terms)
- [Attached Addenda](#attached-addenda)
- [Expiration](#expiration)
- [Offer Execution](#offer-execution)
- [Acceptance](#acceptance)
- [Late Acceptance](#late-acceptance)
- [Status & Tracking](#status--tracking)
- [Timestamps](#timestamps)

---

## Counter Offer Identification

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | Always 'bco' for Buyer Counter Offer |
| `parent_id` | uuid | Links to the parent document being countered |
| `counter_offer_number` | number | Sequential BCO number (BCO No. ___) |
| `session_id` | string | Voice/text session tracking |
| `agent_id` | string | Creating agent |

---

## Reference Document

Fields identifying the document this BCO responds to.

| Field | Type | Description |
|-------|------|-------------|
| `responding_to_type` | enum | 'sco', 'smco', 'other' — what document type is being countered |
| `responding_to_number` | number | The SCO/SMCO number being countered |
| `responding_to_other` | string | Description if responding to "Other" document type |
| `responding_to_date` | string | Date of the document being countered |
| `responding_to_description` | string | Free text identifying the referenced offer |

---

## Property & Parties

Inherited from the parent offer chain. These fields exist in `offerDocumentSchema`.

| Field | Type | Description |
|-------|------|-------------|
| `property_address` | string | Property street address |
| `property_city` | string | City |
| `property_county` | string | County |
| `property_zip` | string | Zip code |
| `buyers` | array | Array of buyer objects (name, email, phone) |
| `sellers` | array | Array of seller names (from form header) |

---

## Counter Offer Terms

| Field | Type | Description |
|-------|------|-------------|
| `liquidated_damages` | boolean | Whether liquidated damages paragraph is included |
| `arbitration_clause` | boolean | Whether arbitration paragraph is included |
| `additional_terms` | string | Section 1D: Other Terms (free text) |
| `overridden_fields` | array | List of field names overridden from parent offer |

**Note:** Sections 1B (down payment/loan proportional adjustment) and 1C (appraisal gap preservation) describe default behavioral rules. They are not data-entry fields — they define how the system should auto-adjust financial terms when the counter offer changes the purchase price.

---

## Attached Addenda

| Field | Type | Description |
|-------|------|-------------|
| `counter_attached_addenda` | array of strings | Names of addenda attached to this counter offer |
| `counter_addendum_numbers` | array of numbers | Specific addendum numbers referenced |

---

## Expiration

| Field | Type | Description |
|-------|------|-------------|
| `expiration_type` | enum | 'default_3day', 'custom' — whether using default or custom expiration |
| `expiration_date_time` | datetime | Computed or custom expiration timestamp |
| `expires_at` | datetime | Resolved expiration (same as expiration_date_time when set) |

**Default rule:** 5:00 PM on the 3rd Day after the last buyer signature date.

---

## Offer Execution

| Field | Type | Description |
|-------|------|-------------|
| `offer_time` | string | Date/time buyer signed the counter offer (Section 3) |
| `buyer_offer_dates` | array | Per-buyer signature dates (when multiple buyers) |

---

## Acceptance

| Field | Type | Description |
|-------|------|-------------|
| `subject_to_counter` | boolean | Section 4: Seller acceptance is subject to attached counter |
| `subject_to_counter_id` | uuid | ID of the SCO/SMCO attached to acceptance |
| `acceptance_time` | string | Date/time seller signed acceptance (Section 4) |
| `seller_acceptance_dates` | array | Per-seller signature dates (when multiple sellers) |

---

## Late Acceptance

Section 5: Applies when seller signs after the BCO expiration date.

| Field | Type | Description |
|-------|------|-------------|
| `late_acceptance` | boolean | Whether this BCO was accepted late |
| `late_acceptance_ratified` | boolean | Whether buyer ratified the late acceptance |
| `late_acceptance_date` | datetime | Date buyer ratified the late acceptance |

**Rule:** If seller signs after expiration (Section 2A), acceptance is only binding if buyer ratifies within 5:00 PM on the 3rd Day after seller's late signature. All time periods reset upon delivery of Late Acceptance.

---

## Status & Tracking

Inherited from the unified offer document schema.

| Field | Type | Description |
|-------|------|-------------|
| `status` | enum | 'draft', 'pending', 'accepted', 'rejected', 'countered', 'expired', 'withdrawn' |
| `approved_by_agent` | boolean | Agent approval flag |
| `created_by` | enum | 'buyer', 'agent', 'seller' |

---

## Timestamps

| Field | Type | Description |
|-------|------|-------------|
| `created_at` | datetime | Record creation time |
| `updated_at` | datetime | Last modification time |
| `expires_at` | datetime | Expiration timestamp |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total BCO Form Fields** | 28 data fields |
| **Fields in Schema** | 28 (100%) |
| **New Fields Added** | 15 (shared across BCO/SCO/SMCO) |
| **Pre-existing Fields Reused** | 13 (from unified offerDocumentSchema) |
| **Signature Fields (excluded)** | 8 (handled by e-sign integration) |
| **Informational Paragraphs** | 2 (1B, 1C — behavioral rules, not data entry) |
| **Ancillary Forms Referenced** | WOO, SCO, SMCO, ADM |
