# Complete SSA Field Reference

This document lists all fields in the Short Sale Addendum (SSA) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts` (`offerDocumentSchema`)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Reference](#agreement-reference)
- [Property & Parties](#property--parties)
- [Short Sale Approval Contingency](#short-sale-approval-contingency)
- [Time Periods](#time-periods)
- [Buyer's Deposit Check](#buyers-deposit-check)
- [Signatures (excluded)](#signatures-excluded)
- [Status & Tracking](#status--tracking)

---

## Agreement Reference

Fields identifying the parent document this SSA attaches to. The header supports "Purchase Agreement", "Counter Offer", or "Other".

| Field | Type | Description |
|-------|------|-------------|
| `ssa_parent_type` | enum | 'purchase_agreement', 'counter_offer', 'other' -- what document type this addendum attaches to |
| `ssa_parent_other_description` | string | Free text description if parent type is "Other" |
| `ssa_agreement_date` | date | Date of the parent agreement |
| `property_address` | string | Property street address (reused from RPA) |
| `buyers` | array | Array of buyer objects -- name (reused from RPA) |
| `sellers` | array | Array of seller names (reused from RPA) |

**Note:** `property_address`, `buyers`, and `sellers` are inherited from the parent offer chain. They appear on the SSA header but are not new fields.

---

## Property & Parties

Inherited from the parent offer chain. These fields exist in `offerDocumentSchema`.

| Field | Type | Description |
|-------|------|-------------|
| `property_address` | string | Property street address |
| `buyers` | array | Array of buyer objects (name, email, phone) |
| `sellers` | array | Array of seller names |

---

## Short Sale Approval Contingency

Section 2 fields. This is the core of the SSA -- the contingency that gates on lender consent.

| Field | Type | Description |
|-------|------|-------------|
| `ssa_approval_days` | integer | Number of days after Acceptance for Short Sale Contingency Date (default: 45) |
| `ssa_approval_date` | date | Specific Short Sale Contingency Date, if a fixed date is used instead of days |
| `ssa_consent_delivery_days` | integer | Days seller has to deliver consent to buyer after receipt (default: 3) |

**Behavioral Rules (not data fields):**
- **2B:** Defines "Short Sale Lenders' Consent" -- all lenders collectively reduce balances enough to permit sale proceeds to cover all costs without seller placing funds into escrow.
- **2D:** If consent not received by contingency date, either party may cancel in writing; buyer gets deposit returned.
- **2E:** Neither party is obligated to change Agreement terms to satisfy lenders.
- **2F:** If lender terms require Agreement changes, both parties must agree in writing before continuing. If cancelled under this paragraph, buyer gets deposit returned.

---

## Time Periods

Section 3 -- binary choice for when inspection/contingency time periods begin.

| Field | Type | Description |
|-------|------|-------------|
| `ssa_time_periods_start` | enum | 'after_consent', 'per_agreement' -- when time periods for inspections and contingencies begin |

**Options:**
- `after_consent` (default, Section 3(i)): Time periods begin the day after seller delivers Short Sale Lenders' Consent satisfying paragraphs 2B and 2F.
- `per_agreement` (Section 3(ii), checkbox): Time periods begin as specified in the original Agreement.

**Exception:** Time periods for pre-approval/pre-qualification letters and verification of down payment/closing costs always begin as specified in the Agreement, regardless of this selection.

---

## Buyer's Deposit Check

Section 4 -- binary choice for when buyer's deposit must be delivered to escrow.

| Field | Type | Description |
|-------|------|-------------|
| `ssa_deposit_delivery` | enum | 'after_consent', 'per_agreement' -- when buyer's deposit check is delivered to escrow |

**Options:**
- `after_consent` (default, Section 4(i)): 3 business days after seller delivers Short Sale Lenders' Consent satisfying paragraphs 2B and 2F.
- `per_agreement` (Section 4(ii), checkbox): As specified in the Agreement.

---

## Signatures (excluded)

Handled by e-sign integration. Not tracked as data fields.

| Form Element | Notes |
|-------------|-------|
| Buyer 1 signature + date | 🔒 e-sign |
| Buyer 2 signature + date | 🔒 e-sign |
| Seller 1 signature + date | 🔒 e-sign |
| Seller 2 signature + date | 🔒 e-sign |

---

## Status & Tracking

Inherited from the unified offer document schema.

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | 'ssa' for Short Sale Addendum |
| `parent_id` | uuid | Links to the parent agreement (RPA or Counter Offer) |
| `session_id` | string | Voice/text session tracking |
| `status` | enum | 'draft', 'pending', 'active', 'cancelled' |
| `created_at` | datetime | Record creation time |
| `updated_at` | datetime | Last modification time |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total SSA Form Fields** | 11 data fields |
| **Fields in Schema** | 11 (100%) |
| **New Fields Added (SSA-specific)** | 5 |
| **Pre-existing Fields Reused** | 6 (from unified offerDocumentSchema) |
| **Signature Fields (excluded)** | 4 (handled by e-sign integration) |
| **Informational Sections** | 5 (Sections 1A, 1B, 5, 6, 8 -- advisory/disclosure, no data entry) |

### New SSA-Specific Fields (5)

| Field | Type | Section |
|-------|------|---------|
| `ssa_parent_type` | enum | Header |
| `ssa_parent_other_description` | string | Header |
| `ssa_approval_days` | integer | 2A |
| `ssa_approval_date` | date | 2A |
| `ssa_consent_delivery_days` | integer | 2C |
| `ssa_time_periods_start` | enum | 3 |
| `ssa_deposit_delivery` | enum | 4 |

**Note:** `ssa_agreement_date` maps to an existing field pattern. The property, buyer, seller, and tracking fields are inherited from the parent offer chain and were already defined in the RPA spec.

### Reused Fields (6)

| Field | Source |
|-------|--------|
| `property_address` | RPA header |
| `buyers` | RPA header |
| `sellers` | RPA header |
| `ssa_agreement_date` | Agreement date pattern |
| `id`, `document_type`, `parent_id`, `session_id` | Core tracking |
| `status`, `created_at`, `updated_at` | Core tracking |
