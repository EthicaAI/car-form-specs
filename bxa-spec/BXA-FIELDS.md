# Complete BXA Field Reference

This document lists all fields in the Buyer's Intent to Exchange Addendum (BXA) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts` (`offerDocumentSchema`)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Reference](#agreement-reference)
- [Property and Parties](#property-and-parties)
- [Other Property (Exchange)](#other-property-exchange)
- [Cooperation](#cooperation)
- [Failure of Exchange](#failure-of-exchange)
- [Indemnity](#indemnity)
- [Additional Terms](#additional-terms)
- [Status and Tracking](#status-and-tracking)

---

## Agreement Reference

Fields linking the BXA to its parent purchase agreement.

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | Always 'bxa' for Buyer's Intent to Exchange Addendum |
| `parent_id` | uuid | Links to the parent RPA or other purchase agreement |
| `session_id` | string | Voice/text session tracking |
| `agreement_date` | date | Date of the parent Agreement (bxa.p1.agreementDate) |

---

## Property and Parties

Inherited from the parent purchase agreement. These fields exist in `offerDocumentSchema`.

| Field | Type | Description |
|-------|------|-------------|
| `property_address` | string | Property street address (bxa.p1.propertyName) |
| `buyers` | array | Array of buyer objects — name, email, phone (bxa.p1.buyerName) |
| `sellers` | array | Array of seller names (bxa.p1.sellerName) |

---

## Other Property (Exchange)

Section 2: Identifies the like-kind property involved in the 1031 exchange.

| Field | Type | Description |
|-------|------|-------------|
| `exchange_other_property_description` | text | Description of the Other Property involved in the exchange (bxa.p2.otherPropertyDescription) |
| `exchange_other_property_tbd` | boolean | True if Other Property is to be designated later by Buyer (bxa.p2.toBeDesignated) |

**Note:** These two fields are mutually exclusive. Either the Other Property is described explicitly, or the buyer will designate it later.

---

## Cooperation

Section 3: Seller cooperation terms. These are informational/acknowledgment fields.

| Field | Type | Description |
|-------|------|-------------|
| `exchange_seller_title_accommodation` | boolean | Whether Seller has agreed in writing to take title to Other Property to accommodate Buyer (bxa.p3.accommodationToBuyer). Default: false (Seller is NOT required unless agreed in writing) |
| `exchange_seller_additional_documents` | boolean | Whether Seller agrees to execute additional documents at no cost (bxa.p3.additionalDocuments). Default: true per form language |

**Note:** Section 3A defaults to "not required" — the boolean tracks whether a separate written agreement exists. Section 3B defaults to "yes" per the form's standard language.

---

## Failure of Exchange

Section 4: Mutually exclusive election for what happens if Buyer cannot complete the exchange by Close of Escrow.

| Field | Type | Description |
|-------|------|-------------|
| `exchange_failure_option` | enum | Selected fallback: 'close_as_sale' (4A), 'extend_escrow' (4B), 'cancel_return_deposit' (4C), 'other' (4D) (bxa.p4.failureOption) |
| `exchange_failure_extend_days` | integer | Number of days to extend Close of Escrow (only when exchange_failure_option = 'extend_escrow') (bxa.p4.extendDays) |
| `exchange_failure_other_description` | text | Free text description of other action (only when exchange_failure_option = 'other') (bxa.p4.otherDescription) |

**Rules:**
- Only one option (A/B/C/D) may be selected
- `exchange_failure_extend_days` is required when option B is selected
- `exchange_failure_other_description` is required when option D is selected

---

## Indemnity

Section 5: Buyer's indemnification of other parties and agents.

| Field | Type | Description |
|-------|------|-------------|
| `exchange_indemnity` | boolean | Whether Buyer agrees to indemnify, defend, and hold harmless other Parties and Agents (bxa.p5.indemnity). Default: true per form language |

---

## Additional Terms

Section 6: Free-text field for any additional exchange-related terms.

| Field | Type | Description |
|-------|------|-------------|
| `additional_terms` | text | Any additional terms agreed upon in the exchange (bxa.p6.additionalTerms) |

---

## Status and Tracking

Inherited from the unified offer document schema.

| Field | Type | Description |
|-------|------|-------------|
| `status` | enum | 'draft', 'pending', 'accepted', 'rejected', 'expired' |
| `created_at` | datetime | Record creation time |
| `updated_at` | datetime | Last modification time |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total BXA Form Fields** | 13 data fields |
| **Fields in Schema** | 13 (100%) |
| **New Fields Added** | 5 (exchange-specific, shared with SXA) |
| **Pre-existing Fields Reused** | 8 (from header / offerDocumentSchema) |
| **Signature Fields (excluded)** | 4 (Buyer x2, Seller x2 — handled by e-sign) |
| **Informational Paragraphs** | 2 (Section 7: Tax/Legal Advisory, Section 8: Scope of Broker Duty) |

### Fields Added in This Spec (5 new schema fields)

| Field | Type | Section |
|-------|------|---------|
| `exchange_other_property_description` | text | 2 |
| `exchange_other_property_tbd` | boolean | 2 |
| `exchange_failure_option` | enum: 'close_as_sale', 'extend_escrow', 'cancel_return_deposit', 'other' | 4 |
| `exchange_failure_extend_days` | integer | 4B |
| `exchange_failure_other_description` | text | 4D |

**Note:** The cooperation fields (3A, 3B) and indemnity field (5) use existing boolean patterns. The `agreement_date` field uses the existing date pattern. The `additional_terms` field is reused from the shared schema. These 5 new fields are shared across BXA and SXA (Seller's Intent to Exchange Addendum) and will be reused when SXA is spec'd.
