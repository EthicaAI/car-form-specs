# Complete PRBS Field Reference

This document lists all fields in the Possible Representation of More Than One Buyer or Seller - Disclosure and Consent (PRBS) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts`
**Last Updated:** 2026-02-08

---

## Field Categories

- [Document Identification](#document-identification)
- [Property & Parties](#property--parties)
- [Brokerage Identification](#brokerage-identification)
- [Disclosure Acknowledgments](#disclosure-acknowledgments)
- [Timestamps](#timestamps)

---

## Document Identification

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | Always 'prbs' for this form |
| `session_id` | string | Voice/text session tracking |

---

## Property & Parties

Inherited from the transaction context. These fields identify the principals acknowledging the disclosure.

| Field | Type | Description |
|-------|------|-------------|
| `buyers` | array | Array of buyer objects (name, date signed) — up to 2 on form |
| `sellers` | array | Array of seller objects (name, date signed) — up to 2 on form |

---

## Brokerage Identification

Fields identifying the brokerages involved in the potential dual agency.

| Field | Type | Description |
|-------|------|-------------|
| `buyers_brokerage_firm` | string | Buyer's brokerage firm name |
| `buyers_brokerage_dre` | string | Buyer's brokerage DRE license number |
| `buyers_broker_agent_dre` | string | Buyer's associate licensee DRE license number |
| `buyers_broker_agent_date` | string | Date buyer's broker signed |
| `sellers_brokerage_firm` | string | Seller's brokerage firm name |
| `sellers_brokerage_dre` | string | Seller's brokerage DRE license number |
| `sellers_broker_agent_dre` | string | Seller's associate licensee DRE license number |
| `sellers_broker_agent_date` | string | Date seller's broker signed |

---

## Disclosure Acknowledgments

These fields track whether the parties have acknowledged and consented to the disclosure provisions. In practice, signing the form constitutes acknowledgment of all sections. These are derived from the VoicePilot conversation flow.

| Field | Type | Description |
|-------|------|-------------|
| `multiple_principals_disclosed` | boolean | Section 1: Brokerage represents more than one buyer or seller — disclosed |
| `offers_confidentiality_advised` | boolean | Section 2A: Buyer advised offers are not necessarily confidential |
| `multiple_representation_consent` | boolean | Section 2B: Buyer/Seller acknowledge and consent to multiple representation |
| `dual_agency_consent` | boolean | Section 2C: Seller and/or Buyer consent to brokerage acting as dual agent |

---

## Timestamps

| Field | Type | Description |
|-------|------|-------------|
| `created_at` | datetime | Record creation time |
| `updated_at` | datetime | Last modification time |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total PRBS Data Fields** | 14 data fields |
| **Document ID Fields** | 3 |
| **Party Fields** | 2 |
| **Brokerage Fields** | 8 |
| **Acknowledgment Fields** | 4 (derived from VoicePilot flow) |
| **Timestamp Fields** | 2 |
| **Signature Fields (excluded)** | 8 (handled by e-sign integration) |
| **Pre-printed Disclosure Sections** | 6 (no data entry — static legal text) |

---

## VoicePilot CSV Field Mapping

The following fields from the VoicePilot conversation flow map to schema acknowledgment fields:

| VoicePilot Field ID | VoicePilot Question | Schema Field |
|---------------------|---------------------|--------------|
| `prbs.1.multiplePrincipals` | Does the Brokerage represent more than one buyer or seller? | `multiple_principals_disclosed` |
| `prbs.2.offersConfidential` | Has the Buyer been advised that offers are not necessarily confidential? | `offers_confidentiality_advised` |
| `prbs.2.buyersSellersAcknowledgment` | Does the Buyer/Seller acknowledge and consent to multiple representation? | `multiple_representation_consent` |
| `prbs.2.dualAgencyConsent` | Do the Seller and Buyer consent to dual agency? | `dual_agency_consent` |
