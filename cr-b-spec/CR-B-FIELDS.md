# Complete CR-B Field Reference

This document lists all fields in the Buyer Contingency Removal (CR-B) form as defined for the FreeTC schema.

**Source:** C.A.R. Form CR-B, Revised 6/24 (1 page)
**VoicePilot CSV:** `_queue/voicepilot-fields/CR-B.csv` (21 rows)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Reference](#agreement-reference)
- [Property and Parties](#property-and-parties)
- [Selective Contingency Removal (Paragraph 2)](#selective-contingency-removal-paragraph-2)
- [All-Except Removal (Paragraph 3)](#all-except-removal-paragraph-3)
- [Blanket Removal (Paragraph 4)](#blanket-removal-paragraph-4)

---

## Agreement Reference

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| Agreement Type | `cr-b.p1.removalAgreement` | enum_single | Which document is referenced: Purchase Agreement, RR, RRRR, or Other |
| Other Document | `cr-b.p1.otherDocument` | text | Name of document if "Other" selected |
| Agreement Date | `cr-b.agreementDate` | date | Date of the referenced agreement |
| Property Address | `cr-b.property` | text | Property known as |

---

## Property and Parties

Property address and buyer/seller names are captured in the header. Buyer and seller are inherited from the parent agreement and not re-entered in the VoicePilot flow.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| Property | `cr-b.property` | text | Property known as (street address) |

---

## Selective Contingency Removal (Paragraph 2)

Buyer removes ONLY individually checked contingencies. Each is independent (except sub-options within 2C and 2E).

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| Loan Contingency | `cr-b.p2.loanContingency` | yes_no | Remove Loan Contingency (RPA 3L(1) and 8A) |
| Appraisal Contingency | `cr-b.p2.appraisalContingency` | yes_no | Remove Appraisal Contingency (RPA 3L(2) and 8B) |
| Investigation Contingency | `cr-b.p2.investigationContingency` | enum_single | Investigation removal option: Entire, Physical Only, Non-Physical Only, Entire-Except |
| Investigation Exception | `cr-b.p2.exception` | text | Items excepted if "Entire EXCEPT" selected |
| Insurance Contingency | `cr-b.p2.insuranceContingency` | yes_no | Remove Insurance Contingency (RPA 3L(4) and 8D) |
| Seller Documents Review | `cr-b.p2.sellerDocuments` | enum_single | Review of Seller Documents option: All, or All-Except |
| Documents Exception | `cr-b.p2.documentsException` | text | Documents excepted if "All EXCEPT" selected |
| Title Report | `cr-b.p2.titleReportContingency` | yes_no | Remove Preliminary (Title) Report Contingency (RPA 3L(6), 8F, 13) |
| HOA/OA Disclosures | `cr-b.p2.hoaDisclosures` | yes_no | Remove Common Interest (HOA or OA) Disclosures Contingency (RPA 3L(7), 8G, 11L) |
| Leased/Liened Items | `cr-b.p2.leasedLienedItems` | yes_no | Remove Review of Leased or Liened Items Contingency (RPA 3L(8), 8H, 9B(6)) |
| Sale of Buyer's Property | `cr-b.p2.saleOfProperty` | enum_multi | Sale of Buyer's Property conditions: Entering into contract, Close of Escrow, or both |
| Other Contingency | `cr-b.p2.otherContingency` | text | Specify any other contingency to remove |

---

## All-Except Removal (Paragraph 3)

Buyer removes ALL contingencies EXCEPT those specifically checked.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| All But Certain | `cr-b.p3.allButCertain` | yes_no | Confirm removing all contingencies except listed exceptions |
| Exceptions | `cr-b.p3.exceptions` | enum_multi | Which contingencies to keep: Loan, Appraisal, Insurance, Close of Buyer's Property, HOA Disclosures |
| Other Exception | `cr-b.p3.otherException` | text | Any additional exception not in the standard list |

---

## Blanket Removal (Paragraph 4)

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| All Removed | `cr-b.p4.allRemoved` | yes_no | Buyer removes ANY AND ALL buyer contingencies with no exceptions |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total Data Fields** | 21 |
| **Agreement Reference Fields** | 4 |
| **Selective Removal Fields (P2)** | 12 |
| **All-Except Removal Fields (P3)** | 3 |
| **Blanket Removal Fields (P4)** | 1 |
| **Signature Fields (excluded)** | 4 (2 buyer signatures + 2 dates) |
| **Informational Paragraphs** | 2 (P1 legal effect, P5 deposit warning) |
| **Ancillary Forms Referenced** | RPA, RR, RRRR, ADM, AEA |
