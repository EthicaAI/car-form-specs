# Complete IDA Field Reference

This document lists all fields in the Increased Deposit Addendum (IDA) as defined by the C.A.R. form and VoicePilot field mapping.

**Source Form:** C.A.R. Form IDA, 12/24 (1 page)
**VoicePilot CSV:** `docs/form-specs/_queue/voicepilot-fields/IDA.csv`
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Reference](#agreement-reference)
- [Increased Deposit Condition](#increased-deposit-condition)
- [Combined Deposit](#combined-deposit)
- [Signatures (Excluded)](#signatures-excluded)

---

## Agreement Reference

Header fields identifying the parent agreement, property, and parties.

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `ida.p1.agreementType` | enum_single | Type of agreement: "Purchase Agreement" or "Other" (with description) | Header |
| `ida.p1.agreementDate` | date | Date of the referenced Agreement | Header |
| `ida.p1.propertyKnownAs` | address | Property street address | Header |
| `ida.p1.buyerName` | entityType | Buyer name(s) | Header |
| `ida.p1.sellerName` | entityType | Seller name(s) | Header |

---

## Increased Deposit Condition

Section 1 fields defining when the increased deposit must be delivered to Escrow Holder.

| Field ID | Type | Description | Depends On | Form Location |
|----------|------|-------------|------------|---------------|
| `ida.p1.increasedDepositCondition` | enum_single | Trigger condition: "Upon removal of all contingencies", "On a specific date", or "Upon the sum of" | -- | Section 1 |
| `ida.p1.specificDateCondition` | date | The specific date for delivery (only when condition = "On a specific date") | `ida.p1.increasedDepositCondition` = "On a specific date" | Section 1 |
| `ida.p1.conditionSum` | currency | Dollar amount threshold (only when condition = "Upon the sum of") | `ida.p1.increasedDepositCondition` = "Upon the sum of" | Section 1 |

**Conditional Logic:** The three options under `increasedDepositCondition` are mutually exclusive (radio-style). Only the selected condition's sub-field is collected:
- "Upon removal of all contingencies" -- no sub-field needed
- "On a specific date" -- collects `specificDateCondition`
- "Upon the sum of" -- collects `conditionSum`

---

## Combined Deposit

Section 2 fields recording the total deposit after the increase.

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `ida.p2.combinedDepositTotal` | currency | Combined total of Initial Deposit + Increased Deposit | Section 2 |
| `ida.p2.combinedDepositPercent` | percent | Combined deposit as a percentage of purchase price (informational only, not a contractual term) | Section 2 |

---

## Signatures (Excluded)

Signature and date fields are handled by e-sign integration and are not captured in the voice/text flow.

| Form Field | Role | Count |
|------------|------|-------|
| Seller 1 signature + date | Seller acknowledgement | 2 fields |
| Seller 2 signature + date | Seller acknowledgement | 2 fields |
| Buyer 1 signature + date | Buyer acknowledgement | 2 fields |
| Buyer 2 signature + date | Buyer acknowledgement | 2 fields |

**Total excluded:** 8 signature/date fields

---

## Summary

| Metric | Value |
|--------|-------|
| **Total Data Fields** | 7 |
| **Agreement Reference Fields** | 5 |
| **Increased Deposit Condition Fields** | 3 (1 enum + 2 conditional) |
| **Combined Deposit Fields** | 2 |
| **Signature Fields (excluded)** | 8 (handled by e-sign) |
| **Informational Paragraphs** | 1 (Section 3 -- liquidated damages rule) |
| **Conditional Dependencies** | 2 (specificDateCondition and conditionSum depend on increasedDepositCondition) |
