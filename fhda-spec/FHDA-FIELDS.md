# Complete FHDA Field Reference

This document lists all fields in the Fair Housing and Discrimination Advisory (FHDA).

**Source Document:** C.A.R. Form FHDA, Revised 12/24 (2 pages)
**Last Updated:** 2026-02-08

---

## Overview

The FHDA is a zero-touch advisory form. It contains **no data-entry fields**. All blank areas on the form are signature and date lines handled by the e-sign integration.

---

## Signature Fields (Excluded -- Handled by E-Sign)

| Form Location | Signer | Field Type |
|---------------|--------|------------|
| Page 2, bottom | Buyer/Tenant 1 signature | Signature |
| Page 2, bottom | Buyer/Tenant 1 date | Date |
| Page 2, bottom | Buyer/Tenant 2 signature | Signature |
| Page 2, bottom | Buyer/Tenant 2 date | Date |
| Page 2, bottom | Seller/Housing Provider 1 signature | Signature |
| Page 2, bottom | Seller/Housing Provider 1 date | Date |
| Page 2, bottom | Seller/Housing Provider 2 signature | Signature |
| Page 2, bottom | Seller/Housing Provider 2 date | Date |

**Total signature fields:** 8 (4 signatures + 4 dates)

---

## VoicePilot Informational Fields

These fields are defined in the VoicePilot CSV. They are **read-only informational nodes** used to structure the voice flow. They are not data-entry fields -- the voice agent references them to present each advisory section to the client.

### Advisory Sections

| Field ID | Step | Type | Description |
|----------|------|------|-------------|
| `fhda.p1.notice` | 1.0 | text | Equal access to housing for all |
| `fhda.p3.notice` | 3.0 | text | Potential legal remedies for unlawful discrimination |
| `fhda.p4.notice` | 4.0 | text | Protected classes and characteristics |
| `fhda.p5.notice` | 5.0 | text | Training and supervision requirements to prevent housing discrimination |
| `fhda.p6.notice` | 6.0 | text | REALTOR organizations prohibiting discrimination |
| `fhda.p7.notice` | 7.0 | text | Parties required to comply with fair housing laws |
| `fhda.p8.notice` | 8.0 | text | Conduct that may have a discriminatory effect |
| `fhda.p9.notice` | 9.0 | text | Examples of unlawful or improper conduct based on protected class |
| `fhda.p10.notice` | 10.0 | text | Recommended positive practices in housing |
| `fhda.p11.notice` | 11.0 | text | Fair housing resources |
| `fhda.p12.notice` | 12.0 | text | Limited exceptions to fair housing requirements |

**Note:** Step 2.0 (Federal and State Laws) is not represented as a separate field in the VoicePilot CSV. Its content -- the enumeration of FHA, FEHA, Unruh, ADA, and other statutes -- is contextual background incorporated into the overall advisory presentation.

---

## Summary

| Metric | Value |
|--------|-------|
| **Data Fields** | 0 |
| **Signature Fields (excluded)** | 8 |
| **VoicePilot Informational Fields** | 11 |
| **Schema Changes Required** | None |
