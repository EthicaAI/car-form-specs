# Complete ABA Field Reference

This document lists all fields in the Additional Broker Acknowledgement and Addendum (ABA) as defined in the FreeTC schema.

**Source:** C.A.R. Form ABA, Revised 6/23
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Identification](#agreement-identification)
- [Listing Agreement (Section 1)](#listing-agreement-section-1)
- [Buyer Representation Agreement (Section 2)](#buyer-representation-agreement-section-2)
- [Purchase Agreement / Other (Section 3)](#purchase-agreement--other-section-3)
- [Agent Licensure (Section 4)](#agent-licensure-section-4)
- [Status & Tracking](#status--tracking)

---

## Agreement Identification

Fields identifying what agreement this ABA supplements.

| Field | Type | Description |
|-------|------|-------------|
| `aba.1.agreementType` | enum_single | Type of parent agreement: Listing Agreement, Purchase Agreement, Buyer Representation Agreement, Other |
| `aba.1.otherAgreementDescription` | text | Free text description if "Other" is selected |
| `aba.1.agreementDate` | date | Date of the parent agreement |
| `aba.1.party1Name` | text | Name of Seller or Buyer (first party) |
| `aba.1.party2Name` | text | Name of Seller or Buyer or Broker (second party) |
| `aba.1.propertyDescription` | text | Property address / description |

---

## Listing Agreement (Section 1)

Co-listing broker arrangement. Only filled out when the ABA supplements a Listing Agreement.

| Field | Type | Description |
|-------|------|-------------|
| `aba.2.broker1Name` | text | Name of Broker 1 (co-listing broker) |
| `aba.2.broker2Name` | text | Name of Broker 2 (co-listing broker) |
| `aba.2.compensationBreakdown` | text | Free text describing how compensation is split between brokers |
| `aba.2.responsibilityType` | enum_single | How brokers share responsibility: Equally and jointly (B), or On terms of attached agreement (C) |

---

## Buyer Representation Agreement (Section 2)

Co-buyer broker arrangement. Only filled out when the ABA supplements a Buyer Representation Agreement.

| Field | Type | Description |
|-------|------|-------------|
| `aba.3.broker1Name` | text | Name of Broker 1 (co-buyer broker) |
| `aba.3.broker2Name` | text | Name of Broker 2 (co-buyer broker) |
| `aba.3.compensationBreakdown` | text | Free text describing how compensation is split between brokers |
| `aba.3.responsibilityType` | enum_single | How brokers share responsibility: Equally and jointly (B), or On terms of attached agreement (C) |

---

## Purchase Agreement / Other (Section 3)

When the ABA is attached to a purchase agreement or other document. Identifies whether multiple brokers represent the seller or buyer.

| Field | Type | Description |
|-------|------|-------------|
| `aba.4.representationType` | enum_single | A: Multiple Brokers Representing Seller; B: Multiple Brokers Representing Buyer |
| `aba.4.sellerAgreementDate` | date | Date of the Residential Listing Agreement (only when representationType = Multiple Brokers Representing Seller) |

**Rule:** Check ONE box only. If more than one applies, use separate forms for each.

---

## Agent Licensure (Section 4)

DRE license numbers for the agents acting under each broker.

| Field | Type | Description |
|-------|------|-------------|
| `aba.5.agent1DRE` | text | DRE License number for Agent for Broker 1 |
| `aba.5.agent2DRE` | text | DRE License number for Agent for Broker 2 |

**Note:** If activity under either broker will be conducted by multiple associate licensees, partners, or teams, an AAA (Additional Agent Acknowledgement) form must be attached.

---

## Status & Tracking

System-level tracking fields (not on the paper form).

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | Always 'aba' for Additional Broker Acknowledgement |
| `parent_id` | uuid | Links to the parent agreement (RPA, RLA, or BRA) |
| `session_id` | string | Voice/text session tracking |
| `created_at` | datetime | Record creation time |
| `updated_at` | datetime | Last modification time |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total ABA Form Fields** | 19 data fields |
| **Fields in Schema** | 19 (100%) |
| **New Fields Added** | 12 (ABA-specific broker/compensation/responsibility fields) |
| **Pre-existing Fields Reused** | 7 (property, parties, agreement identifiers, system fields) |
| **Signature Fields (excluded)** | 12 (Broker 1 x2, Broker 2 x2, Seller x2, Buyer x2, brokerage DRE/date fields, handled by e-sign) |
| **Informational Paragraphs** | 1 (Section 5 — mutual recognition, not data entry) |
