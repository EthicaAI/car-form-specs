# ASA - Field Inventory

**C.A.R. Form ASA, Revised 6/25**

All fields extracted for VoicePilot automation. Signature/date-of-signature fields are excluded (handled by forms vendor).

---

## Paragraph 1: Additional Signatories

| FieldID | DataType | Question | Depends On |
|---------|----------|----------|------------|
| `asa.p1.formsDate` | date | Enter the date of the form(s) being signed | -- |
| `asa.p1.propertyDescription` | text | Enter the description of the property | -- |
| `asa.p1.partyType1` | enum_single | Select the role of the first party in the transaction | -- |
| `asa.p1.partyType2` | enum_single | Select the role of the second party in the transaction | -- |

### Enum Values

**asa.p1.partyType1** (Party 1 Role):
- Buyer
- Seller
- Housing Provider
- Tenant
- Other

**asa.p1.partyType2** (Party 2 Role):
- Buyer
- Seller
- Housing Provider
- Tenant
- Broker
- Other

---

## Paragraph 2: Forms Being Signed

| FieldID | DataType | Question | Depends On |
|---------|----------|----------|------------|
| `asa.p2.purchaseForms` | enum_multi | Select all purchase forms being signed | -- |
| `asa.p2.listingForms` | enum_multi | Select all listing forms being signed | -- |
| `asa.p2.buyerRepresentationForms` | enum_multi | Select all buyer representation forms being signed | -- |
| `asa.p2.rentalForms` | enum_multi | Select all rental forms being signed | -- |
| `asa.p2.disclosureForms` | enum_multi | Select all disclosure forms being signed | -- |
| `asa.p2.otherForms` | text | Enter any other forms being signed | -- |

### Enum Values

**asa.p2.purchaseForms** (Purchase Bundle):
- Purchase Agreement
- Disclosure Regarding Real Estate Agency Relationship
- Possible Representation of More than One Buyer and Seller - Disclosure and Consent
- Buyer's Investigation Advisory (or Buyer Vacant Land Additional Inspection Advisory)
- Fair Housing and Discrimination Advisory
- Buyer Homeowners' Insurance Advisory
- Wire Fraud and Electronic Funds Transfer Advisory
- California Consumer Privacy Act Advisory, Disclosure and Notice
- Liquidated Damages and Arbitration Additional Signature Addendum (LDAA) attached

**asa.p2.listingForms** (Listing Bundle):
- Listing Agreement
- Disclosure Regarding Real Estate Agency Relationship
- Multiple Listing Service Addendum
- Broker Compensation Advisory
- Possible Representation of More than One Buyer or Seller - Disclosure and Consent
- California Consumer Privacy Act Advisory, Disclosure and Notice
- Fair Housing and Discrimination Advisory (if applicable)
- Seller's Advisory (or Seller Vacant Land Advisory) (if applicable)

**asa.p2.buyerRepresentationForms** (Buyer Representation Bundle):
- Buyer Representation and Broker Compensation Agreement
- Disclosure Regarding Real Estate Agency Relationship
- Buyer's Investigation Advisory
- Broker Compensation Advisory
- Possible Representation of More than One Buyer or Seller - Disclosure and Consent
- California Consumer Privacy Act Advisory, Disclosure and Notice

**asa.p2.rentalForms** (Rental Bundle):
- Residential Lease or Month-to-Month Rental Agreement
- Bed Bug Disclosure
- Tenant Flood Hazard Disclosure
- Rent Cap and Just Cause Addendum
- Offer of Tenant Positive Rental Payment Reporting
- Fair Housing and Discrimination Advisory

**asa.p2.disclosureForms** (Disclosure):
- Transfer Disclosure Statement
- Seller Property Questionnaire

---

## Paragraph 3: Acknowledgment & Signatures

| FieldID | DataType | Question | Depends On |
|---------|----------|----------|------------|
| `asa.p3.acknowledgeLiquidatedDamages` | yes_no | Is the Liquidated Damages and Arbitration Additional Signature Addendum attached? | -- |
| `asa.p3.newSigner1Role` | enum_single | Select the role of additional signer 1 | -- |
| `asa.p3.newSigner1Title` | text | Enter the title of additional signer 1, if applicable | -- |
| `asa.p3.newSigner2Role` | enum_single | Select the role of additional signer 2 | -- |
| `asa.p3.newSigner2Title` | text | Enter the title of additional signer 2, if applicable | -- |
| `asa.p3.newSigner3Role` | enum_single | Select the role of additional signer 3 | -- |
| `asa.p3.newSigner3Title` | text | Enter the title of additional signer 3, if applicable | -- |
| `asa.p3.newSigner4Role` | enum_single | Select the role of additional signer 4 | -- |
| `asa.p3.newSigner4Title` | text | Enter the title of additional signer 4, if applicable | -- |

### Enum Values

**asa.p3.newSigner[1-4]Role** (Additional Signer Role -- same for all four):
- Buyer
- Seller
- Tenant
- Housing Provider
- Other

### Excluded Fields (Signature / Forms Vendor)

The following fields appear on the PDF but are excluded from VoicePilot automation. They are handled by the forms vendor integration at signing time.

| PDF Location | Field | Reason Excluded |
|-------------|-------|-----------------|
| Para 3, Signer A | Signature (By:) | Signature |
| Para 3, Signer A | Printed Name | Signature metadata |
| Para 3, Signer A | Date | Signature metadata |
| Para 3, Signer B | Signature (By:) | Signature |
| Para 3, Signer B | Printed Name | Signature metadata |
| Para 3, Signer B | Date | Signature metadata |
| Para 3, Signer C | Signature (By:) | Signature |
| Para 3, Signer C | Printed Name | Signature metadata |
| Para 3, Signer C | Date | Signature metadata |
| Para 3, Signer D | Signature (By:) | Signature |
| Para 3, Signer D | Printed Name | Signature metadata |
| Para 3, Signer D | Date | Signature metadata |

---

## Field Summary

| Category | Count |
|----------|-------|
| Mapped (VoicePilot) | 20 |
| Excluded (Signature) | 12 |
| **Total PDF Fields** | **32** |
