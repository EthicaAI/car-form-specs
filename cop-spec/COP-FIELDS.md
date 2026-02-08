# Complete COP Field Reference

This document lists all fields in the Contingency for Sale of Buyer's Property (COP) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts` (`offerDocumentSchema`)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Document Identification](#document-identification)
- [Agreement Reference](#agreement-reference)
- [Property & Parties](#property--parties)
- [Contingency Type](#contingency-type)
- [Existing Escrow Details (Close Only)](#existing-escrow-details-close-only)
- [Contract for Buyer's Property](#contract-for-buyers-property)
- [Listing and MLS Status](#listing-and-mls-status)
- [Close of Escrow](#close-of-escrow)
- [Status of Sale](#status-of-sale)
- [Cancellation Notice](#cancellation-notice)
- [Back-Up Offers and Seller Notice Rights](#back-up-offers-and-seller-notice-rights)
- [Status & Tracking](#status--tracking)
- [Timestamps](#timestamps)

---

## Document Identification

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | Always 'cop' for Contingency for Sale of Buyer's Property |
| `parent_id` | uuid | Links to the parent agreement (RPA or other) |
| `session_id` | string | Voice/text session tracking |
| `agent_id` | string | Creating agent |

---

## Agreement Reference

Fields identifying the parent document this COP amends. The header reads: "This is an addendum to the Purchase Agreement, OR Other___".

| Field | Type | Description |
|-------|------|-------------|
| `agreement_type` | enum | 'purchase_agreement', 'other' -- what type of document this amends |
| `agreement_type_other` | string | Description if "Other" agreement type selected |
| `agreement_date` | date | Date of the parent agreement |

---

## Property & Parties

Inherited from the parent agreement. These fields exist in `offerDocumentSchema`.

| Field | Type | Description |
|-------|------|-------------|
| `property_address` | string | Seller's Property address ("property known as ___") |
| `buyers` | array | Array of buyer objects (name, email, phone) -- "between ___ ('Buyer')" |
| `sellers` | array | Array of seller objects (name, email, phone) -- "and ___ ('Seller')" |
| `cop_buyers_property` | string | Buyer's Property address -- the property that must be sold |

**Note:** The COP uniquely references two properties: the Seller's Property (being purchased) and the Buyer's Property (being sold). The `property_address` field holds the Seller's Property. The Buyer's Property address is a new field.

---

## Contingency Type

Section 1 defines three mutually exclusive contingency modes.

| Field | Type | Description |
|-------|------|-------------|
| `cop_contingency_type` | enum | 'contract_and_close' (1A), 'contract_only' (1B), 'close_only' (1C) -- scope of contingency |

**1A -- Contract and Close:** Buyer must enter into a contract for the sale of, and close escrow on, Buyer's Property. Both Sections 2 and 4 apply.

**1B -- Contract Only:** Buyer must only enter into a contract for sale of Buyer's Property. Section 2 applies but Section 4 does not.

**1C -- Close Only:** Buyer's Property is already in escrow. Buyer must only close escrow. Section 4 applies but Section 2 does not.

---

## Existing Escrow Details (Close Only)

These fields apply only when `cop_contingency_type = 'close_only'` (Section 1C).

| Field | Type | Description |
|-------|------|-------------|
| `cop_escrow_company` | string | Section 1C: Name of the escrow company handling Buyer's Property sale |
| `cop_escrow_number` | string | Section 1C: Escrow number for Buyer's Property sale |
| `cop_escrow_close_date` | date | Section 1C: Contractual close of escrow date for Buyer's Property |
| `cop_escrow_evidence_days` | integer | Section 1C: Days after Acceptance to deliver Escrow Evidence to Seller (default 2) |

**Escrow Evidence defined as:** A copy of the contract for sale of Buyer's Property and the contact information and escrow number for that sale.

---

## Contract for Buyer's Property

These fields apply when `cop_contingency_type` is 'contract_and_close' (1A) or 'contract_only' (1B).

| Field | Type | Description |
|-------|------|-------------|
| `cop_enter_contract_days` | integer | Section 2A: Days after Acceptance for Buyer to enter into a contract for sale of Buyer's Property (default 17) |
| `cop_deliver_evidence_days` | integer | Section 2B: Days after entering contract to deliver Escrow Evidence to Seller and Escrow Holder (default 2) |

**Delivery timing rule (2B):** Escrow Evidence must be delivered by the earlier of: (i) the time specified in 2A, or (ii) the specified days after Buyer enters into the contract.

---

## Listing and MLS Status

These fields apply when `cop_contingency_type` is 'contract_and_close' (1A) or 'contract_only' (1B).

| Field | Type | Description |
|-------|------|-------------|
| `cop_listing_brokerage_days` | integer | Section 3A: Days after Acceptance to sign a listing agreement (default 3) |
| `cop_listing_brokerage` | string | Section 3A: Name of the real estate brokerage for Buyer's Property listing |
| `cop_mls_submission` | enum | Section 3B: 'yes', 'no' -- whether Buyer's Property will be submitted to MLS |

**Listing evidence delivery (3C):** Buyer must deliver evidence of listing agreement and MLS listing (if applicable) within 1 Day after Acceptance if already listed, or within 1 Day after listing with a brokerage. This is a fixed 1-day rule with no fillable field.

---

## Close of Escrow

These fields apply when `cop_contingency_type` is 'contract_and_close' (1A) or 'close_only' (1C).

| Field | Type | Description |
|-------|------|-------------|
| `cop_close_escrow_days` | integer | Section 4: Days prior to Seller's Property scheduled close for Buyer's Property escrow to close (default 5) |

**Default rule:** Buyer has until the scheduled close of escrow of Seller's Property to close Buyer's Property.

**Optional override:** If checked, no later than the specified days prior to Seller's Property close.

**Post-close effect:** Once Buyer's Property closes, Buyer can no longer use this contingency to cancel the Agreement.

---

## Status of Sale

These fields apply when `cop_contingency_type` is 'contract_and_close' (1A) or 'close_only' (1C).

| Field | Type | Description |
|-------|------|-------------|
| `cop_status_update_days` | integer | Section 5B: Days after Seller's written request to deliver evidence of contingency removals (default 2) |

**5A (informational):** Buyer agrees to keep Seller informed about status of Buyer's Property transaction including changes, modifications, addenda, amendments, delays, and contingency removals.

---

## Cancellation Notice

| Field | Type | Description |
|-------|------|-------------|
| `cop_cancellation_notice_days` | integer | Section 6: Days after either party to Buyer's Property escrow gives cancellation notice for Buyer to notify Seller (default 2) |

---

## Back-Up Offers and Seller Notice Rights

Section 7 controls Seller's ability to force Buyer to remove contingencies or cancel.

| Field | Type | Description |
|-------|------|-------------|
| `cop_notice_removal_days` | integer | Section 7B: Days after Seller's notice for Buyer to complete removal actions (default 2) |
| `cop_notice_option` | enum | Section 7C: 'immediate' (7C1), 'delayed' (7C2), 'none' (7C3) -- when Seller can invoke 7B |
| `cop_notice_delay_days` | integer | Section 7C(2): Days after Acceptance for delayed right to notify (default 17). Only applies when `cop_notice_option = 'delayed'` |

**7A (informational):** Seller retains the right to continue offering the property for sale and accept back-up offers. Brokers shall not violate MLS rules.

**7B -- Removal Requirements:** If Seller accepts a back-up offer and delivers a copy, Seller can require Buyer to: (i) remove this contingency, (ii) remove the loan contingency, and (iii) provide verification of sufficient funds to close without selling Buyer's Property. Failure to act within the notice period allows Seller to cancel immediately.

**7C(3) exemption:** If "No Right to Notify Buyer" is selected, Seller cannot invoke 7B at all during the Agreement term.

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
| **Total COP Data Fields** | 17 |
| **Fields in Schema (pre-existing)** | 6 (agreement reference + property/parties) |
| **New Fields Needed** | 11 (contingency-specific) |
| **Signature Fields (excluded)** | 8 (buyer x2, seller x2, notice seller x2 -- handled by e-sign) |
| **Informational Sections** | 4 (Sections 8, 9, 10, 11 -- behavioral rules) |

### New Fields Required (11 contingency-specific schema fields)

| Field | Type | Section |
|-------|------|---------|
| `cop_contingency_type` | enum | 1 |
| `cop_escrow_company` | string | 1C |
| `cop_escrow_number` | string | 1C |
| `cop_escrow_close_date` | date | 1C |
| `cop_escrow_evidence_days` | integer | 1C |
| `cop_enter_contract_days` | integer | 2A |
| `cop_deliver_evidence_days` | integer | 2B |
| `cop_listing_brokerage_days` | integer | 3A |
| `cop_listing_brokerage` | string | 3A |
| `cop_mls_submission` | enum | 3B |
| `cop_close_escrow_days` | integer | 4 |
| `cop_status_update_days` | integer | 5B |
| `cop_cancellation_notice_days` | integer | 6 |
| `cop_notice_removal_days` | integer | 7B |
| `cop_notice_option` | enum | 7C |
| `cop_notice_delay_days` | integer | 7C(2) |

### CSV Field ID Cross-Reference (VoicePilot)

| CSV Field ID | Schema Field | Notes |
|--------------|-------------|-------|
| `cop.p1.selectionType` | `cop_contingency_type` | enum: contract_and_close, contract_only, close_only |
| `cop.p1.otherAgreement` | `agreement_type_other` | text (if Other selected) |
| `cop.p1.date` | `agreement_date` | date |
| `cop.p1.deliveryDays` | `cop_escrow_evidence_days` | integer_days (default 2, Section 1C) |
| `cop.p2.enterContractDays` | `cop_enter_contract_days` | integer_days (default 17) |
| `cop.p2.deliverEscrowEvidenceDays` | `cop_deliver_evidence_days` | integer_days (default 2) |
| `cop.p3.listingBrokerageDays` | `cop_listing_brokerage_days` | integer_days (default 3) |
| `cop.p3.realEstateBrokerage` | `cop_listing_brokerage` | text |
| `cop.p3.mlsSubmission` | `cop_mls_submission` | enum: yes, no |
| `cop.p3.listingEvidenceDays` | (fixed at 1 Day -- not a fillable field) | Per Section 3C rule |
| `cop.p4.closeEscrowDays` | `cop_close_escrow_days` | integer_days (default 5) |
| `cop.p5.updateDays` | `cop_status_update_days` | integer_days (default 2) |
| `cop.p6.cancellationNoticeDays` | `cop_cancellation_notice_days` | integer_days (default 2) |
| `cop.p7.noticeRemovalDays` | `cop_notice_removal_days` | integer_days (default 2) |
| `cop.p7.noticeOption` | `cop_notice_option` | enum: immediate, delayed, none |
| `cop.p7.noticeDelayDays` | `cop_notice_delay_days` | integer_days (default 17, depends on delayed option) |
