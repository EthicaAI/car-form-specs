# Complete PA-PA Field Reference

This document lists all fields in the Probate Agreement Purchase Addendum (PA-PA) as defined in the FreeTC schema.

**Source Document:** C.A.R. Form PA-PA, Revised 7/24 (2 pages)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Document Identification](#document-identification)
- [Agreement Identification](#agreement-identification)
- [Type of Probate](#type-of-probate)
- [Court Confirmation](#court-confirmation)
- [When Court Confirmation is Required](#when-court-confirmation-is-required)
- [Vesting](#vesting)
- [Dispute Resolution](#dispute-resolution)
- [Other Terms](#other-terms)
- [Timestamps](#timestamps)

---

## Document Identification

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | Always 'pa_pa' for Probate Agreement Purchase Addendum |
| `session_id` | string | Voice/text session tracking |

---

## Agreement Identification

Fields from the form header (Paragraph 0) identifying the agreement being modified.

| Field | Type | VoicePilot Field ID | Description |
|-------|------|---------------------|-------------|
| `agreement_type` | text | `pa_pa.0.agreementType` | Type of agreement (Purchase Agreement or Other) |
| `date_of_agreement` | date | `pa_pa.0.dateOfAgreement` | Date of the agreement being modified |
| `property_description` | text | `pa_pa.0.propertyDescription` | Property description/address |
| `seller_name` | text | `pa_pa.0.sellerName` | Seller's name |
| `buyer_name` | text | `pa_pa.0.buyerName` | Buyer's name |

---

## Type of Probate

Fields from Paragraph 1 classifying the type of probate.

| Field | Type | VoicePilot Field ID | Description |
|-------|------|---------------------|-------------|
| `probate_type` | enum_single | `pa_pa.1.probateType` | Type of probate (decedent's estate, conservatorship, guardianship, receivership, other) |
| `other_probate_type` | text | `pa_pa.1.otherProbateType` | Specification of other probate type (conditional on probate_type = Other) |

**Enum values for `probate_type`:**
- `decedents_estate` -- Probate decedent's estate (Paragraph 3A applies unless 3B checked)
- `conservatorship` -- Conservatorship (court confirmation required per 3B)
- `guardianship` -- Guardianship (court confirmation required per 3B)
- `receivership` -- Receivership (court confirmation required per 3B)
- `other` -- Other type (requires `other_probate_type` text)

**Conditional logic:**
- If `probate_type` = `decedents_estate`, court confirmation may be undetermined (3A) or required (3B)
- If `probate_type` = `conservatorship`, `guardianship`, or `receivership`, court confirmation is always required (3B)
- If `probate_type` = `other`, `other_probate_type` text field is enabled

---

## Court Confirmation

Fields from Paragraph 3 governing court confirmation requirements.

| Field | Type | VoicePilot Field ID | Description |
|-------|------|---------------------|-------------|
| `court_confirmation` | enum_single | `pa_pa.3.courtConfirmation` | Court confirmation status (Undetermined / Required) |
| `buyer_cancel_days` | integer_days | `pa_pa.3.buyerCancelDays` | Days after which Buyer may cancel if confirmation becomes required (conditional on court_confirmation = Undetermined) |
| `confirmation_hearing_days` | integer_days | `pa_pa.3.confirmationHearingDays` | Court confirmation hearing date within N days after Acceptance (conditional on court_confirmation = Required). Default: 60 days. |

**Enum values for `court_confirmation`:**
- `undetermined` -- Court Confirmation Undetermined at time of offer (Paragraph 3A)
- `required` -- Court Confirmation Required (Paragraph 3B)

**Conditional logic:**
- If `court_confirmation` = `undetermined`, `buyer_cancel_days` is enabled (3 days default per form)
- If `court_confirmation` = `required`, `confirmation_hearing_days` is enabled (60 days default per form)
- Both paths include obtaining hearing date within 60 (or custom) days as a contingency

---

## When Court Confirmation is Required

Fields from Paragraph 4 governing the confirmation hearing process.

| Field | Type | VoicePilot Field ID | Description |
|-------|------|---------------------|-------------|
| `hearing_notification_days` | integer_days | `pa_pa.4.hearingNotificationDays` | Days prior to hearing that Seller must notify Buyer of date/time/location. Default: 15 days. |
| `escrow_close_days` | integer_days | `pa_pa.4.escrowCloseDays` | Days after receipt of Order Confirming Sale that escrow shall close. Default: 10 days. |

---

## Vesting

Fields from Paragraph 5 governing how Buyer takes title.

| Field | Type | VoicePilot Field ID | Description |
|-------|------|---------------------|-------------|
| `vesting_title` | text | `pa_pa.5.vestingTitle` | How Buyer intends to take title |
| `vesting_designation_days` | integer_days | `pa_pa.5.vestingDesignationDays` | Days after Acceptance to designate how title is to be taken. Default: 10 days. |

---

## Dispute Resolution

Fields from Paragraph 6.

| Field | Type | VoicePilot Field ID | Description |
|-------|------|---------------------|-------------|
| `modification_intent` | boolean | `pa_pa.6.modificationIntent` | Whether parties are attempting to modify the Agreement to include Liquidated Damages, Mediation, or Arbitration (despite probate court jurisdiction) |

**Note:** By default, Liquidated Damages, Mediation, and Arbitration paragraphs are **deleted** from the Agreement when the PA-PA is attached. This field tracks whether the parties are attempting to override that default -- if so, they are advised to consult a qualified California probate attorney.

---

## Other Terms

| Field | Type | VoicePilot Field ID | Description |
|-------|------|---------------------|-------------|
| `other_terms` | text | `pa_pa.7.otherTerms` | Additional terms agreed upon by Buyer and Seller |

---

## Timestamps

| Field | Type | Description |
|-------|------|-------------|
| `created_at` | datetime | Record creation time |
| `updated_at` | datetime | Last modification time |

---

## Signature Fields (Excluded -- Handled by E-Sign)

### Party Signatures (Page 2, Top)

| Form Location | Signer | Field Type |
|---------------|--------|------------|
| Page 2, top | Buyer 1 signature | Signature |
| Page 2, top | Buyer 1 date | Date |
| Page 2, top | Buyer 2 signature | Signature |
| Page 2, top | Buyer 2 date | Date |
| Page 2, top | Seller 1 signature | Signature |
| Page 2, top | Seller 1 date | Date |
| Page 2, top | Seller 2 signature | Signature |
| Page 2, top | Seller 2 date | Date |

### Real Estate Broker Signatures (Page 2, Bottom)

| Form Location | Signer | Field Type |
|---------------|--------|------------|
| Page 2, bottom | Buyer's Broker signature | Signature |
| Page 2, bottom | Buyer's Broker date | Date |
| Page 2, bottom | Seller's Broker signature | Signature |
| Page 2, bottom | Seller's Broker date | Date |

**Total signature fields:** 12 (6 signatures + 6 dates)

---

## VoicePilot CSV Field Mapping

The following fields from the VoicePilot conversation flow map to schema fields:

| VoicePilot Field ID | VoicePilot Question | Schema Field |
|---------------------|---------------------|--------------|
| `pa_pa.0.agreementType` | Specify the type of agreement the addendum is part of (Purchase Agreement or Other). | `agreement_type` |
| `pa_pa.0.dateOfAgreement` | Enter the date of the agreement. | `date_of_agreement` |
| `pa_pa.0.propertyDescription` | Describe the property in question. | `property_description` |
| `pa_pa.0.sellerName` | Enter the Seller's name. | `seller_name` |
| `pa_pa.0.buyerName` | Enter the Buyer's name. | `buyer_name` |
| `pa_pa.1.probateType` | Select the type of probate. | `probate_type` |
| `pa_pa.1.otherProbateType` | Specify other type of probate if selected. | `other_probate_type` |
| `pa_pa.3.courtConfirmation` | Select if court confirmation is required. | `court_confirmation` |
| `pa_pa.3.buyerCancelDays` | Enter the number of days after which Buyer may cancel the Agreement. | `buyer_cancel_days` |
| `pa_pa.3.confirmationHearingDays` | Enter the court confirmation hearing date within how many days after Acceptance. | `confirmation_hearing_days` |
| `pa_pa.4.hearingNotificationDays` | Notice of court confirmation hearing date in how many days prior to hearing. | `hearing_notification_days` |
| `pa_pa.4.escrowCloseDays` | Enter days escrow shall close after receipt of Order Confirming Sale. | `escrow_close_days` |
| `pa_pa.5.vestingTitle` | Enter how Buyer intends to take title. | `vesting_title` |
| `pa_pa.5.vestingDesignationDays` | Enter days after Acceptance to designate how title is to be taken. | `vesting_designation_days` |
| `pa_pa.6.modificationIntent` | Are the Parties attempting to modify the Agreement to include Liquidated Damages, Mediation, or Arbitration? | `modification_intent` |
| `pa_pa.7.otherTerms` | Specify any other terms agreed upon by Buyer and Seller. | `other_terms` |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total PA-PA Data Fields** | 17 data fields |
| **Document ID Fields** | 3 |
| **Agreement ID Fields** | 5 |
| **Probate Type Fields** | 2 |
| **Court Confirmation Fields** | 3 |
| **Hearing/Escrow Fields** | 2 |
| **Vesting Fields** | 2 |
| **Dispute Resolution Fields** | 1 |
| **Other Terms Fields** | 1 |
| **Timestamp Fields** | 2 |
| **Signature Fields (excluded)** | 12 (handled by e-sign integration) |
| **Ancillary Forms Referenced** | PA, RPA |
