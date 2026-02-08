# Complete WFDA Field Reference

This document lists all fields in the Wildfire Disaster Advisory (WFDA).

**Source Document:** C.A.R. Form WFDA, Revised 12/25 (2 pages)
**VoicePilot CSV:** `docs/form-specs/_queue/voicepilot-fields/WFDA.csv`
**Last Updated:** 2026-02-08

---

## Overview

The WFDA is a zero-touch advisory form. It contains **no data-entry fields** on the printed form. All blank areas are signature and date lines handled by the e-sign integration. The VoicePilot CSV defines advisory confirmation fields used in the voice flow to walk buyers/tenants through wildfire-related risks and obligations.

---

## Signature Fields (Excluded -- Handled by E-Sign)

| Form Location | Signer | Field Type |
|---------------|--------|------------|
| Page 2, bottom | Buyer/Tenant 1 signature | Signature |
| Page 2, bottom | Buyer/Tenant 1 date | Date |
| Page 2, bottom | Buyer/Tenant 2 signature | Signature |
| Page 2, bottom | Buyer/Tenant 2 date | Date |

**Total signature fields:** 4 (2 signatures + 2 dates)

---

## VoicePilot Advisory Fields

These fields are defined in the VoicePilot CSV. They are **advisory confirmation fields** used to structure the voice flow. The voice agent walks through each section and confirms the buyer/tenant has been informed.

### Paragraph 1: Wildfire Disasters

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `wfda.p1.buyerTenantAwareness` | 1.0 | yes_no | Is the Buyer/Tenant aware of current and unresolved health and safety concerns related to recent wildfire disasters? |

### Paragraph 2: Wildfire Disaster Concerns and Issues

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `wfda.p2.concernsIssuesAcknowledged` | 2.0 | yes_no | Does the Buyer/Tenant acknowledge understanding of the listed wildfire disaster concerns and issues (A-K)? |

### Paragraph 3: Buyer/Tenant Advisories

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `wfda.p3.checkInsurance` | 3.0 | yes_no | Has the Buyer/Tenant been advised to check early in their transaction to determine if they can obtain insurance on the property? |
| `wfda.p3.investigatePropertyUse` | 3.0 | yes_no | Has the Buyer/Tenant been advised to investigate any and all concerns about the intended use of the property? |
| `wfda.p3.constructionInconvenience` | 3.0 | yes_no | Has the Buyer/Tenant been advised that the wildfire disaster area will likely be under construction, which may cause inconvenience? |
| `wfda.p3.lawVariations` | 3.0 | yes_no | Has the Buyer/Tenant been advised that there may be changes in local, state or federal laws due to wildfire? |
| `wfda.p3.insuranceCostImpact` | 3.0 | yes_no | Has the Buyer/Tenant been advised of potential insurance offerings reductions or cost increases? |
| `wfda.p3.breachRisk` | 3.0 | yes_no | Has the Buyer/Tenant been warned about the risk of breach if unable to obtain fire insurance? |

### Paragraph 4: Resources

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `wfda.p4.resourceAcknowledgement` | 4.0 | yes_no | Has the Buyer/Tenant been informed of various resources available for additional investigations? |

### Paragraph 5: Fire Hardening and Defensible Space Advisory

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `wfda.p5.complianceRequirement` | 5.0 | yes_no | Is compliance with fire hardening and defensible space legally required for the property? |
| `wfda.p5.zoningConsultation` | 5.0 | yes_no | Is it recommended to consult a natural hazard zone disclosure company for zoning information? |
| `wfda.p5.compliancePostClosing` | 5.0 | yes_no | Is the Buyer expected to comply with defensible space laws after Close of Escrow? |
| `wfda.p5.optionalDisclosure` | 5.0 | yes_no | Is the Buyer aware that optional disclosures may be made even if the property is not in specified zones? |

---

## Summary

| Metric | Value |
|--------|-------|
| **Data Fields** | 0 |
| **Signature Fields (excluded)** | 4 |
| **VoicePilot Advisory Fields** | 13 |
| **Conditional Dependencies** | 0 |
| **Schema Changes Required** | None |
