# Complete TA Field Reference

This document lists all fields in the Trust Advisory (TA).

**Source Document:** C.A.R. Form TA, Reviewed 6/25 (2 pages)
**VoicePilot CSV:** `docs/form-specs/_queue/voicepilot-fields/TA.csv`
**Last Updated:** 2026-02-08

---

## Overview

The TA is a zero-touch advisory form. It contains **no data-entry fields** on the printed form. All blank areas are signature and date lines handled by the e-sign integration. The VoicePilot CSV defines advisory confirmation fields used in the voice flow to walk parties through their trust-related obligations.

---

## Signature Fields (Excluded -- Handled by E-Sign)

| Form Location | Signer | Field Type |
|---------------|--------|------------|
| Page 2, bottom | Seller 1 signature | Signature |
| Page 2, bottom | Seller 1 date | Date |
| Page 2, bottom | Seller 2 signature | Signature |
| Page 2, bottom | Seller 2 date | Date |
| Page 2, bottom (At Time of Listing) | Real Estate Broker signature | Signature |
| Page 2, bottom (At Time of Listing) | Broker date | Date |
| Page 2, bottom (At Time of Sale) | Buyer 1 signature | Signature |
| Page 2, bottom (At Time of Sale) | Buyer 1 date | Date |
| Page 2, bottom (At Time of Sale) | Buyer 2 signature | Signature |
| Page 2, bottom (At Time of Sale) | Buyer 2 date | Date |

**Total signature fields:** 10 (5 signatures + 5 dates)

---

## VoicePilot Advisory Fields

These fields are defined in the VoicePilot CSV. They are **advisory confirmation fields** used to structure the voice flow. The voice agent walks through each section and confirms the parties have been informed of their obligations.

### Paragraph 1: Seller Exemptions

| Field ID | Step | Type | Description | Depends On |
|----------|------|------|-------------|------------|
| `ta.p1.exemptionApplicable` | 1.0 | enum_multi | Select exemptions that apply to the Seller | -- |

### Paragraph 2: Seller Compliance Requirements

| Field ID | Step | Type | Description | Depends On |
|----------|------|------|-------------|------------|
| `ta.p2.materialFactDisclosures` | 2.0 | yes_no | Does the Seller need to disclose known material facts? | -- |
| `ta.p2.hazardZonesDisclosure` | 3.0 | yes_no | Is the Seller required to disclose earthquake fault zones or other hazard zones? | -- |
| `ta.p2.smokeAlarmsCompliance` | 4.0 | yes_no | Is compliance with operable smoke alarms required for this sale? | -- |
| `ta.p2.waterHeatersCompliance` | 5.0 | yes_no | Is compliance with water heater anchoring required for this sale? | -- |
| `ta.p2.leadPaintDisclosure` | 6.0 | yes_no | Is the Seller required to disclose lead-based paint hazards? | -- |
| `ta.p2.coDeviceCompliance` | 7.0 | yes_no | Is compliance with carbon monoxide devices required for this sale? | -- |
| `ta.p2.waterPlumbingCompliance` | 8.0 | yes_no | Is compliance with water conserving plumbing fixtures required for this sale? | -- |
| `ta.p2.taxWithholdingDetails` | 9.0 | text | Provide details on tax withholding obligations | -- |
| `ta.p2.megansLawDisclosure` | 10.0 | yes_no | Is the Megan's Law Database Disclosure applicable? | -- |

### Paragraph 3: Other Considerations

| Field ID | Step | Type | Description | Depends On |
|----------|------|------|-------------|------------|
| `ta.p3.localLawObligations` | 11.0 | yes_no | Are there any local law obligations that need to be fulfilled? | -- |
| `ta.p3.deathConcerns` | 12.0 | text | Buyer concerns about the manner, location, or details of a death at the Property | `ta.p3.deathOccurred` = yes |

### Paragraph 4: Broker Obligations

| Field ID | Step | Type | Description | Depends On |
|----------|------|------|-------------|------------|
| `ta.p4.brokerInspectionReport` | 13.0 | yes_no | Is a broker's visual inspection report required? | -- |
| `ta.p4.agencyDisclosure` | 14.0 | yes_no | Is agency relationship disclosure required? | -- |

---

## Conditional Logic

The TA has one conditional dependency:

| Field | Depends On | Condition |
|-------|-----------|-----------|
| `ta.p3.deathConcerns` | `ta.p3.deathOccurred` | Only shown when `ta.p3.deathOccurred` = yes |

**Note:** The `ta.p3.deathOccurred` field is referenced as a dependency in the CSV but is not itself defined as a CSV row. It is a gating question that determines whether the buyer has concerns about a death at the property.

---

## Summary

| Metric | Value |
|--------|-------|
| **Data Fields** | 0 (on printed form) |
| **Signature Fields (excluded)** | 10 |
| **VoicePilot Advisory Fields** | 14 |
| **Conditional Dependencies** | 1 (deathConcerns depends on deathOccurred) |
| **Schema Changes Required** | None |
