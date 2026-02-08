# Complete FVAC Field Reference

This document lists all fields in the FHA/VA Amendatory Clause (FVAC) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts` (`offerDocumentSchema`)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Document Identification](#document-identification)
- [Agreement Reference](#agreement-reference)
- [Property & Parties](#property--parties)
- [Appraised Value](#appraised-value)
- [Supersede Flag](#supersede-flag)
- [Certification](#certification)
- [Status & Tracking](#status--tracking)
- [Timestamps](#timestamps)

---

## Document Identification

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | Always 'fvac' for FHA/VA Amendatory Clause |
| `parent_id` | uuid | Links to the parent agreement (RPA or other) |
| `fvac_number` | number | Amendatory Clause No. (top of form) |
| `session_id` | string | Voice/text session tracking |
| `agent_id` | string | Creating agent |

---

## Agreement Reference

Fields identifying the parent document this FVAC amends.

| Field | Type | Description |
|-------|------|-------------|
| `agreement_type` | enum | 'purchase_agreement', 'other' — what type of document this amends |
| `agreement_type_other` | string | Description if "Other" agreement type selected |
| `agreement_date` | date | Date of the parent agreement |

---

## Property & Parties

Inherited from the parent agreement. These fields exist in `offerDocumentSchema`.

| Field | Type | Description |
|-------|------|-------------|
| `property_address` | string | Property street address (property known as) |
| `buyers` | array | Array of buyer objects (name, email, phone) |
| `sellers` | array | Array of seller names (from form header) |

---

## Appraised Value

The single core data field unique to the FVAC.

| Field | Type | Description |
|-------|------|-------------|
| `appraised_value` | currency | Minimum appraised value of the property — the threshold below which the buyer is not obligated to complete the purchase |

**Context:** This value comes from a written statement by the Federal Housing Commissioner, Department of Veterans Affairs, or a Direct Endorsement lender. The buyer retains the option to proceed regardless of the appraisal amount.

---

## Supersede Flag

| Field | Type | Description |
|-------|------|-------------|
| `supersedes_previous_fvac` | boolean | Checkbox: "Due to a modification of the price stated in a previous amendatory clause, this FHA/VA Amendatory Clause reflects the current purchase price and supersedes any previous amendatory clause." |

**Rule:** If the purchase price increases after signing the initial FVAC, a new FVAC must be signed before Close Of Escrow. This flag marks the replacement clause.

---

## Certification

Section 2 is a certification statement, not a data-entry section. All parties certify the sales contract terms are true.

| Field | Type | Description |
|-------|------|-------------|
| `buyer_certification` | boolean | Buyer certifies terms and conditions are true |
| `seller_certification` | boolean | Seller certifies terms and conditions are true |
| `agent_certification` | boolean | Agent/Broker certifies terms and conditions are true |

**Warning:** Making false statements is a federal crime under Title 18 U.S. Code Section 1001 et seq., with penalties including fine, imprisonment, or both.

---

## Status & Tracking

Inherited from the unified offer document schema.

| Field | Type | Description |
|-------|------|-------------|
| `status` | enum | 'draft', 'pending', 'signed', 'superseded' |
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
| **Total FVAC Data Fields** | 8 unique data fields |
| **Fields in Schema** | 8 (100%) |
| **New Fields Added** | 2 (`appraised_value`, `supersedes_previous_fvac`) |
| **Pre-existing Fields Reused** | 6 (from unified offerDocumentSchema) |
| **Signature Fields (excluded)** | 10 (handled by e-sign integration) |
| **Certification Fields** | 3 (buyer, seller, agent — implicit via signature) |
| **Informational Paragraphs** | 3 (appraised value clause, FHA exemptions, federal warning) |

### Fields Added in This Spec (2 new schema fields)

| Field | Type | Section |
|-------|------|---------|
| `appraised_value` | currency | Section 1 (within quoted clause) |
| `supersedes_previous_fvac` | boolean | Header (checkbox before Section 1) |

### CSV Field ID Cross-Reference (VoicePilot)

The VoicePilot field IDs from the FVAJ.csv use a `fvaj.*` prefix. Mapping:

| CSV Field ID | Schema Field | Notes |
|--------------|-------------|-------|
| `fvaj.p1.agreementType` | `agreement_type` | enum: purchase_agreement, other |
| `fvaj.p1.agreementDate` | `agreement_date` | date |
| `fvaj.p1.property` | `property_address` | text |
| `fvaj.p1.buyer` | `buyers[0].name` | text |
| `fvaj.p1.seller` | `sellers[0].name` | text |
| `fvaj.p1.appraisedValue` | `appraised_value` | currency |
| `fvaj.p2.buyerCertification` | `buyer_certification` | yes_no (implicit via signature) |
| `fvaj.p2.sellerCertification` | `seller_certification` | yes_no (implicit via signature) |
| `fvaj.p2.agentCertification` | `agent_certification` | yes_no (implicit via signature) |
