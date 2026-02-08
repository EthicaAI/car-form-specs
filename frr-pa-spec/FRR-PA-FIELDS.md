# Complete FRR-PA Field Reference

This document lists all fields in the Federal Reporting Requirement Purchase Addendum (FRR-PA).

**Source Document:** C.A.R. Form FRR-PA, 10/25 (1 page)
**Last Updated:** 2026-02-08

---

## Overview

The FRR-PA is a light-touch addendum with **10 data-entry fields** on a single page. It establishes FinCEN anti-money-laundering reporting obligations for qualifying transactions (entity/trust buyers, all-cash or non-reporting-institution financing, 1-4 unit residential properties).

---

## Header Fields -- Incorporation of Addendum (Paragraph 0)

| # | Field | Field ID | Data Type | Notes |
|---|-------|----------|-----------|-------|
| 1 | Purchase Agreement type | `frr-pa.p0.purchaseAgreementType` | enum_single | RPA, NCPA, VLPA, RIPA, or RU-PA |
| 2 | Agreement date | `frr-pa.p0.agreementDate` | date | Date of the parent Purchase Agreement |
| 3 | Property description | `frr-pa.p0.propertyDescription` | text | Property address / description |
| 4 | Seller alias | `frr-pa.p0.sellerAlias` | text | Name(s) of the Seller |
| 5 | Buyer alias | `frr-pa.p0.buyerAlias` | text | Name(s) of the Buyer |

These fields link the FRR-PA to its parent agreement. In practice, they auto-fill from transaction context (property address, party names, agreement date). The purchase agreement type requires selection.

---

## Condition Fields -- Conditions for Reporting Obligations (Paragraph 2)

| # | Field | Field ID | Data Type | Notes |
|---|-------|----------|-----------|-------|
| 6 | Property type | `frr-pa.p2.propertyType` | enum_multi | 1-4 residential units, vacant land for 1-4 units, or coop shares |
| 7 | Buyer type | `frr-pa.p2.buyerType` | enum_single | Legal entity or trust |
| 8 | Purchase type | `frr-pa.p2.purchaseType` | enum_single | All-cash or financing through non-reporting institution |

These fields confirm the three conditions that trigger the FinCEN reporting obligation. All three must be met for the reporting requirement to apply.

---

## Delivery Timeline -- Delivery of Required Information (Paragraph 4)

| # | Field | Field ID | Data Type | Notes |
|---|-------|----------|-----------|-------|
| 9 | Delivery days | `frr-pa.p4.deliveryDays` | integer_days | Days after request to deliver FinCEN information (default: 7) |

This field captures the negotiated timeline for delivering required information to the Reporting Person. The form defaults to 7 Days but allows customization.

---

## Signature Fields (Excluded -- Handled by E-Sign)

| Form Location | Signer | Field Type |
|---------------|--------|------------|
| Bottom of page | Buyer 1 signature | Signature |
| Bottom of page | Buyer 1 date | Date |
| Bottom of page | Buyer 2 signature | Signature |
| Bottom of page | Buyer 2 date | Date |
| Bottom of page | Seller 1 signature | Signature |
| Bottom of page | Seller 1 date | Date |
| Bottom of page | Seller 2 signature | Signature |
| Bottom of page | Seller 2 date | Date |

**Total signature fields:** 8 (4 signatures + 4 dates)

---

## Enum Value Definitions

### `frr-pa.p0.purchaseAgreementType`
| Value | Description |
|-------|-------------|
| `rpa` | Residential Purchase Agreement (C.A.R. Form RPA) |
| `ncpa` | New Construction Purchase Agreement (C.A.R. Form NCPA) |
| `vlpa` | Vacant Land Purchase Agreement (C.A.R. Form VLPA) -- only if 1-4 residential units |
| `ripa` | Residential Income Purchase Agreement (C.A.R. Form RIPA) -- 1-4 units |
| `ru_pa` | Residential Units Purchase Addendum (C.A.R. Form RU-PA) -- mixed-use, 1-4 residential units |

### `frr-pa.p2.propertyType`
| Value | Description |
|-------|-------------|
| `residential_1_4` | Real property with 1-4 residential units |
| `vacant_land_1_4` | Vacant land for which transferee intends to build 1-4 residential units |
| `coop_shares` | Shares in a cooperative housing corporation |

### `frr-pa.p2.buyerType`
| Value | Description |
|-------|-------------|
| `legal_entity` | Buyer is a legal entity (LLC, corporation, partnership, etc.) |
| `trust` | Buyer is a trust |

### `frr-pa.p2.purchaseType`
| Value | Description |
|-------|-------------|
| `all_cash` | Buyer is making an all-cash purchase |
| `non_reporting_financing` | Buyer is financing through an institution without independent money laundering reporting obligation |

---

## Summary

| Metric | Value |
|--------|-------|
| **Header Fields** | 5 |
| **Condition Fields** | 3 |
| **Delivery Timeline Fields** | 1 |
| **Total Data Fields** | 9 |
| **Signature Fields (excluded)** | 8 |
| **Schema Changes Required** | 9 new fields (all FRR-PA-specific) |
