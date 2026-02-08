# Complete RLAS Field Reference

This document lists all 31 data fields in the Residential Lease After Sale (RLAS) as defined in the VoicePilot CSV.

**Source Document:** C.A.R. Form RLAS, Revised 12/25 (8 pages)
**CSV Source:** `docs/form-specs/_queue/voicepilot-fields/RLAS.csv`
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Identification](#agreement-identification)
- [Parties](#parties)
- [Property](#property)
- [Term](#term)
- [Escrow Payments](#escrow-payments)
- [Rent](#rent)
- [Security Deposit](#security-deposit)
- [Late Charges and NSF Fees](#late-charges-and-nsf-fees)
- [Parking](#parking)
- [Utilities](#utilities)
- [Stove and Refrigerator](#stove-and-refrigerator)
- [Maintenance](#maintenance)
- [Insurance](#insurance)

---

## Agreement Identification

| Field ID | Type | CSV Step | Description |
|----------|------|----------|-------------|
| `rlas.date` | date | 1.0 | Agreement date (top of form) |
| `rlas.closeOfEscrowDate` | date | 3.0 | Scheduled close of escrow date from purchase agreement |

---

## Parties

| Field ID | Type | CSV Step | Description |
|----------|------|----------|-------------|
| `rlas.sellerTenantName` | text | 2.0 | Name of the Seller/Tenant (former owner staying in property) |
| `rlas.buyerHousingProviderName` | text | 2.0 | Name of the Buyer/Housing Provider (new owner acting as landlord) |

---

## Property

| Field ID | Type | CSV Step | Description |
|----------|------|----------|-------------|
| `rlas.property.description` | text | 4.0 | Real property and improvements description (Paragraph 1A) |
| `rlas.property.residenceUse` | text | 4.0 | Named person(s) authorized for sole use as personal residence (Paragraph 1B) |

---

## Term

| Field ID | Type | CSV Step | Description |
|----------|------|----------|-------------|
| `rlas.term.commencementDate` | date | 5.0 | Commencement date -- typically the day after close of escrow (Paragraph 2) |
| `rlas.term.terminationDays` | integer_days | 5.0 | Number of calendar days after COE for lease termination (Paragraph 2) |
| `rlas.term.terminationFixedDate` | date | 5.0 | Specific termination date if using a fixed date instead of days (Paragraph 2) |

**Note:** Termination can be specified as either days-after-COE or a fixed date. If neither party has signed a new agreement at termination and Housing Provider accepts rent (other than past due), a month-to-month tenancy is created per Civil Code 1946.1.

---

## Escrow Payments

| Field ID | Type | CSV Step | Description |
|----------|------|----------|-------------|
| `rlas.escrowPaymentsType` | enum_multi | 6.0 | Which payments are paid from escrow proceeds: security deposit, first month's rent, full-term rent (Paragraph 3). Check all that apply. |

**Enum values:** `security_deposit`, `first_month_rent`, `full_term_rent`, `other`

---

## Rent

| Field ID | Type | CSV Step | Description |
|----------|------|----------|-------------|
| `rlas.rent.amount` | currency | 7.0 | Monthly rent amount (Paragraph 4A) |
| `rlas.rent.payableDay` | integer_days | 7.0 | Day of the month rent is payable -- default is 1st (Paragraph 4B) |
| `rlas.rent.paymentMethod` | enum_multi | 7.0 | Accepted payment methods (Paragraph 4D(1)): personal check, money order, cashier's check, escrow, wire/electronic, other |
| `rlas.rent.paymentDeliveryName` | text | 7.0 | Name of person to whom rent is delivered (Paragraph 4D(2)) |
| `rlas.rent.paymentDeliveryAddress` | address | 7.0 | Address where rent should be delivered (Paragraph 4D(2)) |

**Note:** Per Paragraph 4D(1), PayPal and Venmo are explicitly excluded as payment methods. Per Paragraph 4E, payments received are applied to the earliest amounts due or past due.

---

## Security Deposit

| Field ID | Type | CSV Step | Description |
|----------|------|----------|-------------|
| `rlas.securityDeposit.amount` | currency | 8.0 | Security deposit amount (Paragraph 5A). Max is one month's rent per California law. |
| `rlas.securityDeposit.paymentMethod` | enum_multi | 8.0 | Accepted payment methods for security deposit (Paragraph 5A): personal check, money order, cashier's check, escrow, wire/electronic, other |

**Note:** Per Paragraph 5B, the security deposit may be used for: (i) curing rent defaults, (ii) repairing damage beyond normal wear, (iii) cleaning premises, (iv) replacing personal property. Security deposit SHALL NOT be used as last month's rent. Housing Provider must return deposit within 21 days of vacancy with itemized statement per Civil Code 1950.5(g).

---

## Late Charges and NSF Fees

| Field ID | Type | CSV Step | Description |
|----------|------|----------|-------------|
| `rlas.lateCharge.daysAfterDue` | integer_days | 9.0 | Number of calendar days after due date before late charge applies (Paragraph 6A) |
| `rlas.lateCharge.amount` | currency | 9.0 | Late charge amount or percentage of rent (Paragraph 6A) |
| `rlas.nsfFee.firstCheck` | currency | 9.0 | NSF fee for the first returned check (Paragraph 6A) |
| `rlas.nsfFee.additionalChecks` | currency | 9.0 | NSF fee for each additional returned check (Paragraph 6A) |

**Note:** Per Paragraph 4D(3), if a check is returned NSF or tenant stops payment, Housing Provider may require cash payment for 3 months AND require all future rent by money order or cashier's check.

---

## Parking

| Field ID | Type | CSV Step | Description |
|----------|------|----------|-------------|
| `rlas.parking.isIncluded` | enum_single | 10.0 | Whether parking is permitted and included in rent (Paragraph 7A or 7B) |
| `rlas.parking.fee` | currency | 10.0 | Monthly parking rental fee if not included in rent (Paragraph 7A) |

**Enum values for isIncluded:** `included_in_rent`, `not_included`, `not_permitted`

**Note:** Parking spaces are for properly registered and operable motor vehicles only. Trailers, boats, campers, buses, and trucks (other than pick-up trucks) are excluded. No mechanical work or storage of inoperable vehicles allowed.

---

## Utilities

| Field ID | Type | CSV Step | Description |
|----------|------|----------|-------------|
| `rlas.utilities.exceptChargesPaidByHousingProvider` | text | 11.0 | Specific utility charges that are exceptions and paid by Housing Provider (Paragraph 9) |
| `rlas.utilities.addendumAgreement` | text | 11.0 | Utilities agreed to be paid by Housing Provider per a separate addendum (Paragraph 9) |

**Note:** Default rule is tenant pays all utilities and charges. The fields above capture exceptions. Housing Provider is only responsible for one usable phone jack and one telephone line. If utilities are not separately metered, tenant pays proportional share as directed by Housing Provider.

---

## Stove and Refrigerator

| Field ID | Type | CSV Step | Description |
|----------|------|----------|-------------|
| `rlas.stoveRefrigerator.included` | yes_no | 12.0 | Whether a stove and refrigerator are included per state law (Paragraph 11) |

**Note:** Under California law effective January 1, 2026, premises must include a stove and refrigerator in good working order. Tenant may elect to bring their own refrigerator (Paragraph 11C). Tenant may later request Housing Provider install one with 30 days written notice.

---

## Maintenance

| Field ID | Type | CSV Step | Description |
|----------|------|----------|-------------|
| `rlas.maintenance.gardenWateringEntity` | enum_single | 13.0 | Who is responsible for garden/landscaping watering (Paragraph 12B) |
| `rlas.maintenance.gardenMaintenanceEntity` | enum_single | 13.0 | Who is responsible for garden/landscaping maintenance (Paragraph 12C) |

**Enum values:** `housing_provider`, `tenant`, `hoa`

**Note:** Paragraph 12D allows tenant to specify additional maintenance responsibilities. State/local water use restrictions supersede any obligation to water gardens or maintain landscaping (Paragraph 12E).

---

## Insurance

| Field ID | Type | CSV Step | Description |
|----------|------|----------|-------------|
| `rlas.insurance.liabilityAmount` | currency | 14.0 | Minimum required liability insurance amount naming Housing Provider as additional insured (Paragraph 29C) |
| `rlas.insurance.policyCopyDeadline` | integer_days | 14.0 | Number of days before commencement to provide copy of insurance policy (Paragraph 29C) |

**Note:** Tenants are advised to carry renter's insurance (Paragraph 29A). Tenant must comply with any insurance requirements imposed by Housing Provider's insurer (Paragraph 29B).

---

## Summary

| Metric | Value |
|--------|-------|
| **Total Data Fields** | 31 |
| **Field Categories** | 13 |
| **VoicePilot Steps** | 14 |
| **Currency Fields** | 8 |
| **Date Fields** | 4 |
| **Text Fields** | 7 |
| **Enum (single) Fields** | 3 |
| **Enum (multi) Fields** | 3 |
| **Integer (days) Fields** | 4 |
| **Yes/No Fields** | 1 |
| **Address Fields** | 1 |
| **Signature Fields (excluded)** | ~24 (handled by e-sign) |
| **Pre-printed Paragraphs** | ~20 (no data entry) |
| **Embedded Sub-Forms** | 6 always-required + 18 conditional |
