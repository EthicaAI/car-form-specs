# MU-PA -- Field Inventory

**C.A.R. Form MU-PA, 6/22 (3 pages)**

All fields extracted for VoicePilot automation. Signature/date-of-signature fields are excluded (handled by forms vendor).

---

## Paragraph 1: Description of Mixed Use Property

| FieldID | DataType | Question | Depends On |
|---------|----------|----------|------------|
| `mu-pa.1.residentialUnits` | text | Enter the number of Residential Units | -- |
| `mu-pa.1.commercialUnits` | text | Enter the number of Commercial Units | -- |
| `mu-pa.1.descriptionCommercialUnits` | text | Describe the Commercial Units/Space | -- |

---

## Paragraph 2: Possession of Commercial Units

| FieldID | DataType | Question | Depends On |
|---------|----------|----------|------------|
| `mu-pa.2A.tenantRightsNotice` | yes_no | Are tenant occupied commercial units to be delivered subject to tenant rights upon notice of recordation on Close Of Escrow? | -- |
| `mu-pa.2B.deliverVacantNotice` | yes_no | Are currently occupied Commercial Unit(s) to be delivered vacant upon notice of recordation on Close Of Escrow? | -- |
| `mu-pa.2C.deliverVacantRecord` | yes_no | Are vacant Commercial Units to be delivered vacant upon recordation on Close Of Escrow? | -- |
| `mu-pa.2D.sellerOccupiedDelivery` | enum_single | Select timing for Seller occupied units to be delivered | -- |

### Enum Values

**mu-pa.2D.sellerOccupiedDelivery** (Seller-Occupied Delivery Timing):
- Close Of Escrow, upon notice of recordation
- 6pm on Close Of Escrow
- Custom time (AM/PM)
- Subject to attached lease agreement

---

## Paragraph 3: Additional Financing Terms

| FieldID | DataType | Question | Depends On |
|---------|----------|----------|------------|
| `mu-pa.3A.financingType` | enum_single | Select the financing type | -- |
| `mu-pa.3A.otherFinancing` | text | Specify Other financing type | `mu-pa.3A.financingType` = Other |

### Enum Values

**mu-pa.3A.financingType** (Financing Type):
- Assumed Financing
- Subject To Financing
- Other

---

## Paragraph 4: Items Included

| FieldID | DataType | Question | Depends On |
|---------|----------|----------|------------|
| `mu-pa.4A.itemsIncluded` | text | Specify items included related to the Commercial Units | -- |
| `mu-pa.4B.itemsExcluded` | text | Specify items excluded related to the Commercial Units | -- |
| `mu-pa.4C.inventoryDeliveryTime` | text | Specify time for delivery of complete inventory of all personal property | -- |

### Informational Paragraphs (Not Data Entry)

- **4D:** Seller delivers title to personal property by Bill of Sale, free of liens and encumbrances.
- **4E:** Buyer executes UCC-1 Financing Statement as additional security for any seller note.

---

## Paragraph 5: Additional Allocation of Costs

| FieldID | DataType | Question | Depends On |
|---------|----------|----------|------------|
| `mu-pa.5A.phaseOneSurveyResponsibility` | enum_single | Who shall pay for a phase one environmental survey? | -- |
| `mu-pa.5A.phaseOneSurveyProvider` | text | Specify who will prepare the phase one environmental survey | -- |
| `mu-pa.5B.safetyInstallations` | enum_single | Who shall pay for the installation of safety features? | -- |

### Enum Values

**mu-pa.5A.phaseOneSurveyResponsibility** (Phase One Survey -- Responsible Party):
- Buyer
- Seller

**mu-pa.5B.safetyInstallations** (Safety Installations -- Responsible Party):
- Buyer
- Seller

---

## Paragraph 6: Additional Disclosures

| FieldID | DataType | Question | Depends On |
|---------|----------|----------|------------|
| `mu-pa.6A.noncompliantPlumbing` | text | Disclose if the property includes any noncompliant plumbing fixtures | -- |

### PDF-Only Disclosure Obligations (Not Separate VoicePilot Fields)

The following are seller disclosure obligations defined in the form. They are fulfilled via attached documents (surveys, permits, engineering reports) rather than individual data-entry fields:

- **6B:** Surveys, plans, specifications, and engineering documents.
- **6C:** Permits, approvals, certificates of occupancy, conditional use permits, development plans, licenses.
- **6D:** Known structural additions, alterations, repairs, or replacements of significant components.
- **6E:** Governmental compliance -- unpermitted improvements and violation notices.
- **6F:** Violation notices filed or issued against the property.

---

## Paragraph 7: Commercial Tenancy Related Disclosures

| FieldID | DataType | Question | Depends On |
|---------|----------|----------|------------|
| `mu-pa.7A.rentalAgreements` | text | Disclose all current leases, rental agreements, service contracts, and other agreements | -- |
| `mu-pa.7B.incomeExpenseStatement` | text | Provide the statement of income and expenses for the preceding 12 months | -- |
| `mu-pa.7C.tenantEstoppelCertificates` | text | Disclose Tenant Estoppel Certificates | -- |

### PDF-Only Paragraphs (Not Separate VoicePilot Fields)

- **7D:** Seller representations regarding tenant litigation, liens, bankruptcy, rebates, and document accuracy. These are pre-printed legal representations, not data-entry fields.

---

## Paragraphs 8-11: Escrow Changes, Security Deposits, Environmental, ADA

These paragraphs are informational/advisory and do not have associated VoicePilot fields:

- **Paragraph 8:** Changes During Escrow -- 7-day notice / 5-day objection workflow. Enforced procedurally, not via form fields.
- **Paragraph 9:** Security Deposits -- Transfer at COE per Civil Code. No user input needed.
- **Paragraph 10:** Environmental Hazard Consultation -- Advisory only. Recommends professional consultation.
- **Paragraph 11:** Americans With Disabilities Act -- Advisory only. Recommends professional consultation.

---

## Excluded Fields (Signature / Forms Vendor)

The following fields appear on the PDF but are excluded from VoicePilot automation. They are handled by the forms vendor integration at signing time.

| PDF Location | Field | Reason Excluded |
|-------------|-------|-----------------|
| Page 1 | Buyer's Initials | Signature |
| Page 1 | Seller's Initials | Signature |
| Page 2 | Buyer's Initials | Signature |
| Page 2 | Seller's Initials | Signature |
| Page 3 | Buyer 1 Signature + Date | Signature |
| Page 3 | Buyer 2 Signature + Date | Signature |
| Page 3 | Seller 1 Signature + Date | Signature |
| Page 3 | Seller 2 Signature + Date | Signature |

---

## Field Summary

| Category | Count |
|----------|-------|
| Mapped (VoicePilot) | 20 |
| Excluded (Signature/Initials) | 8 |
| Informational Paragraphs (no data entry) | 5 (3B, 4D, 4E, 10, 11) |
| Disclosure Obligations (document-based) | 5 (6B-6F) |
| Advisory/Procedural Paragraphs | 3 (8, 9, 7D) |
| **Total PDF Fields** | **20 VoicePilot + 8 signature** |
