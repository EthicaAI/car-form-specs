# Complete BUO Field Reference

This document lists all fields in the Back-Up Offer Addendum (BUO) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts` (`offerDocumentSchema`)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Reference](#agreement-reference)
- [Property and Parties](#property-and-parties)
- [Back-Up Position](#back-up-position)
- [Cancellation Rights](#cancellation-rights)
- [Deposit Handling](#deposit-handling)
- [Time Periods](#time-periods)
- [Notice of Cancellation and Release](#notice-of-cancellation-and-release)

---

## Agreement Reference

Fields identifying the parent document this BUO amends.

| Field | Type | Description | CSV Field ID |
|-------|------|-------------|--------------|
| `amendment_type` | enum | 'purchase_agreement', 'counter_offer', 'other' -- which document is being amended | `buo.p0.amendmentType` |
| `counter_offer_number` | text | Counter Offer number (if amendment_type is counter_offer) | `buo.p0.counterOfferNumber` |
| `other_agreement_type` | text | Description of other agreement type (if amendment_type is other) | `buo.p0.otherAgreementType` |
| `agreement_date` | date | Date of the parent Agreement | `buo.p0.agreementDate` |

---

## Property and Parties

Inherited from the parent offer chain. These fields exist in `offerDocumentSchema`.

| Field | Type | Description | CSV Field ID |
|-------|------|-------------|--------------|
| `property_address` | text | Property known as (street address) | `buo.p0.propertyName` |
| `buyers` | array | Array of buyer objects (name, email, phone) | (from parent agreement) |
| `sellers` | array | Array of seller names | (from parent agreement) |

---

## Back-Up Position

| Field | Type | Description | CSV Field ID |
|-------|------|-------------|--------------|
| `backup_position_number` | text | The numbered back-up position (e.g., "1", "2") | `buo.p1.backupPositionNumber` |

---

## Cancellation Rights

| Field | Type | Description | CSV Field ID |
|-------|------|-------------|--------------|
| `buyer_cancellation_right` | yes_no | Whether buyer can cancel before seller provides signed cancellations/releases | `buo.p2a.buyerCancellation` |
| `cancellation_deadline` | date | Date by which seller must provide signed cancellations/releases, or either party may cancel | `buo.p2b.cancellationDate` |

---

## Deposit Handling

| Field | Type | Description | CSV Field ID |
|-------|------|-------------|--------------|
| `deposit_days` | integer | Business days after receiving signed cancellations/releases to deliver deposit (default: 3) | `buo.p3.depositDays` |
| `deposit_immediate` | yes_no | If checked, deposit handled immediately per the original Agreement | `buo.p3.handleDeposit` |

---

## Time Periods

| Field | Type | Description | CSV Field ID |
|-------|------|-------------|--------------|
| `time_periods_begin` | enum | 'after_cancellation_release' (default), 'per_agreement' -- when investigation/contingency periods start | `buo.p4.timePeriods` |

**Note:** Regardless of this setting, a specific calendar Close of Escrow date is NOT extended unless buyer and seller agree in writing.

---

## Notice of Cancellation and Release

The bottom section of the form is a separate notice workflow. It does not introduce new data fields -- it is triggered when the seller confirms that all prior transactions have been cancelled. The notice contains:

1. Seller's acknowledgment of advice to consult a California real estate attorney
2. Seller's delivery of notice that all prior transactions are cancelled and released
3. Confirmation that the Agreement is now in full force and effect
4. Buyer acknowledgment of receipt (initials, not signature)

This section is tracked as a **status transition** rather than discrete data fields:
- When the seller delivers this notice, the back-up offer status changes from `'backup_pending'` to `'active'`
- Deposit and time period clocks begin per the rules in Paragraphs 3 and 4

---

## Summary

| Metric | Value |
|--------|-------|
| **Total BUO Data Fields** | 13 |
| **Fields in Schema** | 13 (100%) |
| **Signature Fields (excluded)** | 8 (4 on addendum + 2 on notice + 2 buyer initials) |
| **Informational Paragraphs** | 2 (Scope of Broker Duty, Expiration -- no data entry) |
| **Status-Tracked Sections** | 1 (Notice of Cancellation and Release) |
