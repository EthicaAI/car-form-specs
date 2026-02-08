# Complete DEDA Field Reference

This document lists all fields in the Designated Electronic Delivery Address Amendment (DEDA) form.

**Source Document:** C.A.R. Form DEDA, Revised 6/24 (1 page)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Preamble / Agreement Identification](#preamble--agreement-identification)
- [Buyer's Agent Delivery Address](#buyers-agent-delivery-address)
- [Seller's Agent Delivery Address](#sellers-agent-delivery-address)
- [Delivery Effectiveness](#delivery-effectiveness)
- [Signature Fields (Excluded)](#signature-fields-excluded)

---

## Preamble / Agreement Identification

Fields identifying the parent agreement being amended. These are typically inherited from the transaction context.

| Field ID | Type | Description |
|----------|------|-------------|
| `deda.1.agreementType` | text | Type of agreement being amended: "Purchase Agreement" or other (free text) |
| `deda.1.agreementDate` | date | Date of the original agreement |
| `deda.1.propertyAddress` | address | Property address referenced in the agreement |
| (inherited) | string | Buyer name(s) -- from transaction context |
| (inherited) | string | Seller name(s) -- from transaction context |

---

## Buyer's Agent Delivery Address

Fields for establishing or replacing the buyer's authorized agent's electronic delivery addresses.

| Field ID | Type | Description |
|----------|------|-------------|
| `deda.2.buyersAgentEmail` | email | Buyer's Agent designated primary email address |
| `deda.2.buyersAgentText` | phone | Buyer's Agent designated text number |
| `deda.2.buyersAgentAlternateEmail` | email | Buyer's Agent designated alternate email address |
| `deda.2.useAlternateOnly` | yes_no | If yes, delivery shall be made to the alternate designated electronic delivery address only |

---

## Seller's Agent Delivery Address

Fields for establishing or replacing the seller's authorized agent's electronic delivery addresses.

| Field ID | Type | Description |
|----------|------|-------------|
| `deda.3.sellersAgentEmail` | email | Seller's Agent designated primary email address |
| `deda.3.sellersAgentText` | phone | Seller's Agent designated text number |
| `deda.3.sellersAgentAlternateEmail` | email | Seller's Agent designated alternate email address |
| `deda.3.useAlternateOnly` | yes_no | If yes, delivery shall be made to the alternate designated electronic delivery address only |

---

## Delivery Effectiveness

Fields controlling when electronic delivery is considered effective.

| Field ID | Type | Description |
|----------|------|-------------|
| `deda.4.effectiveWhenSent` | yes_no | Delivery is effective when sent (default per the Agreement), even if Opt-Out was selected previously |
| `deda.5.optOut` | yes_no | Opt-Out selected: sending alone does not constitute delivery; effective only when in possession of the Party or Authorized Agent |

**Note:** These two fields are mutually exclusive. Paragraph 3 (effective when sent) is the default. Paragraph 4 (opt-out) overrides it when checked.

---

## Signature Fields (Excluded -- Handled by E-Sign)

| Form Location | Signer | Field Type |
|---------------|--------|------------|
| Bottom of page | Buyer 1 signature | Signature |
| Bottom of page | Buyer 1 date | Date |
| Bottom of page | Buyer 2 signature | Signature |
| Bottom of page | Buyer 2 date | Date |
| Bottom of page | Seller 1 signature | Signature |
| Bottom of page | Seller 1 date | Date |
| Bottom of page | Seller 2 signature | Signature |
| Bottom of page | Seller 2 date | Date |
| Bottom of page | Buyer's Brokerage Firm signature (By) | Signature |
| Bottom of page | Buyer's Brokerage Firm date | Date |
| Bottom of page | Seller's Brokerage Firm signature (By) | Signature |
| Bottom of page | Seller's Brokerage Firm date | Date |

**Total signature fields:** 12 (6 signatures + 6 dates)

---

## VoicePilot CSV Field Mapping

The following fields from the VoicePilot conversation flow map to schema fields:

| VoicePilot Field ID | VoicePilot Question | Form Section |
|---------------------|---------------------|--------------|
| `deda.1.agreementType` | Enter the type of agreement being amended (Purchase Agreement or Other) | Preamble |
| `deda.1.agreementDate` | Enter the date of the Agreement | Preamble |
| `deda.1.propertyAddress` | Enter the property address | Preamble |
| `deda.2.buyersAgentEmail` | Enter Buyer's Agent designated primary email address | Paragraph 1A |
| `deda.2.buyersAgentText` | Enter Buyer's Agent designated text number | Paragraph 1A |
| `deda.2.buyersAgentAlternateEmail` | Enter Buyer's Agent designated alternate email address | Paragraph 1A |
| `deda.2.useAlternateOnly` | Should delivery be made to the alternate designated electronic delivery address only? | Paragraph 1B |
| `deda.3.sellersAgentEmail` | Enter Seller's Agent designated primary email address | Paragraph 2A |
| `deda.3.sellersAgentText` | Enter Seller's Agent designated text number | Paragraph 2A |
| `deda.3.sellersAgentAlternateEmail` | Enter Seller's Agent designated alternate email address | Paragraph 2A |
| `deda.3.useAlternateOnly` | Should delivery be made to the alternate designated electronic delivery address only? | Paragraph 2B |
| `deda.4.effectiveWhenSent` | Is Delivery effective when sent, per the Agreement? | Paragraph 3 |
| `deda.5.optOut` | Has the Opt-Out option been selected, meaning delivery is effective only when in possession? | Paragraph 4 |

---

## Summary

| Metric | Value |
|--------|-------|
| **Total Data Fields** | 13 |
| **Preamble Fields** | 3 (+ 2 inherited from transaction context) |
| **Buyer Agent Delivery Fields** | 4 |
| **Seller Agent Delivery Fields** | 4 |
| **Delivery Effectiveness Fields** | 2 |
| **Signature Fields (excluded)** | 12 (handled by e-sign integration) |
| **VoicePilot CSV Fields** | 13 (full coverage) |
| **Schema Changes Required** | Add delivery address fields for buyer/seller agents |
