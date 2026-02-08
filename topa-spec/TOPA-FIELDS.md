# Complete TOPA Field Reference

This document lists all fields in the Tenant Occupied Property Addendum (TOPA) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts` (`offerDocumentSchema`)
**Last Updated:** 2026-02-08

---

## Field Categories

- [Agreement Reference](#agreement-reference)
- [Property & Parties](#property--parties)
- [Occupancy Status (Section 1)](#occupancy-status-section-1)
- [Property to Be Delivered Vacant (Section 1B)](#property-to-be-delivered-vacant-section-1b)
- [Buyer Is a Tenant (Section 1C)](#buyer-is-a-tenant-section-1c)
- [Tenant Deposits and Rent (Section 2A)](#tenant-deposits-and-rent-section-2a)
- [Proposed Changes (Section 2C)](#proposed-changes-section-2c)
- [Personal Property (Section 2D)](#personal-property-section-2d)
- [Seller Documentation and Disclosure (Section 2E)](#seller-documentation-and-disclosure-section-2e)
- [Signatures (Excluded)](#signatures-excluded)

---

## Agreement Reference

Fields identifying the parent document this addendum is attached to.

| Field | Type | Description |
|-------|------|-------------|
| `agreement_type` | enum | 'purchase_agreement', 'counter_offer', 'other' -- which document this is an addendum to |
| `counter_offer_number` | text | Counter Offer number (when `agreement_type` = 'counter_offer') |
| `other_agreement_description` | text | Description of other agreement (when `agreement_type` = 'other') |
| `agreement_date` | date | Date of the parent Agreement |

---

## Property & Parties

Inherited from the parent offer chain. These fields exist in `offerDocumentSchema`.

| Field | Type | Description |
|-------|------|-------------|
| `property_address` | string | Property street address (full description including city/state) |
| `buyers` | array | Array of buyer objects (name, from parent agreement) |
| `sellers` | array | Array of seller names (from parent agreement) |

---

## Occupancy Status (Section 1)

The primary branching field that determines which path the form follows.

| Field | Type | Description |
|-------|------|-------------|
| `occupancy_status` | enum | 'tenants_to_remain', 'property_to_be_delivered_vacant', 'buyer_is_tenant' -- mutually exclusive selection |
| `tenant_names` | text | Names of all adult occupants known to Seller (other than Seller) |

---

## Property to Be Delivered Vacant (Section 1B)

Fields applicable only when `occupancy_status` = 'property_to_be_delivered_vacant'.

| Field | Type | Description |
|-------|------|-------------|
| `vacant_units` | text | Specific unit(s) to be delivered vacant (for multi-unit properties) |
| `vacancy_return_amount` | currency | Maximum dollar amount for return of deposits and Buyer's out-of-pocket expenses if Buyer cancels due to failure to vacate |
| `occupant_names_delivery_days` | integer | Number of days before COE that Seller must deliver occupant names to Buyer (default: 5) |
| `occupant_names_list` | text | Names of all adult occupants known to Seller (if provided in advance rather than delivered later) |
| `tenants_remaining_exception` | text | Exception list -- tenant(s) permitted to remain even if Seller stays post-COE |

---

## Buyer Is a Tenant (Section 1C)

Fields applicable only when `occupancy_status` = 'buyer_is_tenant'.

| Field | Type | Description |
|-------|------|-------------|
| `buyer_occupied_units` | text | Unit(s) occupied by Buyer |
| `security_deposit_transfer_method` | enum | 'through_escrow', 'other' -- how Seller transfers security deposits to Buyer |
| `security_deposit_other_terms` | text | Alternative security deposit handling terms (when method = 'other') |

---

## Tenant Deposits and Rent (Section 2A)

Applicable when tenants remain (Path A) or for non-buyer-occupied units (Path C).

| Field | Type | Description |
|-------|------|-------------|
| `tenant_deposits_transfer` | boolean | Seller transfers unused tenant deposits and prepaid/unearned rents through escrow, prorated as of COE (default: true per form) |
| `tenant_delinquencies_credit` | boolean | Seller credits Buyer for delinquent rent, prorated as of COE (default: true per form) |

**Note:** Section 2A terms are largely self-executing (automatic transfer through escrow). The boolean fields track whether these terms apply.

---

## Proposed Changes (Section 2C)

Notice requirements for changes to leases or tenancies before closing.

| Field | Type | Description |
|-------|------|-------------|
| `proposed_changes_notice_days` | integer | Days of advance notice Seller must give Buyer before any Proposed Changes (default: 7) |
| `buyer_objection_days` | integer | Days Buyer has to object to Proposed Changes after receiving notice (default: 5) |

---

## Personal Property (Section 2D)

| Field | Type | Description |
|-------|------|-------------|
| `personal_property_list_included` | boolean | Whether a complete list of Seller's personal property used in property operations is included in the sale |

**Note:** The actual personal property list is delivered as a separate document per the Agreement's document delivery timeline. This field tracks whether the list applies.

---

## Seller Documentation and Disclosure (Section 2E)

Checklist of documents Seller must deliver. Some items are always required; others are optional (if checked on the form).

| Field | Type | Description |
|-------|------|-------------|
| `rental_agreements_required` | boolean | Seller must deliver all current leases, rental agreements, service contracts, and rental statements (always required) |
| `income_expense_statements` | boolean | If checked, Seller delivers books/records and income/expense for prior 12 months |
| `tenant_estoppel_certificates` | boolean | If checked, Seller delivers Tenant Estoppel Certificates (C.A.R. Form TEC) |
| `surveys_plans_engineering` | boolean | Seller delivers copies of surveys, plans, specs, engineering documents if in Seller's possession |
| `permits_approvals` | boolean | Seller delivers copies of permits, certificates of occupancy, development plans if in Seller's possession |
| `structural_modifications_disclosure` | boolean | Seller discloses known structural additions, alterations, or significant component replacements |
| `security_deposit_itemization` | boolean | Seller delivers itemization of lawful deductions from tenant security deposits and remaining balances |

---

## Signatures (Excluded)

Signature fields are handled by the e-sign integration and are not part of the data schema.

| Form Field | Notes |
|------------|-------|
| Buyer 1 signature + date | Handled by e-sign |
| Buyer 2 signature + date | Handled by e-sign |
| Seller 1 signature + date | Handled by e-sign |
| Seller 2 signature + date | Handled by e-sign |
| Buyer 1 initials (page 1) | Handled by e-sign |
| Buyer 2 initials (page 1) | Handled by e-sign |
| Seller 1 initials (page 1) | Handled by e-sign |
| Seller 2 initials (page 1) | Handled by e-sign |

---

## Transaction-Level Flag

In addition to the fields above, the TOPA relies on a **transaction-level flag** that triggers its generation:

| Field | Type | Description |
|-------|------|-------------|
| `tenant_occupied` | boolean | Set to `true` when the property has existing non-seller occupants. Triggers TOPA generation. |

This flag lives on the transaction/offer record, not on the TOPA itself. When `tenant_occupied = true`, the system generates the TOPA addendum and prompts the agent to select the occupancy path.

---

## Summary

| Metric | Value |
|--------|-------|
| **Total TOPA Form Fields** | 26 data fields |
| **Fields in Schema** | 22 (85%) |
| **Gaps** | 4 (income_expense_statements, tenant_estoppel_certificates, surveys_plans_engineering, permits_approvals -- optional disclosure checkboxes) |
| **New Fields Added** | 18 |
| **Pre-existing Fields Reused** | 4 (agreement_type, agreement_date, property_address, buyers/sellers) |
| **Signature Fields (excluded)** | 8 (4 signatures + 4 initials, handled by e-sign integration) |
| **Informational Paragraphs** | 3 (government compliance, RCJC reference, seller representation boilerplate) |
