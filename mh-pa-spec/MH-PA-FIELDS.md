# Complete MH-PA Field Reference

This document lists all fields in the Manufactured or Mobile Home Purchase Addendum (MH-PA) as defined by the C.A.R. form and VoicePilot field mapping.

**Source Form:** C.A.R. Form MH-PA, Revised 6/24 (2 pages)
**VoicePilot CSV:** `docs/form-specs/_queue/voicepilot-fields/MH-PA.csv`
**Last Updated:** 2026-02-08

---

## Field Categories

- [Manufactured Home Type](#manufactured-home-type)
- [Additional Description](#additional-description)
- [Additional Seller Financing Terms](#additional-seller-financing-terms)
- [Assumption](#assumption)
- [Additional Allocation of Costs](#additional-allocation-of-costs)
- [Residency Application and Park Rules](#residency-application-and-park-rules)
- [Park Conditions for Closing](#park-conditions-for-closing)
- [Form Fields Not in CSV](#form-fields-not-in-csv)
- [Signatures (Excluded)](#signatures-excluded)

---

## Manufactured Home Type

Section 1 -- the primary classification that drives all conditional branching (Step 1.0).

| Field ID | Type | Description | Depends On | Form Location |
|----------|------|-------------|------------|---------------|
| `mh-pa.1.type` | enum_single | Type of manufactured home: Personal Property on Leased/Rented Land (A1), Personal Property To Be Sold with Real Property (A2), or Real Property Manufactured Home (B) | -- | Section 1 |

### Fields for A(1): Personal Property on Leased or Rented Land

| Field ID | Type | Description | Depends On | Form Location |
|----------|------|-------------|------------|---------------|
| `mh-pa.1.spaceNumber` | text | Space number in the mobile home park | `mh-pa.1.type` = A1 | Section 1A(1) |
| `mh-pa.1.parkName` | text | Name of the mobile home park | `mh-pa.1.type` = A1 | Section 1A(1) |
| `mh-pa.1.parkAddress` | address | Park address (street, city, county, state, zip) | `mh-pa.1.type` = A1 | Section 1A(1) |

### Fields for A(2): Personal Property To Be Sold with Real Property

| Field ID | Type | Description | Depends On | Form Location |
|----------|------|-------------|------------|---------------|
| `mh-pa.1.realPropertyAddress` | address | Real property address (city, county, state, zip) | `mh-pa.1.type` = A2 | Section 1A(2) |
| `mh-pa.1.purchasePriceManufacturedHome` | currency | Purchase price allocated to the manufactured home | `mh-pa.1.type` = A2 | Section 1A(2) |
| `mh-pa.1.purchasePriceRealProperty` | currency | Purchase price allocated to the real property | `mh-pa.1.type` = A2 | Section 1A(2) |

### Fields for B: Real Property Manufactured Home

| Field ID | Type | Description | Depends On | Form Location |
|----------|------|-------------|------------|---------------|
| `mh-pa.1.realPropertyCounty` | text | County where the real property manufactured home is located | `mh-pa.1.type` = B | Section 1B |
| `mh-pa.1.realPropertyZip` | text | Zip code for the real property manufactured home | `mh-pa.1.type` = B | Section 1B |
| `mh-pa.1.assessorParcelNo` | text | Assessor's Parcel Number (APN) | `mh-pa.1.type` = B | Section 1B |

**Conditional Logic:** The three options under `mh-pa.1.type` are mutually exclusive. Only the selected type's sub-fields are collected. This is the most complex branching point in the form.

---

## Additional Description

Section 2 -- physical and registration details of the manufactured home (Step 2.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `mh-pa.2.manufacturersName` | text | Manufacturer's name | Section 2 |
| `mh-pa.2.model` | text | Model name/number | Section 2 |
| `mh-pa.2.dateOfManufacture` | date | Date the home was manufactured | Section 2 |
| `mh-pa.2.dateOfFirstSale` | date | Date of the first sale of the home | Section 2 |
| `mh-pa.2.propertyTaxRoll` | enum_single | Tax status: On Local Property Tax Roll or Annual Registration and In Lieu Tax | Section 2 |
| `mh-pa.2.approximateWidth` | text | Approximate width of the home | Section 2 |
| `mh-pa.2.approximateLength` | text | Approximate length without hitch | Section 2 |
| `mh-pa.2.expandoSize` | text | Expando (slide-out) size | Section 2 |
| `mh-pa.2.hcdHudLicenseDecalNumber` | text | HCD/HUD license or decal number | Section 2 |
| `mh-pa.2.serialNumbers` | text | Serial numbers (up to 3 on form; single text field in CSV) | Section 2 |

**Note:** The form provides space for up to 3 serial numbers and 3 HCD/HUD Label/Insignia numbers. The CSV captures serial numbers as a single text field. HCD/HUD Label/Insignia numbers are not in the CSV (see Form Fields Not in CSV section).

---

## Additional Seller Financing Terms

Section 3 -- applies only to seller-financed personal property manufactured homes (Step 3.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `mh-pa.3.complyRentalLeaseAgreement` | yes_no | Buyer must comply with rental/lease agreement and deliver modifications to seller within 30 days | Section 3(i) |
| `mh-pa.3.relocationNotice` | integer_days | Days of written notice buyer must provide seller before relocating the property | Section 3(ii) |
| `mh-pa.3.affixHomeConsent` | yes_no | Buyer prohibited from affixing home to land without seller's prior written consent | Section 3(iii) |

**Note:** These terms are pre-printed in the form as standard clauses (i, ii, iii). The CSV fields capture whether these terms are included and any variable data (notice period). This section applies only when seller financing is used for a personal property manufactured home.

---

## Assumption

Section 4 -- VA or Cal Vet loan assumption (Step 4.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `mh-pa.4.loanAssumption` | yes_no | Whether this is an assumption of a VA or Cal Vet loan | Section 4 |

**Note:** If yes, the sale is contingent upon seller receiving a release of liability and substitution of eligibility, unless otherwise agreed in writing.

---

## Additional Allocation of Costs

Section 6 -- fee allocation between buyer and seller (Step 6.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `mh-pa.6.hcdFees` | enum_single | HCD fees for registration and title documents paid by: Buyer, Seller, or Both | Section 6A |
| `mh-pa.6.useTax` | enum_single | Use tax charged at point of sale paid by: Buyer, Seller, or Both | Section 6B |

**Note:** If "Both" is checked, costs are split equally unless otherwise agreed.

---

## Residency Application and Park Rules

Section 8 -- for property located on leased or rented land (Step 8.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `mh-pa.8.leaseApprovalContingency` | yes_no | Whether buyer's approval of lease/rental agreement is a contingency | Section 8A |
| `mh-pa.8.investigationContingencyRemovalDays` | integer_days | Days to remove Investigation of Property contingency or after Delivery of Park rules (whichever occurs last) | Section 8A |
| `mh-pa.8.submitResidencyApplicationDays` | integer_days | Days after Acceptance to submit completed residency application (default: 5) | Section 8B |
| `mh-pa.8.obtainResidencyApprovalDays` | integer_days | Days prior to Close Of Escrow to obtain residency approval (default: 5) | Section 8C |

**Note:** Residency approval is a contingency in favor of the buyer. If buyer removes this contingency without park approval and the park rejects the application, buyer may still be obligated to complete the purchase and could be required to remove the home from the park.

---

## Park Conditions for Closing

Section 9 -- park-required repairs or improvements (Step 9.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `mh-pa.9.removalInvestigationContingencyDays` | integer_days | Days to remove Investigation of Property contingency or after Delivery of Park conditions for closing (whichever occurs later) | Section 9 |

**Note:** Per Civil Code Section 798.73.5, if the park requires repairs or improvements as a condition of closing, buyer and seller must reach agreement on cost allocation within this timeframe or either party may cancel.

---

## Form Fields Not in CSV

The following form fields appear on the printed form but are NOT captured in the VoicePilot CSV.

### Header: Agreement Reference

| Form Field | Type | Notes |
|-----------|------|-------|
| Agreement type (Purchase Agreement or Other) | enum | Inherited from parent agreement |
| Other agreement description | text | Inherited from parent agreement |
| Agreement date | date | Inherited from parent agreement |
| Property known as | text | Inherited from parent agreement |
| Seller name | text | Inherited from parent agreement |
| Buyer name | text | Inherited from parent agreement |

**Note:** Unlike most addendum CSVs, the MH-PA CSV does not include header/agreement reference fields. These are inherited from the parent agreement and auto-populated.

### Section 2: HCD/HUD Label/Insignia Numbers

| Form Field | Type | Notes |
|-----------|------|-------|
| HCD/HUD Label/Insignia 1 | text | Up to 3 on form; not in CSV |
| HCD/HUD Label/Insignia 2 | text | Not in CSV |
| HCD/HUD Label/Insignia 3 | text | Not in CSV |

### Section 1B: Real Property Manufactured Home -- City

| Form Field | Type | Notes |
|-----------|------|-------|
| City | text | Form has city field for type B; CSV only captures county and zip |

### Section 1A(2): Assessor's Parcel Number

| Form Field | Type | Notes |
|-----------|------|-------|
| Assessor's Parcel No. (for A2 type) | text | Form has APN for A2; CSV only maps APN to type B |

---

## Signatures (Excluded)

Signature and date fields are handled by e-sign integration and are not captured in the voice/text flow.

| Form Field | Role | Notes |
|------------|------|-------|
| Buyer 1 signature + date | Buyer acknowledgement | Page 2 |
| Buyer 2 signature + date | Buyer acknowledgement | Page 2 |
| Seller 1 signature + date | Seller acknowledgement | Page 2 |
| Seller 2 signature + date | Seller acknowledgement | Page 2 |
| Buyer initials (Page 1) | Per-page acknowledgement | Page 1 |
| Seller initials (Page 1) | Per-page acknowledgement | Page 1 |

**Total excluded:** All signature, date, and initials fields (handled by e-sign)

---

## Summary

| Metric | Value |
|--------|-------|
| **VoicePilot CSV Fields** | 32 |
| **Type Classification Fields** | 1 (enum driving all branching) |
| **Type-Conditional Sub-fields** | 10 (3 for A1 + 3 for A2 + 3 for B + 1 shared APN) |
| **Description Fields** | 10 |
| **Seller Financing Fields** | 3 |
| **Assumption Fields** | 1 |
| **Cost Allocation Fields** | 2 |
| **Park/Residency Fields** | 5 (4 in Section 8 + 1 in Section 9) |
| **Conditional Dependencies** | 10 (all type-conditional sub-fields depend on mh-pa.1.type) |
| **Header Fields (not in CSV)** | 6 (inherited from parent agreement) |
| **Signature Fields (excluded)** | All signatures, dates, initials |
| **Pre-printed Sections (no data)** | 4 (Sections 5, 7, 10, 11) |
