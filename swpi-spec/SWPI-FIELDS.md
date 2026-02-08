# Complete SWPI Field Reference

This document lists all fields in the Septic/Well/Monument/Propane Allocation of Cost Addendum (SWPI) as defined in the FreeTC schema, organized from the CSV field inventory.

**Source:** `docs/form-specs/_queue/voicepilot-fields/SWPI.csv` (24 fields)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Reference](#agreement-reference)
- [Property and Parties](#property-and-parties)
- [Septic Inspection and Allocation of Cost](#septic-inspection-and-allocation-of-cost)
- [Well Inspection and Allocation of Cost](#well-inspection-and-allocation-of-cost)
- [Property Monument, Corners and Boundaries](#property-monument-corners-and-boundaries)
- [Propane](#propane)
- [Status and Tracking](#status-and-tracking)

---

## Agreement Reference

Fields linking the SWPI to its parent purchase agreement.

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | Always 'swpi' for Septic/Well/Monument/Propane Allocation of Cost Addendum |
| `parent_id` | uuid | Links to the parent RPA or other purchase agreement |
| `session_id` | string | Voice/text session tracking |
| `agreement_date` | date | Date of the parent Agreement |

---

## Property and Parties

Inherited from the parent purchase agreement.

| Field | Type | Description |
|-------|------|-------------|
| `property_address` | string | Property street address |
| `buyers` | array | Array of buyer objects -- name, email, phone |
| `sellers` | array | Array of seller names |

---

## Septic Inspection and Allocation of Cost

Section 1: Cost allocation for all septic system inspection, location, pumping, certification, excavation, and related services.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| `swpi_septic_inspected_by` | `swpi.1.septicInspectedBy` | enum_single | Who pays for septic system inspection and report: 'Buyer' or 'Seller' |
| `swpi_septic_location_access` | `swpi.1.septicLocationAccess` | enum_single | Who pays for locating, accessing, and identifying septic system or tank only: 'Buyer' or 'Seller' |
| `swpi_septic_pumping` | `swpi.1.septicPumping` | enum_single | Who pays for septic tank pump and dump fees: 'Buyer' or 'Seller' |
| `swpi_septic_certification_by` | `swpi.1.septicCertificationBy` | enum_single | Who pays for certification by a qualified septic professional or City/County: 'Buyer' or 'Seller' |
| `swpi_city_county` | `swpi.1.cityCounty` | text | City/County name for septic certification (required when septicCertificationBy specifies City/County option) |
| `swpi_septic_excavation` | `swpi.1.septicExcavation` | enum_single | Who pays for excavation: 'Buyer' or 'Seller' |
| `swpi_alternative_septic_system` | `swpi.1.alternativeSepticSystem` | yes_no | Whether the property has an alternative septic system. When checked, Seller discloses servicer name, service frequency, and annual cost |
| `swpi_septic_other` | `swpi.1.septicOther` | enum_single | Who pays for other septic costs: 'Buyer' or 'Seller' (with text description on the form) |

**Notes:**
- All buyer/seller fields are mutually exclusive selections (one must be chosen per item)
- Section 1D includes a note that not all cities/counties require certification, and requirements vary
- Section 1D includes an escalation clause: if additional costs are needed for septic repair/compliance, further written agreement is required. If agreement is not reached within contingency removal timelines, either party may cancel
- Section 1F (alternative septic) triggers Seller disclosure obligations but is not a cost allocation field itself

---

## Well Inspection and Allocation of Cost

Section 2: Cost allocation for well inspection, water testing, and related services.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| `swpi_government_report` | `swpi.2.governmentReport` | text | Name of local government agency for the State of California Well Completion Report |
| `swpi_water_productivity` | `swpi.2.waterProductivity` | enum_single | Who pays for water productivity (GPM) testing: 'Buyer' or 'Seller' |
| `swpi_water_productivity_provider` | `swpi.2.waterProductivityProvider` | text | Name of provider for water productivity testing |
| `swpi_bacterial_testing` | `swpi.2.bacterialTesting` | enum_single | Who pays for bacterial contaminant testing (fecal material, e-coli): 'Buyer' or 'Seller' |
| `swpi_bacterial_testing_provider` | `swpi.2.bacterialTestingProvider` | text | Name of provider for bacterial testing |
| `swpi_chemical_radiological_testing` | `swpi.2.chemicalRadiologicalTesting` | enum_single | Who pays for chemical/radiological contaminant testing: 'Buyer' or 'Seller' |
| `swpi_chemical_radiological_testing_provider` | `swpi.2.chemicalRadiologicalTestingProvider` | text | Name of provider for chemical/radiological testing |
| `swpi_specific_contaminants` | `swpi.2.specificContaminants` | text | Specific contaminants to be tested (e.g., arsenic, nitrates, radon) |
| `swpi_well_other` | `swpi.2.wellOther` | enum_single | Who pays for other well costs: 'Buyer' or 'Seller' |

**Notes:**
- Section 2A (Government Report) is a Seller obligation -- Seller provides the report if in possession and authorizes the agency to release to Buyer. The text field captures the agency name
- Section 2E includes an escalation clause: if additional costs are needed for well repair/compliance, further written agreement is required. If agreement is not reached within contingency removal timelines, either party may cancel
- Provider text fields are associated with their respective cost allocation fields

---

## Property Monument, Corners and Boundaries

Section 3: Cost allocation for licensed land surveyor services.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| `swpi_surveyor_services` | `swpi.3.surveyorServices` | enum_single | Who pays for services of a licensed land surveyor: 'Buyer' or 'Seller' |
| `swpi_surveyor_services_include` | `swpi.3.surveyorServicesInclude` | text | Scope of surveyor services: locating/identifying property monuments, property corners, property boundaries (text/multi-select) |
| `swpi_monument_other` | `swpi.3.monumentOther` | enum_single | Who pays for other property monument costs: 'Buyer' or 'Seller' |

**Notes:**
- The form acknowledges that only a licensed surveyor can legally mark property monuments, corners, and boundaries
- `swpi_surveyor_services_include` captures which items the surveyor will locate/identify (monuments, corners, boundaries, and/or other)

---

## Propane

Section 4: Propane tank ownership, remaining fuel allocation, and related costs.

| Field | CSV FieldID | Type | Description |
|-------|-------------|------|-------------|
| `swpi_tank_ownership` | `swpi.4.tankOwnership` | enum_single | Propane tank status: 'Leased' or 'Owned' |
| `swpi_remaining_propane_cost` | `swpi.4.remainingPropaneCost` | enum_single | Remaining propane allocation: conveys at no cost to Buyer, or Buyer reimburses Seller (measured no earlier than 5 days before COE) |
| `swpi_propane_other` | `swpi.4.propaneOther` | text | Other propane-related costs (free text) |

**Notes:**
- Section 4A determines whether the tank is leased (lessee obligations transfer) or owned (conveys with property)
- Section 4B (Seller disclosure of propane service provider) is a standing obligation -- no fillable field needed
- Section 4C is a mutually exclusive election: no-cost conveyance vs. reimbursement
- Section 4D is a free text field (not a buyer/seller allocation enum like the others)

---

## Status and Tracking

Inherited from the unified offer document schema.

| Field | Type | Description |
|-------|------|-------------|
| `status` | enum | 'draft', 'pending', 'accepted', 'rejected', 'expired' |
| `created_at` | datetime | Record creation time |
| `updated_at` | datetime | Last modification time |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total CSV Fields** | 24 |
| **Fields in Schema** | 24 (100%) |
| **New Fields Added** | 18 (SWPI-specific) |
| **Pre-existing Fields Reused** | 6 (from header / offerDocumentSchema) |
| **Signature Fields (excluded)** | 4 (Buyer x2, Seller x2 -- handled by e-sign) |
| **Informational Sub-sections** | 2 (1D certification note, 4B provider disclosure) |

### Fields Added in This Spec (18 new schema fields)

| Field | Type | Section |
|-------|------|---------|
| `swpi_septic_inspected_by` | enum_single | 1A |
| `swpi_septic_location_access` | enum_single | 1B |
| `swpi_septic_pumping` | enum_single | 1C |
| `swpi_septic_certification_by` | enum_single | 1D |
| `swpi_city_county` | text | 1D |
| `swpi_septic_excavation` | enum_single | 1E |
| `swpi_alternative_septic_system` | yes_no | 1F |
| `swpi_septic_other` | enum_single | 1G |
| `swpi_government_report` | text | 2A |
| `swpi_water_productivity` | enum_single | 2B |
| `swpi_water_productivity_provider` | text | 2B |
| `swpi_bacterial_testing` | enum_single | 2C |
| `swpi_bacterial_testing_provider` | text | 2C |
| `swpi_chemical_radiological_testing` | enum_single | 2D |
| `swpi_chemical_radiological_testing_provider` | text | 2D |
| `swpi_specific_contaminants` | text | 2D |
| `swpi_well_other` | enum_single | 2E |
| `swpi_surveyor_services` | enum_single | 3A |
| `swpi_surveyor_services_include` | text | 3A |
| `swpi_monument_other` | enum_single | 3B |
| `swpi_tank_ownership` | enum_single | 4A |
| `swpi_remaining_propane_cost` | enum_single | 4C |
| `swpi_propane_other` | text | 4D |

**Note:** All buyer/seller cost allocation fields use the same enum_single pattern with values 'Buyer' or 'Seller'. This consistent structure makes the SWPI a good candidate for a repeating "who pays" form pattern in the voice/text conversation flow.
