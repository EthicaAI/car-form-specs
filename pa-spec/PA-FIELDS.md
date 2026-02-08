# Complete PA Field Reference

This document lists all fields in the Probate Advisory (PA) as defined in the FreeTC schema.

**Source Document:** C.A.R. Form PA, Reviewed 6/25 (2 pages)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Document Identification](#document-identification)
- [Property Information](#property-information)
- [Exemptions](#exemptions)
- [Requirements](#requirements)
- [Other Considerations](#other-considerations)
- [Timestamps](#timestamps)

---

## Document Identification

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | Always 'pa' for Probate Advisory |
| `session_id` | string | Voice/text session tracking |

---

## Property Information

Inherited from the transaction context.

| Field | Type | Description |
|-------|------|-------------|
| `property_address` | address | Property street address |
| `date` | date | Date of form completion |

---

## Exemptions

Fields confirming which disclosure obligations are exempt for this probate sale. These map to the EXEMPTIONS section of the form (Page 1).

| Field | Type | VoicePilot Field ID | Description |
|-------|------|---------------------|-------------|
| `exemptions_tds_nhd_mello_roos` | boolean | `pa.exemptions.tdsNhdMelloRoos` | Seller exempt from TDS, NHD, and Mello-Roos disclosures |
| `exemptions_earthquake_guides` | boolean | `pa.exemptions.earthquakeGuides` | Seller exempt from Earthquake Safety guides |
| `exemptions_smoke_alarm_compliance` | boolean | `pa.exemptions.smokeAlarmCompliance` | Sale is exempt from written statement of smoke alarm compliance |
| `exemptions_exempt_seller_disclosure` | boolean | `pa.exemptions.exemptSellerDisclosure` | Seller required to use Exempt Seller Disclosure (C.A.R. Form ESD) |

---

## Requirements

Fields confirming which disclosure obligations are NOT exempt for this probate sale. These map to the REQUIREMENTS section of the form (Page 1).

| Field | Type | VoicePilot Field ID | Description |
|-------|------|---------------------|-------------|
| `requirements_material_fact_disclosures` | boolean | `pa.requirements.materialFactDisclosures` | Seller NOT exempt from disclosing known material facts |
| `requirements_hazard_zones` | boolean | `pa.requirements.hazardZones` | Seller NOT exempt from hazard zone disclosures |
| `requirements_smoke_alarms` | boolean | `pa.requirements.smokeAlarms` | Sale NOT exempt from smoke alarm requirements |
| `requirements_water_heaters` | boolean | `pa.requirements.waterHeaters` | Sale NOT exempt from water heater anchorage requirements |
| `requirements_lead_based_paint` | boolean | `pa.requirements.leadBasedPaint` | Seller NOT exempt from lead-based paint disclosure |
| `requirements_carbon_monoxide_devices` | boolean | `pa.requirements.carbonMonoxideDevices` | Sale NOT exempt from carbon monoxide device requirements |
| `requirements_megans_law_database_disclosure` | boolean | `pa.requirements.megansLawDatabaseDisclosure` | Sale NOT exempt from Megan's Law database disclosure |
| `requirements_gas_pipeline_notice` | boolean | `pa.requirements.gasPipelineNotice` | Seller required to provide gas/hazardous pipeline notice |
| `requirements_tax_withholding` | boolean | `pa.requirements.taxWithholding` | Sale subject to tax withholding requirements |

---

## Other Considerations

Fields from the OTHER CONSIDERATIONS section (Page 2).

| Field | Type | VoicePilot Field ID | Description |
|-------|------|---------------------|-------------|
| `other_considerations_local_law` | text | `pa.otherConsiderations.localLaw` | Description of local laws imposing obligations on the transfer |
| `other_considerations_death_details` | text | `pa.otherConsiderations.deathDetails` | Buyer concerns about death associated with the property |
| `other_considerations_stock_cooperatives` | boolean | `pa.otherConsiderations.stockCooperatives` | Property is part of a stock cooperative requiring Board/Association approval |
| `other_considerations_court_jurisdiction` | enum | `pa.otherConsiderations.courtJurisdiction` | Court confirmation vs. independent authority (IAEA) |

**Enum values for `other_considerations_court_jurisdiction`:**
- `court_confirmation_required` -- Sale requires court confirmation
- `independent_authority_full` -- Representative has full independent authority under IAEA
- `independent_authority_limited` -- Representative has limited authority under IAEA
- `undetermined` -- Not yet determined at time of form completion

---

## Timestamps

| Field | Type | Description |
|-------|------|-------------|
| `created_at` | datetime | Record creation time |
| `updated_at` | datetime | Last modification time |

---

## Signature Fields (Excluded -- Handled by E-Sign)

| Form Location | Signer | Field Type |
|---------------|--------|------------|
| Page 2, bottom | Buyer 1 signature | Signature |
| Page 2, bottom | Buyer 1 date | Date |
| Page 2, bottom | Buyer 2 signature | Signature |
| Page 2, bottom | Buyer 2 date | Date |
| Page 2, bottom | Seller 1 signature | Signature |
| Page 2, bottom | Seller 1 date | Date |
| Page 2, bottom | Seller 2 signature | Signature |
| Page 2, bottom | Seller 2 date | Date |

**Total signature fields:** 8 (4 signatures + 4 dates)

---

## VoicePilot CSV Field Mapping

The following fields from the VoicePilot conversation flow map to schema fields:

| VoicePilot Field ID | VoicePilot Question | Schema Field |
|---------------------|---------------------|--------------|
| `pa.propertyAddress` | Enter the property address. | `property_address` |
| `pa.date` | Enter the date of form completion. | `date` |
| `pa.exemptions.tdsNhdMelloRoos` | Is the seller exempt from providing TDS, NHD, and Mello-Roos disclosures? | `exemptions_tds_nhd_mello_roos` |
| `pa.exemptions.earthquakeGuides` | Is the seller exempt from providing earthquake safety guides? | `exemptions_earthquake_guides` |
| `pa.exemptions.smokeAlarmCompliance` | Is the seller exempt from providing a smoke alarm written statement of compliance? | `exemptions_smoke_alarm_compliance` |
| `pa.exemptions.exemptSellerDisclosure` | Is the seller required to use an Exempt Seller Disclosure (C.A.R. Form ESD)? | `exemptions_exempt_seller_disclosure` |
| `pa.requirements.materialFactDisclosures` | Is the seller not exempt from disclosing known material facts? | `requirements_material_fact_disclosures` |
| `pa.requirements.hazardZones` | Is the seller not exempt from disclosing hazard zones? | `requirements_hazard_zones` |
| `pa.requirements.smokeAlarms` | Is the seller not exempt from smoke alarm compliance? | `requirements_smoke_alarms` |
| `pa.requirements.waterHeaters` | Is the seller not exempt from water heater anchorage requirements? | `requirements_water_heaters` |
| `pa.requirements.leadBasedPaint` | Is the seller not exempt from lead-based paint disclosure requirements? | `requirements_lead_based_paint` |
| `pa.requirements.carbonMonoxideDevices` | Is the seller not exempt from carbon monoxide device installation? | `requirements_carbon_monoxide_devices` |
| `pa.requirements.megansLawDatabaseDisclosure` | Is the seller not exempt from Megan's Law database disclosure? | `requirements_megans_law_database_disclosure` |
| `pa.requirements.gasPipelineNotice` | Is the seller required to provide notice regarding gas and hazardous liquid transmission pipelines? | `requirements_gas_pipeline_notice` |
| `pa.requirements.taxWithholding` | Is the sale subject to tax withholding requirements? | `requirements_tax_withholding` |
| `pa.otherConsiderations.localLaw` | Describe any local laws that may impose obligations on the transfer of real property. | `other_considerations_local_law` |
| `pa.otherConsiderations.deathDetails` | Describe any buyer concerns about the manner, location, or details of a death associated with the property. | `other_considerations_death_details` |
| `pa.otherConsiderations.stockCooperatives` | Is the property part of a stock cooperative requiring Board or Owner's Association approval? | `other_considerations_stock_cooperatives` |
| `pa.otherConsiderations.courtJurisdiction` | Does the representative have court confirmation/independent authority? | `other_considerations_court_jurisdiction` |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total PA Data Fields** | 20 data fields |
| **Document ID Fields** | 3 |
| **Property Fields** | 2 |
| **Exemption Fields** | 4 |
| **Requirement Fields** | 9 |
| **Other Consideration Fields** | 4 |
| **Timestamp Fields** | 2 |
| **Signature Fields (excluded)** | 8 (handled by e-sign integration) |
| **Ancillary Forms Referenced** | PA-PA, ESD, AVID, WHS |
