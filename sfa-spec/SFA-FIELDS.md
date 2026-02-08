# Complete SFA Field Reference

This document lists all fields in the Seller Financing Addendum and Disclosure (SFA) as defined by the C.A.R. form and VoicePilot field mapping.

**Source Form:** C.A.R. Form SFA, Revised 6/22 (4 pages)
**VoicePilot CSV:** `docs/form-specs/_queue/voicepilot-fields/SFA.csv`
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Reference](#agreement-reference)
- [Principal, Interest, Payment, Maturity Terms](#principal-interest-payment-maturity-terms)
- [Loan Application and Credit Report](#loan-application-and-credit-report)
- [Credit Documents](#credit-documents)
- [Late Charge](#late-charge)
- [Balloon Payment](#balloon-payment)
- [Prepayment](#prepayment)
- [Due on Sale](#due-on-sale)
- [Request for Copy of Notice of Default](#request-for-copy-of-notice-of-default)
- [Request for Notice of Delinquency](#request-for-notice-of-delinquency)
- [Tax Service](#tax-service)
- [Title Insurance](#title-insurance)
- [Hazard Insurance](#hazard-insurance)
- [Proceeds to Buyer](#proceeds-to-buyer)
- [Negative Amortization / Deferred Interest](#negative-amortization--deferred-interest)
- [Form Fields Not in CSV](#form-fields-not-in-csv)
- [Signatures (Excluded)](#signatures-excluded)

---

## Agreement Reference

Header fields identifying the parent agreement, property, and parties (Step 1.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `sfa.agreementType` | enum_single | Type of agreement: Purchase Agreement, Counter Offer, or Other | Header |
| `sfa.counterOfferNumber` | text | Counter Offer number (when agreement type = Counter Offer) | Header |
| `sfa.otherAgreementDescription` | text | Description (when agreement type = Other) | Header |
| `sfa.agreementDate` | date | Date of the referenced Agreement | Header |
| `sfa.propertyDescription` | text | Property description / address | Header |
| `sfa.buyerName` | text | Buyer name(s) | Header |
| `sfa.sellerName` | text | Seller name(s) | Header |

---

## Principal, Interest, Payment, Maturity Terms

Section 1 -- core seller financing loan terms (Step 2.0).

| Field ID | Type | Description | Depends On | Form Location |
|----------|------|-------------|------------|---------------|
| `sfa.principalAmount` | currency | Principal amount of the seller-financed loan | -- | Section 1 |
| `sfa.interestRate` | percent | Interest rate per annum | -- | Section 1 |
| `sfa.paymentAmount` | currency | Periodic payment amount | -- | Section 1 |
| `sfa.paymentFrequency` | enum_single | Payment frequency: month, year, or other | -- | Section 1 |
| `sfa.otherPaymentFrequency` | text | Specify other payment frequency | `sfa.paymentFrequency` = "other" | Section 1 |
| `sfa.remainingYears` | integer_days | Number of years until remaining principal balance is due | -- | Section 1 |

**Note:** An interest rate of 0% or below the Applicable Federal Rate may trigger imputed interest taxation on the seller per IRS rules.

---

## Loan Application and Credit Report

Section 2 -- buyer application and seller approval timelines (Step 3.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `sfa.loanApplicationDays` | integer_days | Days after Acceptance for buyer to provide loan application (default: 5) | Section 2 |
| `sfa.creditReportDays` | integer_days | Days after receipt for seller to approve credit items (default: 5) | Section 2 |

---

## Credit Documents

Section 3 -- type of credit instrument (Step 4.0).

| Field ID | Type | Description | Depends On | Form Location |
|----------|------|-------------|------------|---------------|
| `sfa.creditDocumentType` | enum_single | Credit document type: Note and deed of trust, All-inclusive note and deed of trust, Installment land sale contract, Lease/option, Other | -- | Section 3 |
| `sfa.otherCreditDocumentDescription` | text | Specify other credit document type | `sfa.creditDocumentType` = "Other" | Section 3 |

---

## Late Charge

Section 4 -- applies only if checked (Step 5.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `sfa.lateChargeDays` | integer_days | Days after due date before late charge applies | Section 4 |
| `sfa.lateChargeAmount` | currency | Fixed late charge amount (mutually exclusive with percent) | Section 4 |
| `sfa.lateChargePercent` | percent | Late charge as percent of installment due (mutually exclusive with amount) | Section 4 |

**Note:** For single family residences that buyer intends to occupy, California Civil Code Section 2954.4(a) limits the late charge to no more than 6% of the total installment payment due and requires a grace period of no less than 10 days.

---

## Balloon Payment

Section 5 -- applies only if checked (Step 6.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `sfa.balloonPaymentAmount` | currency | Balloon payment amount | Section 5 |
| `sfa.balloonPaymentDueDate` | date | Due date for the balloon payment | Section 5 |

---

## Prepayment

Section 6 -- applies only if checked (Step 7.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `sfa.prepaymentPenaltyDescription` | text | Description of any prepayment penalty | Section 6 |

**Note:** California Civil Code Section 2954.9 contains limitations on prepayment penalties for residential 1-4 unit properties.

---

## Due on Sale

Section 7 -- applies only if checked (Step 8.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `sfa.dueOnSale` | yes_no | Whether seller has option to require immediate payment if property is transferred | Section 7 |

---

## Request for Copy of Notice of Default

Section 8 -- applies only for junior lien seller financing (Step 9.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `sfa.noticeDefaultRecordingFeePayer` | enum_single | Who pays recording fees: Buyer or Seller | Section 8 |

**Note:** Only applicable if seller is financing a loan secured by a second or junior lien. If not checked, seller is advised to consider recording a Request for Notice of Default.

---

## Request for Notice of Delinquency

Section 9 -- applies only for junior lien seller financing (Step 10.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `sfa.noticeDelinquencyFeePayer` | enum_single | Who pays recording and statutory lienholder fees: Buyer or Seller | Section 9 |
| `sfa.noticeDelinquencyRenewalFrequency` | integer_days | How often the Notice of Delinquency should be renewed (default: every 5 years) | Section 9 |

**Note:** Statutory request for notice of delinquency is only valid for 5 years but may be renewed. Only applicable if seller is financing a loan secured by a second or junior lien.

---

## Tax Service

Section 10 -- delinquent property tax monitoring (Step 11.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `sfa.taxServiceArrangement` | yes_no | Whether tax service will be arranged to report delinquent property taxes to seller | Section 10A |
| `sfa.taxServiceFeePayer` | enum_single | Who pays for initial and continued tax service: Buyer or Seller | Section 10B |

---

## Title Insurance

Section 11 -- coverage for both parties (Step 12.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `sfa.titleInsuranceCoverage` | yes_no | Whether title insurance coverage will be provided to both seller and buyer | Section 11 |

---

## Hazard Insurance

Section 12 -- property insurance provisions (Step 13.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `sfa.lossPayeeEndorsement` | yes_no | Whether escrow holder will add loss payee endorsement for seller | Section 12A |
| `sfa.earthquakeInsurance` | yes_no | Whether earthquake insurance will be obtained | Section 12B |
| `sfa.floodInsurance` | yes_no | Whether flood insurance will be obtained | Section 12B |

**Note:** Not applicable to vacant land unless insurable structures are on the land.

---

## Proceeds to Buyer

Section 13 -- cash proceeds at closing (Step 14.0).

| Field ID | Type | Description | Form Location |
|----------|------|-------------|---------------|
| `sfa.proceedsAmount` | currency | Approximate cash proceeds buyer will receive at closing | Section 13 |
| `sfa.proceedsSource` | text | Source of the cash proceeds | Section 13 |
| `sfa.proceedsPurpose` | text | Purpose for the disbursed proceeds | Section 13 |

---

## Negative Amortization / Deferred Interest

Section 14 -- negative amortization or deferred interest terms (Step 15.0).

| Field ID | Type | Description | Depends On | Form Location |
|----------|------|-------------|------------|---------------|
| `sfa.amortizationType` | enum_single | Type: All negative amortization added to principal (compound interest), All deferred interest due at maturity, or Other | -- | Section 14 |
| `sfa.otherAmortizationType` | text | Specify other type of negative amortization/deferred interest | `sfa.amortizationType` = "Other" | Section 14 |

**Note:** Check A, B, or C (one only). Negative amortization means buyer's periodic payments are less than interest earned. Deferred interest means no periodic payments required for a period. In either case, buyer may owe more than the original obligation.

---

## Form Fields Not in CSV

The following form sections contain data fields that are NOT covered by the VoicePilot CSV. These require separate data collection workflows.

### Section 15: All-Inclusive Deed of Trust / Installment Land Sale Contract

| Form Field | Type | Notes |
|-----------|------|-------|
| Party responsible for acceleration of senior encumbrance | enum | Buyer, Seller, or not specified |
| Refinancing/prepayment responsibilities | text | Rights regarding prepayment penalties and discounts |
| Periodic payment recipient | text | Seller, collection agent, or neutral third party |

### Section 16: Tax Identification Numbers

| Form Field | Type | Notes |
|-----------|------|-------|
| Buyer SSN/TIN | sensitive | Exchanged through escrow at close |
| Seller SSN/TIN | sensitive | Exchanged through escrow at close |

### Section 17: Other Credit Terms

| Form Field | Type | Notes |
|-----------|------|-------|
| Other terms, conditions, addenda | text | Free-form text |

### Section 18: Recording

| Form Field | Type | Notes |
|-----------|------|-------|
| Recording fee payer | enum | Buyer or Seller |

### Section 19: Junior Financing

| Form Field | Type | Notes |
|-----------|------|-------|
| Additional financing description | text | Explanation of junior financing |

### Section 20: Senior Loans and Encumbrances (1st and 2nd)

| Form Field | Type | Notes |
|-----------|------|-------|
| Lender/Servicer Name | text | Per lien (1st and 2nd) |
| Loan Number | text | Per lien |
| Original Balance | currency | Per lien |
| Current Balance | currency | Per lien |
| Periodic Payment | currency | Per lien |
| Including Impounds | currency | Per lien |
| Interest Rate | percent | Per lien |
| Fixed or Variable Rate | enum | Per lien |
| Lifetime Cap (Ceiling) | text | Variable rate only |
| Indicator (Underlying Index) | text | Variable rate only |
| Margins | text | Variable rate only |
| Maturity Date | date | Per lien |
| Amount of Balloon Payment | currency | Per lien |
| Date Balloon Payment Due | date | Per lien |
| Potential for Negative Amortization | enum | Yes, No, or Unknown |
| Due on Sale | enum | Yes, No, or Unknown |
| Pre-payment Penalty | enum | Yes, No, or Unknown |
| Are Payments Current | enum | Yes, No, or Unknown |

### Section 21: Buyer's Creditworthiness (Borrower and Co-Borrower)

| Form Field | Type | Notes |
|-----------|------|-------|
| Occupation | text | Per borrower |
| Employer | text | Per borrower |
| Length of Employment | text | Per borrower |
| Monthly Gross Income | currency | Per borrower |
| Other | text | Per borrower |

---

## Signatures (Excluded)

Signature and date fields are handled by e-sign integration and are not captured in the voice/text flow.

| Form Field | Role | Notes |
|------------|------|-------|
| Arranger of Credit signature + date | Arranger (usually listing agent) | Page 3 |
| Arranger firm name, address, phone | Arranger identification | Page 3 |
| Buyer 1 signature + date | Buyer acknowledgement | Page 3 |
| Buyer 2 signature + date | Buyer acknowledgement | Page 3 |
| Seller 1 signature + date | Seller acknowledgement | Page 3 |
| Seller 2 signature + date | Seller acknowledgement | Page 3 |
| Buyer initials (Pages 1, 4) | Per-page acknowledgement | Pages 1, 4 |
| Seller initials (Pages 1, 4) | Per-page acknowledgement | Pages 1, 4 |

**Total excluded:** All signature, date, and initials fields (handled by e-sign)

---

## Summary

| Metric | Value |
|--------|-------|
| **VoicePilot CSV Fields** | 39 |
| **Agreement Reference Fields** | 7 |
| **Core Loan Terms Fields** | 6 |
| **Loan Application / Credit Fields** | 4 (2 timeline + 2 document type) |
| **Optional Section Fields** | 22 (Sections 4-14) |
| **Conditional Dependencies** | 4 (otherPaymentFrequency, otherCreditDocumentDescription, otherAmortizationType, counterOfferNumber/otherAgreementDescription) |
| **Form Sections NOT in CSV** | 9 (Sections 15-23) |
| **Signature Fields (excluded)** | All signatures, dates, initials |
| **Pre-printed Disclosures** | Page 4 Dodd-Frank (no data entry) |
