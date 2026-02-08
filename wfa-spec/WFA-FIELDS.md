# Complete WFA Field Reference

This document lists all fields in the Wire Fraud and Electronic Funds Transfer Advisory (WFA).

**Source Document:** C.A.R. Form WFA, Reviewed 6/25 (1 page)
**Last Updated:** 2026-02-08

---

## Overview

The WFA is a zero-touch advisory form. It contains **no data-entry fields**. All blank areas on the form are signature and date lines handled by the e-sign integration.

---

## Signature Fields (Excluded -- Handled by E-Sign)

| Form Location | Signer | Field Type |
|---------------|--------|------------|
| Bottom of page | Buyer/Tenant 1 signature | Signature |
| Bottom of page | Buyer/Tenant 1 date | Date |
| Bottom of page | Buyer/Tenant 2 signature | Signature |
| Bottom of page | Buyer/Tenant 2 date | Date |
| Bottom of page | Seller/Housing Provider 1 signature | Signature |
| Bottom of page | Seller/Housing Provider 1 date | Date |
| Bottom of page | Seller/Housing Provider 2 signature | Signature |
| Bottom of page | Seller/Housing Provider 2 date | Date |

**Total signature fields:** 8 (4 signatures + 4 dates)

---

## VoicePilot Acknowledgement Fields

These fields are used in the VoicePilot voice flow to confirm that each party has been advised. They are not form fields -- they are verbal confirmations that gate the e-sign step.

| Field ID | Type | Question |
|----------|------|----------|
| `wfa.p1.acknowledgementBuyerTenant` | yes_no | Has the Buyer/Tenant acknowledged receiving, reading, and understanding this advisory? |
| `wfa.p1.acknowledgementSellerHousingProvider` | yes_no | Has the Seller/Housing Provider acknowledged receiving, reading, and understanding this advisory? |

---

## Summary

| Metric | Value |
|--------|-------|
| **Data Fields** | 0 |
| **Signature Fields (excluded)** | 8 |
| **VoicePilot Acknowledgement Fields** | 2 |
| **Schema Changes Required** | None |
