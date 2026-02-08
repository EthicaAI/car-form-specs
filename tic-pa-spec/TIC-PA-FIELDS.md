# Complete TIC-PA Field Reference

This document lists all fields in the Tenancy In Common Purchase Addendum (TIC-PA) as defined in the FreeTC schema, organized from the CSV field inventory.

**Source:** `docs/form-specs/_queue/voicepilot-fields/TIC-PA.csv` (30 fields)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Reference](#agreement-reference)
- [Property and Parties](#property-and-parties)
- [Buyer's Occupancy Rights](#buyers-occupancy-rights)
- [Tenancy-In-Common Agreement](#tenancy-in-common-agreement)
- [Financing](#financing)
- [Condominium Conversion](#condominium-conversion)
- [Financial and Operational Disclosures](#financial-and-operational-disclosures)
- [Simultaneous Sale of Other TIC Interests](#simultaneous-sale-of-other-tic-interests)
- [Closing Requirements](#closing-requirements)
- [Status and Tracking](#status-and-tracking)

---

## Agreement Reference

Fields linking the TIC-PA to its parent purchase agreement.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| `id` | -- | uuid | Primary key |
| `document_type` | -- | enum | Always 'tic-pa' for Tenancy In Common Purchase Addendum |
| `parent_id` | -- | uuid | Links to the parent RPA or counter offer |
| `session_id` | -- | string | Voice/text session tracking |
| `agreement_type` | `tic-pa.1.purchaseAgreementType` | enum_single | Parent document type: 'Purchase Agreement', 'Counter Offer No.', or 'Other' |
| `counter_offer_number` | `tic-pa.1.counterOfferNumber` | text | Counter Offer number (only when agreement_type = 'Counter Offer No.') |
| `other_agreement` | `tic-pa.1.otherAgreement` | text | Description of other agreement type (only when agreement_type = 'Other') |
| `agreement_date` | `tic-pa.1.agreementDate` | date | Date of the parent Agreement |

---

## Property and Parties

Inherited from the parent purchase agreement.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| `property_address` | `tic-pa.1.propertyDescription` | text | Property street address / description |
| `buyers` | `tic-pa.1.buyerName` | text | Buyer name(s) |
| `sellers` | `tic-pa.1.sellerName` | text | Seller name(s) |

---

## Buyer's Occupancy Rights

Section 1: Defines the buyer's undivided interest percentage and exclusive occupancy/use rights.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| `tic_newly_created` | `tic-pa.1.newlyCreatedTIC` | yes_no | Whether this is a newly created TIC (checkbox). Default: existing TIC |
| `tic_undivided_interest_percent` | `tic-pa.1.undividedInterestPercent` | percent | Percentage of undivided interest Buyer is purchasing |
| `tic_exclusive_occupancy_unit` | `tic-pa.1.exclusiveOccupancyUnit` | text | Unit number or description Buyer has exclusive right to occupy |
| `tic_exclusive_use_areas` | `tic-pa.1.exclusiveUseAreas` | enum_multi | Areas Buyer has exclusive rights to use: Parking space(s), Storage space(s), Deck(s), Yard and/or patio, Other exclusive use common area(s) -- each with identifiers |

**Notes:**
- `tic_exclusive_use_areas` is a multi-select with each option carrying an associated text identifier (e.g., "Parking space(s) identified as ___")
- These fields define the buyer's rights within the TIC structure and are critical for the TIC Agreement

---

## Tenancy-In-Common Agreement

Section 2: TIC Agreement contingency -- delivery, approval, and co-owner consent deadlines.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| `tic_delivery_days` | `tic-pa.2.deliveryTICAgreementDays` | integer_days | Days after Acceptance for Seller to deliver TIC Agreement (default: 7) |
| `tic_buyer_received` | `tic-pa.2.buyerReceivedTICAgreement` | yes_no | Whether Buyer has already received the TIC Agreement (checkbox) |
| `tic_buyer_creating` | `tic-pa.2.buyerCreatingTICAgreement` | yes_no | Whether Buyer is retaining a qualified California real estate attorney to create the TIC Agreement (checkbox) |
| `tic_remove_contingency_days` | `tic-pa.2.removeTICContingencyDays` | integer_days | Days after Acceptance for Buyer to remove TIC Agreement contingency (default: 17) |
| `tic_co_owner_consent_days` | `tic-pa.2.coOwnerConsentDays` | integer_days | Days after Acceptance for Seller to deliver co-owners' written consent (default: 17) |

**Notes:**
- `tic_buyer_received` and `tic_buyer_creating` are mutually exclusive alternatives to the standard delivery flow
- If co-owner consent cannot be obtained within the deadline, either party may cancel

---

## Financing

Section 3: Six financing options (check all that apply). Several options have conditional sub-fields.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| `tic_financing_options` | `tic-pa.3.financingOptions` | enum_multi | Selected financing methods: 'Fractional TIC Loan', 'Assumption of a Group Loan', 'Participation in a New Group Loan', 'Seller Release', 'Seller Financing', 'Cash' |
| `tic_assumption_loan_amount` | `tic-pa.3.assumptionOfLoanAmount` | currency | Dollar amount of group loan Buyer will assume (only when 'Assumption of a Group Loan' selected) |
| `tic_loan_balance_percent` | `tic-pa.3.loanBalancePercent` | percent | Percentage of outstanding loan balance Buyer will assume (only when 'Assumption of a Group Loan' selected) |
| `tic_lender_approval_contingency` | `tic-pa.3.lenderApprovalContingency` | yes_no | Whether obtaining lender approval is a contingency (only when 'Assumption of a Group Loan' selected) |
| `tic_lender_approval_days` | `tic-pa.3.lenderApprovalDays` | integer_days | Days after Acceptance for lender approval (default: 17) |
| `tic_new_group_loan_terms_days` | `tic-pa.3.newGroupLoanTermsDays` | integer_days | Days after receipt of new group loan terms for Buyer to remove contingency (default: 5; delivery default: 3) |
| `tic_seller_release_days` | `tic-pa.3.sellerReleaseDays` | integer_days | Days before closing for Seller to be released from existing loans (default: 7) |

**Notes:**
- Multiple financing options can be selected simultaneously
- `tic_assumption_loan_amount` and `tic_loan_balance_percent` are alternatives within the Group Loan Assumption option
- 'Seller Financing' triggers attachment of the SFA (Seller Financing Addendum) form
- 'Cash' has advisory language about group loan impact on Buyer's interest

---

## Condominium Conversion

Section 4: Intent to convert TIC interests into condominiums.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| `tic_condo_conversion_intent` | `tic-pa.4.condoConversionIntent` | yes_no | Whether the Property is being purchased with intent to convert TIC interests into condominiums |

**Notes:**
- When checked, Buyer is advised to review TIC-OA and consult a qualified California real estate attorney familiar with condominium conversion law

---

## Financial and Operational Disclosures

Section 5: Seller's disclosure delivery deadline.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| `tic_disclosure_delivery_days` | `tic-pa.5.disclosureDeliveryDays` | integer_days | Days after Acceptance for Seller to deliver TIC Financial Disclosure Statement (TIC-FD), meeting minutes, and management documents (default: 7) |

---

## Simultaneous Sale of Other TIC Interests

Section 6: Optional section -- gated by a checkbox. When active, adds contingencies for the simultaneous sale of other TIC interests.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| `tic_simultaneous_sale_contingency` | `tic-pa.6.simultaneousSaleContingency` | yes_no | Whether this Agreement is contingent upon simultaneous sale of other TIC interests |
| `tic_contracts_to_sell_days` | `tic-pa.6.contractsToSellDays` | integer_days | Days after Acceptance to remove contingency or enter contracts to sell other TIC interests (default: 30 for removal, 90 for contracts) |

**Notes:**
- The CSV field `contractsToSellDays` covers the two deadlines in Section 6B: (i) 30-day contingency removal and (ii) 90-day contract deadline
- Section 6C (buyer cancellation if other buyers cancel) is a standing right, not a fillable field

---

## Closing Requirements

Section 7: Reimbursement amounts and escrow timing.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| `tic_existing_reimbursement` | `tic-pa.7.existingTICReimbursement` | currency | Amount Buyer reimburses Seller for remaining funds in reserve/operating account at Close of Escrow |
| `tic_close_of_escrow_days` | `tic-pa.7.closeOfEscrowDays` | integer_days | Days for Close of Escrow after Seller removes simultaneous sale contingency or enters contracts (default: 45) |

**Notes:**
- Section 7A(1) also includes checkboxes for reimbursement categories (repairs/maintenance, taxes, mortgage payments, insurance, other) which are captured within the reimbursement context
- Section 7B has a mutually exclusive option: simultaneous close (7B1) vs. independent close per Agreement (7B2)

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
| **Total CSV Fields** | 30 |
| **Fields in Schema** | 30 (100%) |
| **New Fields Added** | 22 (TIC-PA-specific) |
| **Pre-existing Fields Reused** | 8 (from header / offerDocumentSchema) |
| **Signature Fields (excluded)** | 4 (Buyer x2, Seller x2 -- handled by e-sign) |
| **Informational Sections** | 4 (Sections 8, 9, 10, 11) |

### Fields Added in This Spec (22 new schema fields)

| Field | Type | Section |
|-------|------|---------|
| `agreement_type` | enum_single | Header |
| `counter_offer_number` | text | Header |
| `other_agreement` | text | Header |
| `tic_newly_created` | yes_no | 1 |
| `tic_undivided_interest_percent` | percent | 1A |
| `tic_exclusive_occupancy_unit` | text | 1B |
| `tic_exclusive_use_areas` | enum_multi | 1C |
| `tic_delivery_days` | integer_days | 2A |
| `tic_buyer_received` | yes_no | 2A |
| `tic_buyer_creating` | yes_no | 2A |
| `tic_remove_contingency_days` | integer_days | 2B |
| `tic_co_owner_consent_days` | integer_days | 2C |
| `tic_financing_options` | enum_multi | 3 |
| `tic_assumption_loan_amount` | currency | 3B |
| `tic_loan_balance_percent` | percent | 3B |
| `tic_lender_approval_contingency` | yes_no | 3B |
| `tic_lender_approval_days` | integer_days | 3B |
| `tic_new_group_loan_terms_days` | integer_days | 3C |
| `tic_seller_release_days` | integer_days | 3D |
| `tic_condo_conversion_intent` | yes_no | 4 |
| `tic_disclosure_delivery_days` | integer_days | 5 |
| `tic_simultaneous_sale_contingency` | yes_no | 6 |
| `tic_contracts_to_sell_days` | integer_days | 6B |
| `tic_existing_reimbursement` | currency | 7A |
| `tic_close_of_escrow_days` | integer_days | 7B |

**Note:** The `agreement_type`, `counter_offer_number`, and `other_agreement` fields in the header may be shared across other addendums that use the same "Purchase Agreement OR Counter Offer No. ___ OR Other ___" header pattern.
