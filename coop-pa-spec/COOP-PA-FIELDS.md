# Complete COOP-PA Field Reference

This document lists all fields in the Stock Cooperative Purchase Addendum (COOP-PA) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts` (`offerDocumentSchema`)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Document Identification](#document-identification)
- [Agreement Reference](#agreement-reference)
- [Property & Parties](#property--parties)
- [Corporation and Exclusive Use Areas](#corporation-and-exclusive-use-areas)
- [Financing](#financing)
- [Disclosures and Inspections](#disclosures-and-inspections)
- [Board Approval](#board-approval)
- [Transfer Fees](#transfer-fees)
- [Status & Tracking](#status--tracking)
- [Timestamps](#timestamps)

---

## Document Identification

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | Always 'coop_pa' for Stock Cooperative Purchase Addendum |
| `parent_id` | uuid | Links to the parent agreement (RPA or Counter Offer) |
| `session_id` | string | Voice/text session tracking |
| `agent_id` | string | Creating agent |

---

## Agreement Reference

Fields identifying the parent document this COOP-PA amends. The header reads: "This is an addendum to the Purchase Agreement, OR Counter Offer No.___, Other___".

| Field | Type | Description |
|-------|------|-------------|
| `agreement_type` | enum | 'purchase_agreement', 'counter_offer', 'other' -- what type of document this amends |
| `agreement_type_counter_offer_number` | number | Counter Offer No. (when `agreement_type = 'counter_offer'`) |
| `agreement_type_other` | string | Description if "Other" agreement type selected |
| `agreement_date` | date | Date of the parent agreement |

---

## Property & Parties

Inherited from the parent agreement. These fields exist in `offerDocumentSchema`.

| Field | Type | Description |
|-------|------|-------------|
| `property_address` | string | Property description ("on property known as ___") |
| `buyers` | array | Array of buyer objects (name, email, phone) -- "between ___ ('Buyer')" |
| `sellers` | array | Array of seller objects (name, email, phone) -- "and ___ ('Seller')" |

---

## Corporation and Exclusive Use Areas

The core cooperative-specific fields. Section 1 defines the stock and cooperative agreement being purchased, plus optional exclusive use areas.

| Field | Type | Description |
|-------|------|-------------|
| `coop_corporation_name` | string | Name of the California Corporation whose stock is being purchased |
| `coop_exclusive_use_parking` | boolean | Section 1A: Parking space(s) checkbox |
| `coop_parking_identifier` | string | Section 1A: Parking space(s) identifier (e.g., "Space #42") |
| `coop_exclusive_use_storage` | boolean | Section 1B: Storage space(s) checkbox |
| `coop_storage_identifier` | string | Section 1B: Storage space(s) identifier (e.g., "Unit B-7") |
| `coop_exclusive_use_other` | boolean | Section 1C: Other exclusive use common area(s) checkbox |
| `coop_other_identifier` | string | Section 1C: Other exclusive use common area(s) identifier |

**Note on Purchase Price:** The form states "The Purchase Price shall be reduced by the unpaid portion allocable to this Property secured by the Corporation to the Property, if any." This is a behavioral rule applied during price calculation, not a data-entry field.

**Note on Financing Security:** "The security for any financing obtained by Buyer shall be a pledge of the Stock and/or assignment of the CO-OP Agreement, as required by Buyer's lender." This is informational text, not a data-entry field.

---

## Financing

| Field | Type | Description |
|-------|------|-------------|
| `coop_assumption_financing` | boolean | Section 2: Whether part of the purchase price is financed by Buyer's assumption of Seller's obligation to pay a portion of the Corporation's loan |

**Context:** The Corporation may have obtained a loan secured by the development. If checked, the Buyer assumes a portion of that loan as part of the purchase price.

---

## Disclosures and Inspections

| Field | Type | Description |
|-------|------|-------------|
| `coop_disclosure_days` | integer | Section 3: Days after Acceptance for Seller to deliver CO-OP Documents (default 5) |
| `coop_review_days` | integer | Section 3: Days after Delivery for Buyer to approve CO-OP Documents (default 5) |

**CO-OP Documents defined as:** Copy of the CO-OP Agreement and Seller's Stock Certificate.

**Cancellation rule:** If Buyer does not approve the CO-OP Documents, Seller (after giving Buyer a Notice to Buyer to Perform) may cancel the Agreement.

**Lost certificate advisory:** If the Stock Certificate has been lost, the Parties are advised to seek a qualified Real Estate attorney.

**Inspection advisory:** Inspections of common areas may be subject to and limited in scope by the Board. Buyer is advised to consult with qualified professionals on all financial or tax questions relative to ownership, financing, management, sale, or other disposition of the ownership interest.

---

## Board Approval

| Field | Type | Description |
|-------|------|-------------|
| `coop_buyer_info_days` | integer | Section 4: Days after Acceptance for Buyer to provide financial and personal reference information to the Board (default 10) |
| `coop_board_approval_days` | integer | Section 4: Days after Acceptance for Board to provide unconditional approval (default 45) |

**Approval requirement:** Seller must obtain unconditional approval of the sale from the Corporation's Board of Directors ("Board").

**Cancellation rule:** If Board approval has not been obtained within the specified timeframe (and Buyer and Seller have not agreed on an extension of time), either Buyer or Seller may cancel the Agreement.

---

## Transfer Fees

| Field | Type | Description |
|-------|------|-------------|
| `coop_transfer_fees_paid_by` | enum | Section 6: 'buyer' or 'seller' -- who pays document drafting charges and transfer fees for transfer of Stock and assumption of the CO-OP Agreement |

---

## Status & Tracking

Inherited from the unified offer document schema.

| Field | Type | Description |
|-------|------|-------------|
| `status` | enum | 'draft', 'pending', 'signed', 'cancelled' |
| `approved_by_agent` | boolean | Agent approval flag |
| `created_by` | enum | 'buyer', 'agent', 'seller' |

---

## Timestamps

| Field | Type | Description |
|-------|------|-------------|
| `created_at` | datetime | Record creation time |
| `updated_at` | datetime | Last modification time |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total COOP-PA Data Fields** | 17 |
| **Fields in Schema (pre-existing)** | 6 (agreement reference + property/parties) |
| **New Fields Needed** | 11 (cooperative-specific) |
| **Signature Fields (excluded)** | 4 (handled by e-sign integration) |
| **Informational Sections** | 3 (Sections 5, 7, 8 -- advisory/disclosure text) |

### New Fields Required (11 cooperative-specific schema fields)

| Field | Type | Section |
|-------|------|---------|
| `coop_corporation_name` | string | 1 |
| `coop_exclusive_use_parking` | boolean | 1A |
| `coop_parking_identifier` | string | 1A |
| `coop_exclusive_use_storage` | boolean | 1B |
| `coop_storage_identifier` | string | 1B |
| `coop_exclusive_use_other` | boolean | 1C |
| `coop_other_identifier` | string | 1C |
| `coop_assumption_financing` | boolean | 2 |
| `coop_disclosure_days` | integer | 3 |
| `coop_review_days` | integer | 3 |
| `coop_buyer_info_days` | integer | 4 |
| `coop_board_approval_days` | integer | 4 |
| `coop_transfer_fees_paid_by` | enum | 6 |

### CSV Field ID Cross-Reference (VoicePilot)

| CSV Field ID | Schema Field | Notes |
|--------------|-------------|-------|
| `coop-pa.1.agreementType` | `agreement_type` | enum: purchase_agreement, counter_offer, other |
| `coop-pa.1.agreementDate` | `agreement_date` | date |
| `coop-pa.1.propertyDescription` | `property_address` | text |
| `coop-pa.1.buyerName` | `buyers[0].name` | entityType |
| `coop-pa.1.sellerName` | `sellers[0].name` | entityType |
| `coop-pa.1.corporation` | `coop_corporation_name` | text |
| `coop-pa.1.exclusiveUseCheckbox` | `coop_exclusive_use_parking`, `coop_exclusive_use_storage`, `coop_exclusive_use_other` | enum_multi mapped to individual booleans |
| `coop-pa.1.parkingSpace` | `coop_parking_identifier` | text (depends on parking checkbox) |
| `coop-pa.1.storageSpace` | `coop_storage_identifier` | text (depends on storage checkbox) |
| `coop-pa.1.otherCommonArea` | `coop_other_identifier` | text (depends on other checkbox) |
| `coop-pa.2.assumptionCheckbox` | `coop_assumption_financing` | yes_no |
| `coop-pa.3.disclosuresDays` | `coop_disclosure_days` | integer_days (default 5) |
| `coop-pa.3.reviewDays` | `coop_review_days` | integer_days (default 5) |
| `coop-pa.4.provideInformationDays` | `coop_buyer_info_days` | integer_days (default 10) |
| `coop-pa.4.approvalDays` | `coop_board_approval_days` | integer_days (default 45) |
| `coop-pa.6.feesPaidBy` | `coop_transfer_fees_paid_by` | enum: buyer, seller |
