# Complete BIA Field Reference

This document lists all fields in the Buyer's Investigation Advisory (BIA).

**Source Document:** C.A.R. Form BIA, Revised 6/25 (2 pages)
**Last Updated:** 2026-02-08

---

## Overview

The BIA is a zero-touch advisory form. It contains **no data-entry fields**. All blank areas on the form are signature and date lines handled by the e-sign integration. The VoicePilot CSV defines advisory confirmation fields used to structure the voice flow.

---

## Signature Fields (Excluded -- Handled by E-Sign)

| Form Location | Signer | Field Type |
|---------------|--------|------------|
| Page 2, top | Buyer 1 signature | Signature |
| Page 2, top | Buyer 1 date | Date |
| Page 2, top | Buyer 2 signature | Signature |
| Page 2, top | Buyer 2 date | Date |

**Total signature fields:** 4 (2 signatures + 2 dates)

---

## VoicePilot Advisory Fields

These fields are defined in the VoicePilot CSV. They are **advisory confirmation fields** used to structure the voice flow. The voice agent walks through each investigation area, summarizes the advisory, and confirms the buyer has been informed.

### Paragraph 1: Importance of Property Investigation

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.investigation.brokerInspection` | 1.0 | yes_no | Is the buyer advised to conduct a broker's inspection? |

### Paragraph 3A: General Condition of Property

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.generalCondition.inspection` | 3.0 | enum_multi | Inspection areas: Foundation; Roof; Plumbing; Heating; Air conditioning; Electrical; Mechanical; Security; Pool/spa; Structural/non-structural components; Fixtures; Built-in appliances; Personal property; Energy efficiency |

### Paragraph 3B: Square Footage, Age, Boundaries

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.squareFootage.verification` | 3.0 | yes_no | Is the buyer advised to verify square footage, room dimensions, lot size, age, and boundaries? |

### Paragraph 3C: Wood Destroying Pests

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.pests.inspection` | 3.0 | yes_no | Is the buyer advised to inspect for wood destroying pests and conditions leading to their presence? |

### Paragraph 3D: Soil Stability

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.soilStability.verification` | 3.0 | yes_no | Is the buyer advised to verify soil stability and drainage adequacy? |

### Paragraph 3E: Water and Utilities; Well Systems; Waste Disposal

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.utilities.verification` | 3.0 | yes_no | Is the buyer advised to verify water utility availability, well system performance, and waste disposal adequacy? |

### Paragraph 3F: Environmental Hazards

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.environmentalHazards.inspection` | 3.0 | enum_multi | Inspection hazards: Asbestos; Lead-based paint; Radon; Methane; Chemical storage; Contaminated soil/water; Hazardous waste; Electromagnetic fields; Mold; Fungus |

### Paragraph 3G: Earthquakes and Flooding

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.earthquakesFlooding.susceptibility` | 3.0 | yes_no | Is the buyer advised to assess the property's susceptibility to earthquakes and flooding? |

### Paragraph 3H: Fire, Hazard, and Other Insurance

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.insurance.availability` | 3.0 | yes_no | Is the buyer advised to explore insurance options considering property location in hazard zones? |

### Paragraph 3I: Building Permits, Zoning, Governmental Requirements

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.governmentalRequirements.verification` | 3.0 | yes_no | Is the buyer advised to verify permits, zoning, governmental limitations, restrictions, postal address? |

### Paragraph 3J: Rental Property Restrictions

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.rentalRestrictions.verification` | 3.0 | yes_no | Is the buyer advised to verify state/county/city rental property restrictions, including security system compliance? |

### Paragraph 3K: Security and Safety

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.securitySafety.check` | 3.0 | yes_no | Is the buyer advised to check compliance with security and safety laws for pools, fire safety, etc.? |

### Paragraph 3L: Utilities; Sewer; Internet

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.utilities.internetAvailability` | 3.0 | yes_no | Is the buyer advised to verify utility and internet service availability and quality? |

### Paragraph 3M: Solar Power System

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.solarSystem.type` | 3.0 | enum_single | Solar power system type: Owned; Leased; Financed; Power purchase agreement; Maintenance agreement |

### Paragraph 3N: Neighborhood, Area, Subdivision Conditions

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `bia.neighborhood.conditions` | 3.0 | enum_multi | Considerations in neighborhood/area: Schools; Law enforcement; Crime statistics; Government services; Internet adequacy; Transportation; Construction; Noise; Odor; Animals; Nuisances; Protected sites; Cultural/religious significance |

---

## Summary

| Metric | Value |
|--------|-------|
| **Data Fields** | 0 |
| **Signature Fields (excluded)** | 4 |
| **VoicePilot Advisory Fields** | 15 |
| **Schema Changes Required** | None |
