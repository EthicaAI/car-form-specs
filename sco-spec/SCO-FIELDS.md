# Complete SCO Field Reference

This document lists all fields in the Seller Counter Offer (SCO) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts` (`offerDocumentSchema`)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Counter Offer Identification](#counter-offer-identification)
- [Reference Document](#reference-document)
- [Property & Parties](#property--parties)
- [Counter Offer Terms](#counter-offer-terms)
- [Attached Addenda (Generic)](#attached-addenda-generic)
- [SCO-Specific Addenda Checkboxes](#sco-specific-addenda-checkboxes)
- [Expiration](#expiration)
- [Marketing to Other Buyers](#marketing-to-other-buyers)
- [Offer Execution (Seller Signs)](#offer-execution-seller-signs)
- [Acceptance (Buyer Signs)](#acceptance-buyer-signs)
- [Late Acceptance](#late-acceptance)
- [Status & Tracking](#status--tracking)
- [Timestamps](#timestamps)

---

## Counter Offer Identification

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | Always 'sco' for Seller Counter Offer |
| `parent_id` | uuid | Links to the parent document being countered (RPA or BCO) |
| `counter_offer_number` | number | Sequential SCO number ("SELLER COUNTER OFFER No. ___") |
| `session_id` | string | Voice/text session tracking |
| `agent_id` | string | Creating agent |

---

## Reference Document

Fields identifying the document this SCO responds to. The SCO header reads: "This is a counter offer to the Purchase Agreement, OR Buyer Counter Offer No.___, Other___".

| Field | Type | Description |
|-------|------|-------------|
| `responding_to_type` | enum | 'rpa', 'bco', 'other' -- what document type is being countered |
| `responding_to_number` | number | The BCO number being countered (when `responding_to_type = 'bco'`) |
| `responding_to_other` | string | Description if responding to "Other" document type |
| `responding_to_date` | string | "dated ___" -- date of the document being countered |
| `responding_to_description` | string | Free text identifying the referenced offer (the "Offer" reference) |

**Note:** Unlike the BCO (which counters an SCO or SMCO), the SCO can counter the original Purchase Agreement directly. When the Purchase Agreement is selected, `responding_to_type = 'rpa'` and `responding_to_number` is not applicable.

---

## Property & Parties

Inherited from the parent offer chain. These fields exist in `offerDocumentSchema`.

| Field | Type | Description |
|-------|------|-------------|
| `property_address` | string | "property known as ___" -- Property street address |
| `property_city` | string | City |
| `property_county` | string | County |
| `property_zip` | string | Zip code |
| `buyers` | array | Array of buyer objects (name, email, phone) -- "between ___ ('Buyer')" |
| `sellers` | array | Array of seller objects (name, email, phone) -- "and ___ ('Seller')" |

---

## Counter Offer Terms

| Field | Type | Description |
|-------|------|-------------|
| `liquidated_damages` | boolean | Whether Liquidated Damages paragraph is included (Section 1A) |
| `arbitration_clause` | boolean | Whether Arbitration of Disputes paragraph is included (Section 1A) |
| `additional_terms` | string | Section 1D: "OTHER TERMS:" free text (10 lines on printed form) |
| `overridden_fields` | array | List of field names overridden from parent offer |

**Note on Section 1A:** Both the Liquidated Damages and Arbitration paragraphs in the Offer require initials by all parties. If either paragraph is not initialed by all parties, it is excluded from the final agreement unless specifically referenced for inclusion in 1D or in another counter offer or addendum.

**Note on Sections 1B and 1C:** These describe default behavioral rules, not data-entry fields:
- **1B:** Down payment and loan amounts adjust proportionally when the counter changes the purchase price. Initial/increased deposits and seller credits remain unchanged from the original offer.
- **1C:** The appraisal gap (difference between offered price and appraisal contingency amount) remains fixed. The appraisal contingency value adjusts by deducting the original gap from the new price. Example on form: $1M offer with $950K contingency = $50K gap. Counter to $1.2M adjusts contingency to $1.15M.

---

## Attached Addenda (Generic)

Generic addenda fields shared across BCO/SCO/SMCO.

| Field | Type | Description |
|-------|------|-------------|
| `counter_attached_addenda` | array of strings | Names of addenda attached to this counter offer (includes "Other" text entries) |
| `counter_addendum_numbers` | array of numbers | Specific ADM addendum numbers referenced ("Addendum No. ___") |

**Incorporation rule:** All attached documents are incorporated into this SCO when signed and delivered by both parties. If both parties do not sign and deliver all attached addenda, then any acceptance of this SCO is not valid.

---

## SCO-Specific Addenda Checkboxes

The SCO form pre-prints seven named addenda checkboxes in Section 1E. These are tracked as individual boolean fields for precise form mapping. The BCO form does NOT have these pre-printed checkboxes.

| Field | Type | Description |
|-------|------|-------------|
| `sco_addendum_buo` | boolean | Back Up Offer Addendum (C.A.R. Form BUO) |
| `sco_addendum_sip` | boolean | Seller License to Remain in Possession Addendum (C.A.R. Form SIP) -- occupancy up to 29 days |
| `sco_addendum_sprp` | boolean | Seller Purchase of Replacement Property (C.A.R. Form SPRP) |
| `sco_addendum_topa` | boolean | Tenant Occupied Property Addendum (C.A.R. Form TOPA) |
| `sco_addendum_rlas` | boolean | Residential Lease After Sale (C.A.R. Form RLAS) -- occupancy for 30 or more days |
| `sco_addendum_sxa` | boolean | Seller Intent to Exchange Addendum (C.A.R. Form SXA) |

**Why seller-specific:** These addenda address seller-initiated concerns: post-close possession, replacement property contingencies, 1031 exchanges, tenant situations, and backup offers.

---

## Expiration

| Field | Type | Description |
|-------|------|-------------|
| `expiration_type` | enum | 'default_3day', 'custom' -- whether using default or custom expiration |
| `expiration_date_time` | datetime | Computed or custom expiration timestamp |
| `expires_at` | datetime | Resolved expiration (same as expiration_date_time when set) |

**Default rule (Section 2A):** SCO is revoked and deposits returned unless by 5:00 PM on the 3rd Day after seller signs in Section 4 (if more than one signature, then the last signature date):
(i) it is signed in Section 5 by Buyer, AND
(ii) a copy of the signed SCO is delivered to Seller or Seller's Authorized Agent.

**Custom override:** "(or by ___ AM/PM on ___ (date))" -- allows seller to specify a different expiration.

**Additional revocation (Sections 2B, 2C):**
- 2B: Seller withdraws SCO before buyer acceptance (WOO form may be used)
- 2C: Seller accepts another offer before buyer acceptance

---

## Marketing to Other Buyers

| Field | Type | Description |
|-------|------|-------------|
| `sco_marketing_to_others` | boolean | Workflow tracking: seller marketing acknowledgment (Section 3) |

**Note:** Section 3 is informational/advisory text with no fillable field on the form. It states the seller has the right to continue offering the property for sale and accept any other offer received prior to buyer's acceptance as specified in 2A and 5. It advises the seller to withdraw this SCO before accepting another offer. The boolean field tracks workflow acknowledgment, not a form checkbox.

---

## Offer Execution (Seller Signs)

Section 4: Seller makes this counter offer and acknowledges receipt of a copy. By making this counter offer, any previous offer or counter offer can no longer be accepted. This counter offer is valid regardless of whether any previous offer or counter offer expired by its terms. Terms of referenced documents are incorporated unless Otherwise Agreed.

| Field | Type | Description |
|-------|------|-------------|
| `offer_time` | string | Date/time seller signed the counter offer (Section 4, last signature date) |
| `seller_offer_dates` | array of strings | Per-seller signature dates when multiple sellers sign |

---

## Acceptance (Buyer Signs)

Section 5 (Page 2): Buyer accepts the SCO and acknowledges receipt of a copy.

| Field | Type | Description |
|-------|------|-------------|
| `subject_to_counter` | boolean | Whether buyer acceptance is subject to an attached Buyer Counter Offer |
| `subject_to_counter_number` | number | "BUYER COUNTER OFFER No. ___" -- the BCO number attached to acceptance |
| `subject_to_counter_id` | uuid | ID of the BCO document attached to acceptance (system-resolved) |
| `acceptance_time` | string | Date/time buyer signed acceptance (Section 5) |
| `buyer_acceptance_dates` | array of strings | Per-buyer signature dates when multiple buyers sign |

---

## Late Acceptance

Section 6 (Page 2): Applies when buyer's signature date in Section 5 is after the expiration specified in Section 2A. Seller must ratify.

| Field | Type | Description |
|-------|------|-------------|
| `late_acceptance` | boolean | Whether this SCO was accepted late (buyer signed after expiration) |
| `late_acceptance_ratified` | boolean | Whether seller ratified the late acceptance |
| `late_acceptance_date` | datetime | Date seller signed the late acceptance ratification |

**Rule:** Buyer's late acceptance is only binding if seller agrees by signing Section 6 and delivering a copy before 5:00 PM on the 3rd Day after the date the SCO is signed in Section 5 (buyer's late signature). All time periods in the Agreement begin upon delivery of this Late Acceptance.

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
| **Total SCO Form Fields** | 35 data fields |
| **Fields in Schema** | 35 (100%) |
| **New Fields Added (SCO-specific)** | 10 |
| **Pre-existing Fields Reused** | 25 (from unified offerDocumentSchema + BCO additions) |
| **Signature Fields (excluded)** | 8 (handled by e-sign integration) |
| **Informational Paragraphs** | 3 (1B, 1C, Section 3 -- behavioral rules / advisory text) |
| **Ancillary Forms Referenced** | WOO, BCO, ADM, BUO, SIP, SPRP, TOPA, RLAS, SXA |

### SCO-Specific Fields (10 new schema fields, all already in schema)

| Field | Type | Section | Schema Line |
|-------|------|---------|-------------|
| `sco_addendum_buo` | boolean | 1E | 1048 |
| `sco_addendum_sip` | boolean | 1E | 1049 |
| `sco_addendum_sprp` | boolean | 1E | 1050 |
| `sco_addendum_topa` | boolean | 1E | 1051 |
| `sco_addendum_rlas` | boolean | 1E | 1052 |
| `sco_addendum_sxa` | boolean | 1E | 1053 |
| `sco_marketing_to_others` | boolean | 3 | 1056 |
| `seller_offer_dates` | array of strings | 4 | 1057 |
| `subject_to_counter_number` | number | 5 | 1058 |
| `buyer_acceptance_dates` | array of strings | 5 | 1059 |

### Shared Counter Offer Fields Reused from BCO (15 fields)

| Field | Type | Origin |
|-------|------|--------|
| `counter_offer_number` | number | BCO spec |
| `responding_to_type` | enum | BCO spec (expanded for SCO) |
| `responding_to_number` | number | BCO spec |
| `responding_to_other` | string | BCO spec |
| `responding_to_date` | string | BCO spec |
| `responding_to_description` | string | BCO spec |
| `counter_attached_addenda` | array of strings | BCO spec |
| `counter_addendum_numbers` | array of numbers | BCO spec |
| `expiration_type` | enum | BCO spec |
| `late_acceptance` | boolean | BCO spec |
| `late_acceptance_ratified` | boolean | BCO spec |
| `late_acceptance_date` | datetime | BCO spec |
| `subject_to_counter` | boolean | BCO spec |
| `subject_to_counter_id` | uuid | BCO spec |
| `sellers` | array of objects | BCO spec |
