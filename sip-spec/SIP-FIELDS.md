# Complete SIP Field Reference

This document lists all fields in the Seller License to Remain in Possession Addendum (SIP) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts` (`offerDocumentSchema`)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Reference](#agreement-reference)
- [Property & Parties](#property--parties)
- [Term of Possession (Section 1)](#term-of-possession-section-1)
- [Consideration (Section 2A)](#consideration-section-2a)
- [Late Charge and NSF (Section 2B)](#late-charge-and-nsf-section-2b)
- [Seller's Obligations (Section 3)](#sellers-obligations-section-3)
- [Utilities (Section 4)](#utilities-section-4)
- [Entry (Section 5)](#entry-section-5)
- [Keys and Other Items (Section 6)](#keys-and-other-items-section-6)
- [Other Terms (Section 10)](#other-terms-section-10)
- [Signatures (Excluded)](#signatures-excluded)

---

## Agreement Reference

Fields identifying the parent document this addendum is attached to.

| Field | Type | Description |
|-------|------|-------------|
| `agreement_type` | enum | 'purchase_agreement', 'seller_counter_offer', 'buyer_counter_offer', 'other' -- which document this is an addendum to |
| `seller_counter_offer_number` | text | Seller Counter Offer number (when applicable) |
| `buyer_counter_offer_number` | text | Buyer Counter Offer number (when applicable) |
| `other_agreement_description` | text | Description of other agreement (when `agreement_type` = 'other') |
| `agreement_date` | date | Date of the parent Agreement |

---

## Property & Parties

Inherited from the parent offer chain. These fields exist in `offerDocumentSchema`.

| Field | Type | Description |
|-------|------|-------------|
| `property_address` | string | Property street address (full description including city/state) |
| `buyers` | array | Array of buyer objects (name, from parent agreement) |
| `sellers` | array | Array of seller names (from parent agreement) |

---

## Term of Possession (Section 1)

Defines the duration and end conditions of the Seller's license to remain.

| Field | Type | Description |
|-------|------|-------------|
| `term_days` | integer | Number of calendar days Seller may remain after COE (COE = day 0) |
| `end_date` | date | Specific date by which Seller must vacate (alternative to term_days) |
| `vacate_time` | time | Time of day by which Seller must vacate (default: 6:00 PM) |
| `vacate_time_period` | enum | 'AM', 'PM' -- period for vacate time |

**Day counting:** Close of Escrow = day "0". If `term_days` = 5, Seller has through day 5 after COE.

**Legal consequence:** Seller has no right to remain beyond the term and may be responsible for court-awarded damages if Seller does remain.

---

## Consideration (Section 2A)

The financial terms for the license.

| Field | Type | Description |
|-------|------|-------------|
| `license_fee_per_day` | currency | Non-refundable daily fee Seller pays Buyer for possession |
| `license_fee_description` | text | Alternative description of license fee if not a per-day amount |
| `license_fee_payment_method` | enum | 'escrow_deposit', 'withheld_from_proceeds' -- how funds are provided |
| `license_fee_release` | enum | 'released_to_buyer', 'held_in_escrow' -- what happens to funds at COE |

**Non-refundable:** If Seller vacates early, no portion of the license fee is returned unless otherwise agreed in writing.

---

## Late Charge and NSF (Section 2B)

Penalties for late or bounced payments outside of escrow.

| Field | Type | Description |
|-------|------|-------------|
| `late_charge_days` | integer | Days after due date before late charge applies (default: 5) |
| `late_charge_amount` | currency | Dollar amount of late charge |

**NSF charge:** Fixed at $25.00 per the form (not a variable field).

---

## Seller's Obligations (Section 3)

| Field | Type | Description |
|-------|------|-------------|
| `delivery_fee` | currency | Refundable Delivery of Possession fee deposited in escrow or withheld from proceeds |
| `delivery_fee_payment_method` | enum | 'released_to_buyer', 'held_in_escrow' -- what happens to delivery fee at COE |

**Maintenance:** Seller must maintain property (including pool, spa, landscaping, grounds, and personal property included in sale) in substantially the same condition as on date of Acceptance. This is a behavioral obligation, not a data field.

**Return of fee:** Buyer must return the Delivery of Possession fee to Seller within 5 days after delivery of possession if the property is delivered (i) in the agreed condition and (ii) on the agreed date.

---

## Utilities (Section 4)

| Field | Type | Description |
|-------|------|-------------|
| `seller_paid_utilities` | text | Utilities and charges Seller agrees to pay during possession |
| `buyer_paid_utilities` | text | Specific utilities to be paid by Buyer (exceptions to Seller's obligation) |

**Default:** Seller pays for all utilities and related utility services unless specific exceptions are listed.

---

## Entry (Section 5)

| Field | Type | Description |
|-------|------|-------------|
| `entry_notice_hours` | integer | Hours of notice required before Buyer may enter (default: 24) |

**Entry purposes:** Necessary/agreed repairs, services, showing to prospective purchasers/tenants/mortgagees/lenders/appraisers/contractors, and repairs required by Buyer's lender or insurer.

**Emergency:** Buyer may enter at any time without prior notice in an emergency.

**Restriction:** Buyer may not move personal property into Property without Seller's prior written consent.

---

## Keys and Other Items (Section 6)

| Field | Type | Description |
|-------|------|-------------|
| `key_provision_timing` | enum | 'at_coe', 'end_of_term' -- when Seller provides keys and access items |

**Default:** Keys provided at COE unless the "end of term" checkbox is selected.

**Other items:** Items included in the Agreement (beyond keys) are always provided at end of term.

---

## Other Terms (Section 10)

| Field | Type | Description |
|-------|------|-------------|
| `other_terms` | text | Free-form additional terms and conditions/supplements |

**Advisory note:** If Buyer and Seller intend to extend beyond 29 days from COE, they are advised to consult with a qualified local landlord-tenant attorney regarding whether a landlord-tenant relationship may inadvertently be created.

---

## Signatures (Excluded)

Signature fields are handled by the e-sign integration and are not part of the data schema.

| Form Field | Notes |
|------------|-------|
| Buyer 1 signature + date | Handled by e-sign |
| Buyer 2 signature + date | Handled by e-sign |
| Seller 1 signature + date | Handled by e-sign |
| Seller 2 signature + date | Handled by e-sign |

**SIPA advisory signatures (also excluded):**

| Form Field | Notes |
|------------|-------|
| Buyer 1 signature + date (SIPA) | Handled by e-sign |
| Buyer 2 signature + date (SIPA) | Handled by e-sign |
| Seller 1 signature + date (SIPA) | Handled by e-sign |
| Seller 2 signature + date (SIPA) | Handled by e-sign |

---

## Transaction-Level Flag

In addition to the fields above, the SIP relies on a **transaction-level flag** that triggers its generation:

| Field | Type | Description |
|-------|------|-------------|
| `seller_possession_after_coe` | boolean | Set to `true` when Seller will remain in the property after close of escrow |

This flag lives on the transaction/offer record, not on the SIP itself. When `seller_possession_after_coe = true` and the intended term is 29 days or fewer, the system generates the SIP addendum.

---

## Summary

| Metric | Value |
|--------|-------|
| **Total SIP Form Fields** | 20 data fields |
| **Fields in Schema** | 20 (100%) |
| **New Fields Added** | 16 |
| **Pre-existing Fields Reused** | 4 (agreement_type, agreement_date, property_address, buyers/sellers) |
| **Signature Fields (excluded)** | 8 (4 SIP + 4 SIPA, handled by e-sign integration) |
| **Informational Paragraphs** | 6 (maintenance, assignment/subletting, insurance, waiver, SIPA advisory sections) |
| **Ancillary Forms** | 2 (RLAS for 30+ days, SIPA advisory) |
