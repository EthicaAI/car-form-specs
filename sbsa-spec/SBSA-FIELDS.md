# Complete SBSA Field Reference

This document lists all fields in the Statewide Buyer and Seller Advisory (SBSA).

**Source Document:** C.A.R. Form SBSA, Revised 6/24 (15 pages)
**Last Updated:** 2026-02-08

---

## Overview

The SBSA is a near-zero-touch advisory form. It contains **6 data-entry fields** (2 header fields + 4 local disclosure checkboxes) across 15 pages. The remaining content is entirely pre-printed advisory text covering 71 topics.

---

## Header Fields (Page 1)

| Form Location | Field | Data Type | Notes |
|---------------|-------|-----------|-------|
| Page 1, footer | Phone | phone | Brokerage phone number -- auto-fills from transaction context |
| Page 1, footer | Fax | phone | Brokerage fax number -- auto-fills from transaction context |

These are pre-populated from the brokerage/transaction context. They are not user-entered during the voice flow.

---

## Local Disclosure Checkboxes (Page 15, Section G)

| Form Location | Field | Data Type | Notes |
|---------------|-------|-----------|-------|
| Page 15, Section G, line A | Local advisory/disclosure A | checkbox + text | Optional: check if a local advisory is attached, describe |
| Page 15, Section G, line B | Local advisory/disclosure B | checkbox + text | Optional: check if a local advisory is attached, describe |
| Page 15, Section G, line C | Local advisory/disclosure C | checkbox + text | Optional: check if a local advisory is attached, describe |
| Page 15, Section G, line D | Local advisory/disclosure D | checkbox + text | Optional: check if a local advisory is attached, describe |

These 4 lines are used to identify any local advisories or disclosures that are being attached to the SBSA. They are optional and jurisdiction-dependent.

---

## Signature Fields (Excluded -- Handled by E-Sign)

| Form Location | Signer | Field Type |
|---------------|--------|------------|
| Page 15, bottom | Buyer 1 signature | Signature |
| Page 15, bottom | Buyer 1 date | Date |
| Page 15, bottom | Buyer 2 signature | Signature |
| Page 15, bottom | Buyer 2 date | Date |
| Page 15, bottom | Seller 1 signature | Signature |
| Page 15, bottom | Seller 1 date | Date |
| Page 15, bottom | Seller 2 signature | Signature |
| Page 15, bottom | Seller 2 date | Date |

**Total signature fields:** 8 (4 signatures + 4 dates)

---

## VoicePilot Acknowledgement Fields

These fields are used in the VoicePilot voice flow to confirm that each party has been advised on the major sections of the SBSA. They are not form fields -- they are verbal confirmations that gate the e-sign step.

| Field ID | Type | Question | Review? |
|----------|------|----------|---------|
| `sbsa.p1.phone` | phone | Enter the phone number | Yes |
| `sbsa.p1.fax` | phone | Enter the fax number | Yes |
| `sbsa.p2.buyerInvestigations` | yes_no | Have you conducted thorough investigations of the Property personally and with professionals? | Yes |
| `sbsa.p2.furtherInspections` | yes_no | Have you contacted qualified experts for further inspections if recommended? | Yes |
| `sbsa.p3.sellerDisclosure` | yes_no | Have you disclosed all material facts known to you that affect the property value or desirability? | Yes |
| `sbsa.p4.brokerVisualInspection` | yes_no | Have brokers conducted a reasonably competent and diligent visual inspection of accessible areas? | Yes |
| `sbsa.p5.seekProfessionalAdvice` | yes_no | Have you sought legal, tax, and other assistance from appropriate professionals to understand transaction implications? | Yes |

---

## Summary

| Metric | Value |
|--------|-------|
| **Data Fields (header)** | 2 |
| **Data Fields (local disclosures)** | 4 |
| **Signature Fields (excluded)** | 8 |
| **VoicePilot Acknowledgement Fields** | 7 (2 header + 5 yes/no) |
| **Schema Changes Required** | None -- all fields auto-fill or are acknowledgement gates |
