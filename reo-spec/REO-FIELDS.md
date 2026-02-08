# Complete REO Field Reference

This document lists all fields in the REO Advisory form as defined for the FreeTC schema.

**Source:** C.A.R. Form REO, Revised 12/23 (2 pages)
**VoicePilot CSV:** `_queue/voicepilot-fields/REO.csv` (21 rows)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Seller Compliance Obligations (Paragraph 1)](#seller-compliance-obligations-paragraph-1)
- [Seller Exemptions (Paragraph 2)](#seller-exemptions-paragraph-2)
- [REO-Specific Obligations (Paragraph 3)](#reo-specific-obligations-paragraph-3)
- [Broker Obligations (Paragraph 4)](#broker-obligations-paragraph-4)

---

## Seller Compliance Obligations (Paragraph 1)

These fields confirm the seller's compliance with statutory obligations that remain in force even for REO sales.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| Hazard Zones Disclosure | `reo.p1.hazardZonesDisclosure` | yes_no | Seller confirms compliance with statutory obligations to disclose earthquake fault zones, seismic hazard zones, fire zones, flood hazard areas |
| Smoke Detectors Compliance | `reo.p1.smokeDetectorsCompliance` | yes_no | Written statement confirming smoke detectors compliance provided to Buyer |
| Smoke Detectors Cost | `reo.p1.smokeDetectorsCostResponsibility` | enum_single | Who pays for smoke detector compliance: Buyer or Seller |
| Water Heaters Compliance | `reo.p1.waterHeatersCompliance` | yes_no | Written statement confirming water heaters are properly anchored/braced/strapped |
| Water Heaters Cost | `reo.p1.waterHeatersCostResponsibility` | enum_single | Who pays for water heater compliance: Buyer or Seller |
| Lead Paint Disclosure | `reo.p1.leadPaintDisclosure` | yes_no | Seller disclosed known lead-based paint and hazards (pre-1978 properties) |
| Carbon Monoxide Devices | `reo.p1.carbonMonoxideDevicesCompliance` | yes_no | Confirmation that carbon monoxide devices are compliant |
| Water Conserving Fixtures | `reo.p1.waterConservingFixturesDisclosure` | yes_no | Seller disclosed whether property has non-compliant water conserving plumbing fixtures |
| FIRPTA Withholding | `reo.p1.firptaWithholdingInfo` | yes_no | Seller provided withholding obligation information under FIRPTA |
| Megan's Law Disclosure | `reo.p1.megansLawDisclosure` | yes_no | Megan's Law Database disclosure included in the sale |
| Pipeline Notice | `reo.p1.pipelineNoticeDisclosure` | yes_no | Notice Regarding Gas And Hazardous Liquid Transmission Pipelines provided |

---

## Seller Exemptions (Paragraph 2)

These fields confirm the seller's exempt status from certain disclosure requirements.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| TDS/NHD Exemption | `reo.p2.disclosureStatementsExemption` | yes_no | Seller exempt from providing Real Estate Transfer Disclosure Statement and NHD |
| Other Exemptions | `reo.p2.otherExemptions` | yes_no | Seller exempt from Mello-Roos, Improvement Bond Act, Supplemental Property Tax, Private Transfer Fee notices, and earthquake safety guides |
| ESD Obligation | `reo.p2.exemptSellerDisclosures` | yes_no | Even exempt sellers are obligated to make statutory/contractual disclosures using C.A.R. Form ESD |

---

## REO-Specific Obligations (Paragraph 3)

These fields address obligations unique to REO property transactions.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| Title/Escrow Selection | `reo.p3.titleAndEscrowSelection` | yes_no | Buyer informed of right to independently select title and escrow service |
| Local Law Compliance | `reo.p3.localLawCompliance` | yes_no | Compliance with local laws regarding real property transfer requirements |
| Seller Document Conflicts | `reo.p3.sellerPreparedDocumentsConflict` | yes_no | Buyer advised to seek legal counsel regarding discrepancies in seller-prepared documents |
| Tenant Rights | `reo.p3.rentalPropertyTenantRights` | yes_no | Tenant has rights under rent control laws after foreclosure |

---

## Broker Obligations (Paragraph 4)

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| Broker Inspection | `reo.p4.brokerInspectionObligation` | yes_no | Broker obligated to conduct reasonably competent visual inspection of accessible areas |
| Agency Disclosure | `reo.p4.agencyDisclosureObligation` | yes_no | Broker obligated to provide agency relationship disclosure and confirmation forms |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total Data Fields** | 21 |
| **Paragraph 1 (Seller Compliance)** | 11 |
| **Paragraph 2 (Seller Exemptions)** | 3 |
| **Paragraph 3 (REO Obligations)** | 4 |
| **Paragraph 4 (Broker Obligations)** | 2 |
| **Property Address** | 1 (in form header, not in CSV -- inherited from transaction) |
| **Signature Fields (excluded)** | 8 (2 buyer + 2 seller signatures + 4 dates) |
| **Ancillary Forms Referenced** | TDS, NHD, ESD, AVID, WCMD |
| **Cost Allocation Fields** | 2 (smoke detectors, water heaters) |
