# Complete SMCO Field Reference

This document lists all fields in the Seller Multiple Counter Offer (SMCO) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts` (`offerDocumentSchema`)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Counter Offer Identification](#counter-offer-identification)
- [Reference Document](#reference-document)
- [Property & Parties](#property--parties)
- [Counter Offer Terms](#counter-offer-terms)
- [Attached Addenda](#attached-addenda)
- [Binding Effect](#binding-effect)
- [Offer Expiration](#offer-expiration)
- [Offer Execution (Seller Signs)](#offer-execution-seller-signs)
- [Acceptance Expiration](#acceptance-expiration)
- [Buyer Acceptance](#buyer-acceptance)
- [Seller Selection](#seller-selection)
- [Back-Up Position](#back-up-position)
- [Late Acceptance](#late-acceptance)
- [Status & Tracking](#status--tracking)
- [Timestamps](#timestamps)

---

## Counter Offer Identification

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | Always 'smco' for Seller Multiple Counter Offer |
| `parent_id` | uuid | Links to the parent document being countered (RPA or BCO) |
| `counter_offer_number` | number | Sequential SMCO number (SMCO No. ___) |
| `session_id` | string | Voice/text session tracking |
| `agent_id` | string | Creating agent |

---

## Reference Document

Fields identifying the document this SMCO responds to.

| Field | Type | Description |
|-------|------|-------------|
| `responding_to_type` | enum | 'bco', 'other' -- what document type is being countered. Default (null) means Purchase Agreement. |
| `responding_to_number` | number | The BCO number being countered (if applicable) |
| `responding_to_other` | string | Description if responding to "Other" document type |
| `responding_to_date` | string | Date of the document being countered |

Note: The SMCO's header says "This is a counter offer to the Purchase Agreement, OR Buyer Counter Offer No. ___, Other ___". This means the SMCO can counter a purchase agreement directly (the most common case) or a BCO.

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
| `sellers` | array | Array of seller objects (name, email, phone) |

---

## Counter Offer Terms

| Field | Type | Description |
|-------|------|-------------|
| `liquidated_damages` | boolean | Whether liquidated damages paragraph is included |
| `arbitration_clause` | boolean | Whether arbitration paragraph is included |
| `additional_terms` | string | Section 1E: Other Terms (free text, 6 lines) |
| `overridden_fields` | array | List of field names overridden from parent offer |

**Note:** Sections 1A-1D describe default behavioral rules:
- **1A:** Liquidated Damages and Arbitration paragraphs require initials by all parties; if not initialed, excluded unless referenced in 1E.
- **1B:** Down payment and loan amounts adjust proportionally when price changes; deposits and seller credits stay fixed.
- **1C:** Appraisal gap (difference between price and appraisal contingency) stays fixed; contingency value adjusts with new price.
- **1D:** Any previous unaccepted Seller Counter Offer is automatically withdrawn and revoked.

---

## Attached Addenda

| Field | Type | Description |
|-------|------|-------------|
| `counter_attached_addenda` | array of strings | Names of addenda attached to this counter offer |
| `counter_addendum_numbers` | array of numbers | Specific ADM addendum numbers referenced |

Section 1F pre-prints the following addenda checkboxes (all stored in `counter_attached_addenda`):
- ADM (Addendum No. ___)
- BUO (Back Up Offer Addendum)
- SIP (Seller License to Remain in Possession -- up to 29 days)
- SPRP (Seller Purchase of Replacement Property)
- TOPA (Tenant Occupied Property Addendum)
- RLAS (Residential Lease After Sale -- 30+ days)
- SXA (Seller Intent to Exchange Addendum)
- Two "Other" free text fields

---

## Binding Effect

| Field | Type | Description |
|-------|------|-------------|
| `smco_binding_complete` | boolean | Whether all 4 binding steps are complete: Seller signs para 5, Buyer signs para 7, Seller signs para 8, Buyer receives copy |

Note: This is the key differentiator from SCO/BCO. The SMCO is sent to multiple buyers simultaneously. It only becomes binding for one buyer when the seller *selects* that buyer in paragraph 8 after the buyer has accepted in paragraph 7.

---

## Offer Expiration

Section 3: Controls when Buyer must sign paragraph 7.

| Field | Type | Description |
|-------|------|-------------|
| `expiration_type` | enum | 'default_3day', 'custom' -- whether using default or custom expiration |
| `expiration_date_time` | datetime | Computed or custom expiration timestamp |
| `expires_at` | datetime | Resolved expiration (same as expiration_date_time when set) |

**Default rule:** 5:00 PM on the 3rd Day after the last seller signature date in paragraph 5.

---

## Offer Execution (Seller Signs)

Section 5: The seller makes the counter offer.

| Field | Type | Description |
|-------|------|-------------|
| `offer_time` | string | Date/time seller signed the counter offer (Section 5) |
| `seller_offer_dates` | array of strings | Per-seller signature dates (when multiple sellers) |

Note: In SMCO, the *seller* makes the offer (para 5), unlike BCO where the *buyer* makes the offer. The seller sends the same (or different) SMCO to multiple prospective buyers.

---

## Acceptance Expiration

Section 6: Controls when Seller must sign paragraph 8 (select a buyer). This is a second, distinct deadline.

| Field | Type | Description |
|-------|------|-------------|
| `smco_acceptance_expiration_type` | enum | 'default_4day', 'custom' -- whether using default or custom acceptance expiration |
| `smco_acceptance_expiration_datetime` | datetime | Computed or custom acceptance expiration timestamp |

**Default rule:** 5:00 PM on the 4th Day after the last seller signature date in paragraph 5.

Note: This is distinct from `expiration_date_time` (Section 3). Section 3 = deadline for buyer to accept. Section 6 = deadline for seller to select.

---

## Buyer Acceptance

Section 7: Buyer accepts the SMCO.

| Field | Type | Description |
|-------|------|-------------|
| `acceptance_time` | string | Date/time buyer signed acceptance (Section 7) |
| `buyer_offer_dates` | array of strings | Per-buyer signature dates (when multiple buyers on same side) |
| `subject_to_counter` | boolean | Whether acceptance is subject to an attached counter offer (BCO) |
| `subject_to_counter_number` | number | The BCO number attached to buyer's acceptance (shared with SCO) |

Note: If `subject_to_counter` is true, the Seller must NOT sign paragraph 8. Instead, the Seller must respond to the attached BCO. The NOTE on the form explicitly warns: "DO NOT Sign in this box if this Seller Multiple Counter Offer is subject to an attached Counter Offer."

---

## Seller Selection

Section 8A: Seller's final selection of which buyer to proceed with.

| Field | Type | Description |
|-------|------|-------------|
| `smco_selection_type` | enum | 'accepted' (8A), 'backup' (8B) -- how the seller selects |
| `smco_selection_date` | datetime | Date seller signed selection (paragraph 8A or 8B) |
| `smco_selection_dates` | array of strings | Per-seller selection signature dates |

---

## Back-Up Position

Section 8B: Seller accepts this buyer in back-up position instead of as the primary.

| Field | Type | Description |
|-------|------|-------------|
| `smco_backup_position_number` | number | Back-up position number (e.g., 1st backup, 2nd backup) |
| `smco_backup_buo_date` | string | Date of the Back-Up Offer Addendum (BUO) attached |
| `smco_backup_expiration_type` | enum | 'default_3day', 'custom' -- expiration type for back-up acceptance |
| `smco_backup_expiration_datetime` | datetime | Computed or custom back-up expiration timestamp |
| `smco_backup_buyer_acceptance_dates` | array of strings | Per-buyer dates for back-up position acceptance |

**Default rule for back-up expiration:** 5:00 PM on the 3rd Day after the date Seller signs paragraph 8B (or custom date).

Note: When seller selects a buyer as back-up, the buyer must sign AND sign the attached BUO, and both signed copies must be delivered to seller/seller's agent by the back-up expiration deadline.

---

## Late Acceptance

Section 9: Applies when Seller signs paragraph 8 after Section 6 acceptance expiration.

| Field | Type | Description |
|-------|------|-------------|
| `late_acceptance` | boolean | Whether this SMCO was accepted/selected late |
| `late_acceptance_ratified` | boolean | Whether buyer ratified the late acceptance |
| `late_acceptance_date` | datetime | Date buyer ratified the late acceptance |

**Rule:** If Seller signs paragraph 8 after the Section 6 acceptance expiration, the acceptance is only binding if Buyer ratifies by signing and delivering a copy by 5:00 PM on the 3rd Day after Seller's paragraph 8 signature. All time periods in the Agreement begin upon delivery of this Late Acceptance.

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
| **Total SMCO Form Fields** | 45 data fields |
| **Fields in Schema** | 45 (100%) |
| **New SMCO-Specific Fields Added** | 11 |
| **Pre-existing Fields Reused** | 34 (from unified offerDocumentSchema) |
| **Signature Fields (excluded)** | 14 (handled by e-sign integration) |
| **Informational Paragraphs** | 4 (1B, 1C, 1D behavioral rules; Section 4 marketing rights) |
| **Ancillary Forms Referenced** | BUO, SIP, SPRP, TOPA, RLAS, SXA, ADM, BCO |

### Key Differences from BCO/SCO

| Feature | BCO | SCO | SMCO |
|---------|-----|-----|------|
| Who makes the offer | Buyer | Seller | Seller |
| Sent to | One seller | One buyer | Multiple buyers |
| Binding on signature | Yes (+ delivery) | Yes (+ delivery) | No -- requires Selection (para 8) |
| Selection step | No | No | Yes (para 8A/8B) |
| Back-up position | No | No | Yes (para 8B) |
| Number of expirations | 1 | 1 | 2 (para 3 + para 6) |
| Marketing to others | Not mentioned | Not mentioned | Explicitly preserved (para 4) |
