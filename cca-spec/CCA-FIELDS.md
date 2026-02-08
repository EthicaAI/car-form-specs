# Complete CCA Field Reference

This document lists all fields in the Court Confirmation Addendum (CCA) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts` (`offerDocumentSchema`)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Reference](#agreement-reference)
- [Property & Parties](#property--parties)
- [Court Confirmation Contingency](#court-confirmation-contingency)
- [Signatures (Excluded)](#signatures-excluded)

---

## Agreement Reference

Fields identifying the parent document this addendum is attached to.

| Field | Type | Description |
|-------|------|-------------|
| `agreement_type` | enum | 'purchase_agreement', 'counter_offer', 'other' — which document this is an addendum to |
| `counter_offer_number` | text | Counter Offer number (when `agreement_type` = 'counter_offer') |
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

## Court Confirmation Contingency

The single substantive field introduced by the CCA.

| Field | Type | Description |
|-------|------|-------------|
| `court_confirmation_date` | date | Deadline for court confirmation; if not obtained by this date, either party may cancel in writing |

**Cancellation rule:** If court confirmation is not obtained by `court_confirmation_date`, either Buyer or Seller may cancel the Agreement in writing. This is a mutual cancellation right — either party can invoke it.

**Context disclosure (informational, not a data field):** Court confirmation may be required in probate, conservatorship, guardianship, receivership, bankruptcy, divorce, or other proceedings. The court may allow open, competitive bidding. Broker may continue to market the property and represent other competitive bidders.

---

## Signatures (Excluded)

Signature fields are handled by the e-sign integration and are not part of the data schema.

| Form Field | Notes |
|------------|-------|
| Buyer 1 signature + date | Handled by e-sign |
| Buyer 2 signature + date | Handled by e-sign |
| Seller 1 signature + date | Handled by e-sign |
| Seller 2 signature + date | Handled by e-sign |

---

## Transaction-Level Flag

In addition to the fields above, the CCA relies on a **transaction-level flag** that triggers its generation:

| Field | Type | Description |
|-------|------|-------------|
| `court_confirmation_required` | boolean | Set to `true` when the sale requires court confirmation (probate, conservatorship, bankruptcy, divorce, etc.) |

This flag lives on the transaction/offer record, not on the CCA itself. When `court_confirmation_required = true`, the system auto-generates the CCA addendum.

---

## Summary

| Metric | Value |
|--------|-------|
| **Total CCA Form Fields** | 8 data fields |
| **Fields in Schema** | 8 (100%) |
| **New Fields Added** | 2 (`court_confirmation_required`, `court_confirmation_date`) |
| **Pre-existing Fields Reused** | 6 (agreement_type, counter_offer_number, other_agreement_description, agreement_date, property_address, buyers/sellers) |
| **Signature Fields (excluded)** | 4 (handled by e-sign integration) |
| **Informational Paragraphs** | 1 (competitive bidding disclosure) |
