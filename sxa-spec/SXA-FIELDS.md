# Complete SXA Field Reference

This document lists all fields in the Seller's Intent to Exchange Addendum (SXA) as defined in the FreeTC schema.

**Source:** C.A.R. Form SXA, Reviewed 6/25 (1 page)
**CSV Reference:** `docs/form-specs/_queue/voicepilot-fields/SXA.csv`
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Reference](#agreement-reference)
- [Other Property](#other-property)
- [Failure of Exchange](#failure-of-exchange)
- [Additional Terms](#additional-terms)
- [Signatures (Excluded)](#signatures-excluded)

---

## Agreement Reference

Fields linking the SXA to the parent Purchase Agreement and identifying the parties.

| Field | FieldID | Type | Description |
|-------|---------|------|-------------|
| Agreement Date | `sxa.p1.agreementDate` | date | Date of the parent Purchase Agreement |
| Property Known As | `sxa.p1.propertyKnownAs` | text | Property name/address from the agreement |
| Buyer Name | `sxa.p1.buyerReferredToAs` | text | Name referred to as Buyer in the agreement |
| Seller Name | `sxa.p1.sellerReferredToAs` | text | Name referred to as Seller in the agreement |

---

## Other Property

Fields identifying the replacement property for the 1031 exchange.

| Field | FieldID | Type | Description |
|-------|---------|------|-------------|
| Other Property Description | `sxa.p2.otherPropertyDescription` | text | Description of the known Other Property in the exchange |
| Other Property Location (TBD) | `sxa.p2.otherPropertyLocation` | text | Description if Other Property is to be located and designated by Seller later |

**Note:** Paragraph 2 presents two mutually exclusive options connected by "OR":
- The Other Property is specifically described (use `otherPropertyDescription`)
- The Other Property is to be located by Seller (use `otherPropertyLocation`)

---

## Failure of Exchange

Paragraph 4 options defining what happens if the exchange cannot be completed by Close of Escrow.

| Field | FieldID | Type | Description | Depends On |
|-------|---------|------|-------------|------------|
| Failure Option | `sxa.p4.failureExchangeOption` | enum_single | Selected fallback action: Close without extension (4A), Extend Close of Escrow (4B), Cancel transaction (4C), or Other (4D) | --- |
| Extension Days | `sxa.p4.extendEscrowDays` | integer_days | Number of days to extend Close of Escrow | `failureExchangeOption` = "Extend Close of Escrow" |
| Other Action | `sxa.p4.otherAction` | text | Free-text description of other action to take | `failureExchangeOption` = "Other" |

**Enum values for `sxa.p4.failureExchangeOption`:**
| Value | Form Reference | Behavior |
|-------|---------------|----------|
| Close without extension | Paragraph 4A | Transaction closes as scheduled, no extension |
| Extend Close of Escrow | Paragraph 4B | Close of Escrow extended by specified days |
| Cancel transaction | Paragraph 4C | Transaction canceled, buyer's deposit returned, all parties released |
| Other | Paragraph 4D | Custom action described in free text |

---

## Additional Terms

| Field | FieldID | Type | Description |
|-------|---------|------|-------------|
| Additional Terms | `sxa.p6.additionalTerms` | text | Any additional terms or conditions (Paragraph 6) |

---

## Signatures (Excluded)

The following signature fields are present on the form but excluded from the data schema. They are handled by the e-sign integration.

| Form Field | Status |
|------------|--------|
| Seller 1 signature + date | Excluded (e-sign) |
| Seller 2 signature + date | Excluded (e-sign) |
| Buyer 1 signature + date | Excluded (e-sign) |
| Buyer 2 signature + date | Excluded (e-sign) |

---

## Informational Sections (No Data Entry)

The following paragraphs contain boilerplate legal language and do not require data entry:

| Paragraph | Title | Content Summary |
|-----------|-------|-----------------|
| 1 | Seller's Intent to Exchange | Declares seller's intent to use the transaction as part of a 1031 exchange |
| 3 | Cooperation | Buyer agrees to cooperate; buyer shall not be required to take title to Other Property |
| 5 | Indemnity | Seller indemnifies buyer and agents from all liabilities and costs arising from the exchange |
| 7 | Tax and Legal Consequences | Advisory: 45-day identification window, 180-day completion window, consult attorney/CPA |
| 8 | Scope of Broker Duty | Disclaimer: No broker has given tax or legal advice regarding the exchange |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total SXA Data Fields** | 11 |
| **Agreement Reference Fields** | 4 |
| **Other Property Fields** | 2 |
| **Failure of Exchange Fields** | 3 |
| **Additional Terms Fields** | 1 |
| **Conditional Fields** | 2 (extendEscrowDays, otherAction) |
| **Signature Fields (excluded)** | 4 (handled by e-sign integration) |
| **Informational Paragraphs** | 5 (no data entry) |
