# Complete AAA Field Reference

This document lists all fields in the Additional Agent Acknowledgement (AAA) as defined in the FreeTC schema.

**Source:** C.A.R. Form AAA, Revised 12/25
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Identification](#agreement-identification)
- [Property & Parties](#property--parties)
- [Licensee Arrangement](#licensee-arrangement)
- [Brokerage Details](#brokerage-details)
- [Agent Details](#agent-details)
- [Status & Tracking](#status--tracking)

---

## Agreement Identification

Fields identifying what agreement this AAA supplements.

| Field | Type | Description |
|-------|------|-------------|
| `aaa.1.agreementType` | enum_single | Type of parent agreement: Purchase Agreement, Residential Listing Agreement, Buyer Representation Agreement, Other |
| `aaa.1.otherAgreementDescription` | text | Free text description if "Other" is selected |
| `aaa.1.agreementDate` | date | Date of the parent agreement |

---

## Property & Parties

Inherited from the parent agreement. Identifies the property and the parties.

| Field | Type | Description |
|-------|------|-------------|
| `aaa.1.propertyDescription` | text | Property address / description |
| `aaa.1.partiesInvolved` | text | Buyer/Tenant/Broker party name(s) |
| `aaa.1.partiesInvolvedOpposite` | text | Seller/Housing Provider/Broker party name(s) |

---

## Licensee Arrangement

Section 1: Identifies which side of the transaction has multiple agents.

| Field | Type | Description |
|-------|------|-------------|
| `aaa.2.licenseeWorkType` | enum_single | A: Multiple Associate-Licensees working with Seller/Housing Provider; B: Multiple Associate-Licensees working with Buyer/Tenant |

**Rule:** Check ONE box only. If both 1A and 1B apply, use separate AAA forms for each side.

---

## Brokerage Details

Section 2: Identifies the broker and team, and discloses any separate agreements between licensees.

| Field | Type | Description |
|-------|------|-------------|
| `aaa.3.brokerName` | text | Name of the real estate broker (all licensees work under this broker) |
| `aaa.3.teamName` | text | Name of the team, if applicable |
| `aaa.3.shareAgreement` | yes_no | Whether the licensees have entered into a separate written agreement to share responsibility and compensation |
| `aaa.3.brokerInformed` | yes_no | Whether the licensees have informed the broker or given broker a copy of the separate agreement |

---

## Agent Details

Section 2C: Lists all agents working on the specified side of the transaction.

| Field | Type | Description |
|-------|------|-------------|
| `aaa.4.agent1Name` | text | Name of the first agent |
| `aaa.4.agent1DRE` | text | DRE License number of the first agent |
| `aaa.4.agent2Name` | text | Name of the second agent |
| `aaa.4.agent2DRE` | text | DRE License number of the second agent |
| `aaa.4.agent3Name` | text | Name of the third agent |
| `aaa.4.agent3DRE` | text | DRE License number of the third agent |
| `aaa.4.agent4Name` | text | Name of the fourth agent |
| `aaa.4.agent4DRE` | text | DRE License number of the fourth agent |
| `aaa.4.agent5Name` | text | Name of the fifth agent |
| `aaa.4.agent5DRE` | text | DRE License number of the fifth agent |
| `aaa.4.additionalLicensees` | text | Free text for any additional licensees beyond the five listed |

---

## Status & Tracking

System-level tracking fields (not on the paper form).

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | Always 'aaa' for Additional Agent Acknowledgement |
| `parent_id` | uuid | Links to the parent agreement (RPA, RLA, or BRA) |
| `session_id` | string | Voice/text session tracking |
| `created_at` | datetime | Record creation time |
| `updated_at` | datetime | Last modification time |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total AAA Form Fields** | 23 data fields |
| **Fields in Schema** | 23 (100%) |
| **New Fields Added** | 14 (AAA-specific agent/broker/arrangement fields) |
| **Pre-existing Fields Reused** | 9 (property, parties, agreement identifiers, system fields) |
| **Signature Fields (excluded)** | 10 (Buyer x2, Seller x2, Buyer Brokerage x2, Seller Brokerage x2, handled by e-sign) |
| **Informational Paragraphs** | 1 (Section 3 — mutual recognition, not data entry) |
