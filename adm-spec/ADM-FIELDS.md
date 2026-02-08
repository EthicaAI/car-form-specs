# Complete ADM Field Reference

This document lists all fields in the Addendum No. (ADM) form.

**Source Document:** C.A.R. Form ADM, Revised 6/25 (1 page)
**Last Updated:** 2026-02-08

---

## Overview

The ADM is a mostly free-text addendum form. The header section contains reference fields (agreement type, date, property, parties), and the body is a large free-text area for additional terms and conditions. Most header fields auto-fill from existing transaction context.

---

## Header Fields (Section 1 -- Agreement Reference)

These fields identify which agreement the addendum is being attached to.

| ZipForms ID | ZipForms Name | Title | VoicePilot Field ID | Type | Description |
|-------------|---------------|-------|---------------------|------|-------------|
| `D_1_1` | `D18059` | Addendum Number or Lookup | `adm.p1.addendumNumber` | text | The addendum number (e.g., "1", "2", "3") |
| `D_1_2` | `D248062` | X If Res Listing Agmt | `adm.p1.associatedAgreement` | checkbox | Checkbox: Purchase Agreement (part of agreement type selection) |
| `D_1_3` | `D248064` | X If Other Agmt | `adm.p1.associatedAgreement` | checkbox | Checkbox: Other agreement type |
| `D_1_4` | `D18055` | Other | `adm.p1.associatedAgreement` | text | Free-text for "Other" agreement type description |
| `D_1_5` | `D101721` | Dated | `adm.p1.date` | text | Date of the associated agreement |
| `D_1_7` | `D450` | Property, City, State and Zip | `adm.p1.property` | text | Property address (auto-fills from transaction) |
| `D_1_8` | `D255` | Buyer/Tenant 1 and 2 Names | `adm.p1.buyerTenant` | text | Buyer/Tenant names (auto-fills from transaction) |
| `D_1_9` | `D355` | Seller/Landlord 1 and 2 Names | `adm.p1.sellerHousingProvider` | text | Seller/Housing Provider names (auto-fills from transaction) |

**Note:** The associated agreement selection on the printed form includes checkboxes for "Purchase agreement", "Residential Lease or Month-to-Month Rental Agreement", and "Other". In ZipForms, these map to `D_1_2` (checkbox) and `D_1_3`/`D_1_4` (other checkbox + text). The VoicePilot flow consolidates this into a single `enum_single` field.

---

## Free-Text Body (Section 2 -- Terms and Conditions)

The body of the form is a large free-text area spanning approximately 23 lines. In ZipForms, this is represented as multiple text fields sharing the same underlying field name `D18056`.

| ZipForms ID | ZipForms Name | Title | Type | Description |
|-------------|---------------|-------|------|-------------|
| `D_1_10_1` through `D_1_10_23` | `D18056` | Terms & Conditions | text | Free-text lines for additional terms and conditions |

**Total lines:** Approximately 23 individual text fields, all mapped to the same logical field `D18056` (Terms & Conditions).

In VoicePilot, the free-text body would be captured as a single block of text during the voice flow, then split across the individual ZipForms line fields when syncing to the form.

---

## Signature Fields (Excluded -- Handled by E-Sign)

| Form Location | ZipForms ID | Signer | Field Type |
|---------------|-------------|--------|------------|
| Bottom of page | `D_1_11_1` | Buyer/Tenant 1 signature | Signature |
| Bottom of page | `D_1_11_2` | Buyer/Tenant 1 date | Date |
| Bottom of page | `D_1_12_1` | Buyer/Tenant 2 signature | Signature |
| Bottom of page | `D_1_12_2` | Buyer/Tenant 2 date | Date |
| Bottom of page | `D_1_13_1` | Seller/Housing Provider 1 signature | Signature |
| Bottom of page | `D_1_13_2` | Seller/Housing Provider 1 date | Date |
| Bottom of page | `D_1_14_1` | Seller/Housing Provider 2 signature | Signature |
| Bottom of page | `D_1_14_2` | Seller/Housing Provider 2 date | Date |

**Total signature fields:** 8 (4 signatures + 4 dates)

---

## ZipForms System Fields (Non-Form)

The ZipForms field delta JSON reports 596 total fields, but the vast majority are ZipForms platform UI elements (sort buttons, navigation, transaction management). The actual form fields are limited to:

| Category | Count |
|----------|-------|
| Header fields | 8 |
| Terms & Conditions lines | ~23 |
| Signature name fields | 4 (`Buyer/Tenant 1 Name`, `Buyer/Tenant 2 Name`, `Seller/Landlord 1 Name`, `Seller/Landlord 2 Name`) |
| System fields (Company, Agent, Property Address) | ~5 |
| ZipForms UI chrome (excluded) | ~556 |

---

## Summary

| Metric | Value |
|--------|-------|
| **Header Data Fields** | 8 |
| **Free-Text Body Lines** | ~23 (single logical field) |
| **Signature Fields (excluded)** | 8 |
| **ZipForms System Fields** | ~5 |
| **ZipForms UI Chrome (excluded)** | ~556 |
| **Schema Changes Required** | None -- header fields auto-fill from transaction context |
