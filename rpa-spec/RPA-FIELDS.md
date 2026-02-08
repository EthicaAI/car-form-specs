# Complete RPA Field Reference

This document lists all fields in the California Residential Purchase Agreement (RPA) as defined in the FreeTC schema.

**Source:** `packages/schemas/src/schemas.ts` (`offerDocumentSchema`)
**Last Updated:** 2026-02-05

---

## Field Categories

- [Primary Identification](#primary-identification)
- [Agency Representation (Section 2)](#agency-representation-section-2)
- [Property Information](#property-information)
- [Buyer Information](#buyer-information)
- [Purchase Price & Deposits](#purchase-price--deposits)
- [Financing Terms](#financing-terms)
- [Verification Timelines (Section 3H)](#verification-timelines-section-3h)
- [Closing & Possession](#closing--possession)
- [Contingencies & Investigations](#contingencies--investigations)
- [Document Delivery Timelines (Section 3N)](#document-delivery-timelines-section-3n)
- [Occupancy (Section 3M)](#occupancy-section-3m)
- [Property Details (Inclusions/Exclusions)](#property-details-inclusionsexclusions)
- [HOA Information](#hoa-information)
- [Costs & Credits (Section 3Q)](#costs--credits-section-3q)
- [Title & Vesting](#title--vesting)
- [Seller Credits](#seller-credits)
- [Home Warranty](#home-warranty)
- [Buyer Agent Compensation (BRBC)](#buyer-agent-compensation-brbc)
- [Disclosures & Reports](#disclosures--reports)
- [Property Type Addenda (Section 4A)](#property-type-addenda-section-4a)
- [Other Addenda (Section 4B)](#other-addenda-section-4b)
- [Advisories (Section 4C)](#advisories-section-4c)
- [Additional Terms & Standard Clauses](#additional-terms--standard-clauses)
- [Offer Details (Section 32)](#offer-details-section-32)
- [Acceptance Details (Section 33)](#acceptance-details-section-33)
- [Broker Details (Page 17)](#broker-details-page-17)
- [Status & Tracking](#status--tracking)
- [Timestamps](#timestamps)

---

## Primary Identification

| Field | Type | Description |
|-------|------|-------------|
| `id` | uuid | Primary key |
| `document_type` | enum | 'rpa', 'bco', 'sco', 'smco' |
| `parent_id` | uuid | For counter-offers, links to parent |
| `session_id` | string | Voice/text session tracking |
| `agent_id` | string | Creating agent |
| `seller_agent_id` | string | Seller's agent ID |
| `buyer_agent_id` | string | Buyer's agent ID |
| `listing_id` | string | MLS listing reference |
| `listing_uuid` | uuid | Listing UUID |
| `legacy_offer_id` | uuid | Legacy offer ID (migration) |
| `legacy_received_id` | uuid | Legacy received ID (migration) |

---

## Agency Representation (Section 2)

| Field | Type | Description |
|-------|------|-------------|
| `seller_brokerage_firm` | string | Seller's brokerage firm name |
| `seller_agent_name` | string | Seller's agent name |
| `seller_agent_dre_license` | string | Seller's agent DRE license # |
| `seller_agent_phone` | string | Seller's agent phone |
| `seller_agent_email` | email | Seller's agent email |
| `seller_agency_type` | enum | 'seller_only', 'dual_agent' |
| `buyer_brokerage_firm` | string | Buyer's brokerage firm name |
| `buyer_agent_name` | string | Buyer's agent name |
| `buyer_agent_dre_license` | string | Buyer's agent DRE license # |
| `buyer_agent_phone` | string | Buyer's agent phone |
| `buyer_agent_email` | email | Buyer's agent email |
| `buyer_agency_type` | enum | 'buyer_only', 'dual_agent' |
| `multiple_brokers_seller` | boolean | More than one brokerage represents seller |
| `multiple_brokers_buyer` | boolean | More than one brokerage represents buyer |
| `prbs_attached` | boolean | PRBS (Competing Buyers/Sellers) attached |

---

## Property Information

| Field | Type | Description |
|-------|------|-------------|
| `property_address` | string | Street address (required) |
| `property_city` | string | City |
| `property_zip` | string | ZIP code |
| `property_county` | string | County |
| `apn` | string | Assessor's Parcel Number |
| `intended_use` | enum | 'primary', 'vacation', 'investment' |

---

## Buyer Information

| Field | Type | Description |
|-------|------|-------------|
| `buyers` | array | Array of buyer objects |
| `buyers[].name` | string | Buyer name |
| `buyers[].email` | string | Buyer email |
| `buyers[].phone` | string | Buyer phone |
| `buyers[].mailing_address` | string | Buyer mailing address |
| `buyers[].buyer_type` | enum | 'individual', 'trust', 'llc', 'corporation', 'partnership', 'other' |

---

## Purchase Price & Deposits

| Field | Type | Description |
|-------|------|-------------|
| `offer_price` | number | Purchase price |
| `initial_deposit` | number | EMD amount |
| `initial_deposit_days` | int | Days after acceptance to deliver deposit |
| `deposit_method` | enum | 'wire', 'check', 'cashiers_check' |
| `escrow_holder` | string | Escrow company name |
| `escrow_holder_contact` | string | Escrow contact info |
| `initial_deposit_held_by` | enum | 'escrow_holder', 'seller_broker', 'other' |
| `increased_deposit` | number | Additional deposit amount |
| `increased_deposit_days` | int | Days to deliver increased deposit |
| `funds_source` | enum | 'cash', 'loan', 'gift', 'sale_proceeds', 'other' |
| `proof_of_funds_attached` | boolean | POF documentation attached |
| `appraisal_minimum_type` | enum | 'purchase_price', 'fixed_amount' |
| `appraisal_minimum_amount` | number | Fixed appraisal minimum if applicable |

---

## Financing Terms

| Field | Type | Description |
|-------|------|-------------|
| `financing_type` | enum | 'cash', 'conventional', 'fha', 'va', 'usda', 'seller', 'other' |
| `loan_amount` | number | Loan amount |
| `down_payment_percent` | number | Down payment % (0-100) |
| `interest_rate` | number | Interest rate |
| `interest_rate_type` | enum | 'fixed', 'adjustable' |
| `max_interest_rate` | number | Maximum interest rate (for ARM) |
| `loan_points` | number | Loan points |
| `additional_loan_amount` | number | Second loan amount |
| `additional_loan_type` | enum | 'conventional', 'fha', 'va', 'seller', 'other' |
| `loan_contingency_days` | int | Loan contingency period (default: 17) |
| `appraisal_contingency_days` | int | Appraisal contingency period (default: 17) |
| `preapproval_attached` | boolean | Preapproval letter attached |
| `prequalification_status` | enum | 'prequalified', 'preapproved', 'fully_underwritten' |

---

## Verification Timelines (Section 3H)

| Field | Type | Description |
|-------|------|-------------|
| `verification_cash_days` | int | Days to verify all-cash funds |
| `verification_down_payment_days` | int | Days to verify down payment |
| `final_verification_days` | int | Days before COE for final verification |
| `assignment_request_days` | int | Days for assignment request |

---

## Closing & Possession

| Field | Type | Description |
|-------|------|-------------|
| `close_of_escrow_days` | int | COE days from acceptance (default: 30) |
| `acceptance_date` | datetime | When offer was accepted |
| `possession_timing` | enum | 'at_close', 'after_close', 'tbd' |
| `possession_days_after_close` | int | Days after close for possession |
| `rent_back_requested` | boolean | Seller rent-back requested |
| `rent_back_days` | int | Number of rent-back days |
| `possession_at_close` | boolean | Possession at close of escrow |

---

## Contingencies & Investigations

| Field | Type | Description |
|-------|------|-------------|
| `investigation_period_days` | int | Investigation period (default: 17) |
| `inspection_types` | array | List of inspection types |
| `sale_of_property_contingency` | boolean | Buyer must sell property first |
| `property_to_sell_address` | string | Address of buyer's property to sell |
| `insurance_contingency_days` | int | Insurance contingency period |
| `seller_documents_review_days` | int | Seller documents review period |
| `title_report_review_days` | int | Title report review period |
| `hoa_disclosure_review_days` | int | HOA disclosure review period |
| `leased_items_review_days` | int | Leased items review period |
| `informational_access_days` | int | Informational access period |
| `contingency_waived_at_offer` | boolean | Contingency waived at time of offer (triggers CR-B) |
| `cop_attached` | boolean | Contingency of Property Sale attached |
| `signed_by_all_parties` | boolean | Deposit timing: signed by all parties |

---

## Document Delivery Timelines (Section 3N)

| Field | Type | Description |
|-------|------|-------------|
| `seller_delivery_days` | int | Seller document delivery days |
| `escrow_holder_provisions_days` | int | Escrow holder provisions days |
| `hoa_documents_fee_days` | int | HOA documents fee payment days |
| `smoke_alarm_compliance_days` | int | Smoke alarm compliance days |
| `representative_authority_days` | int | Representative authority evidence days |

---

## Occupancy (Section 3M)

| Field | Type | Description |
|-------|------|-------------|
| `buyer_intent` | enum | 'primary_residence', 'secondary_home', 'investment_property', 'other' |
| `tenant_status` | enum | 'vacant', 'occupied_vacating', 'occupied_remaining', 'seller_occupied' |
| `number_of_tenants` | int | Number of tenants |
| `monthly_rent` | number | Current monthly rent |
| `lease_expiration_date` | string | When lease expires |
| `seller_post_possession_days` | int | Seller stay-back days |
| `post_possession_daily_rate` | number | Daily rate for post-possession |

---

## Property Details (Inclusions/Exclusions)

| Field | Type | Description |
|-------|------|-------------|
| `included_items` | string | Items included (text) |
| `excluded_items` | string | Items excluded (text) |
| `personal_property_included` | string | Personal property included |
| `inclusions` | array | Array of included items |
| `exclusions` | array | Array of excluded items |
| `leased_items` | array | Leased items (solar, water softener, etc.) |

---

## HOA Information

| Field | Type | Description |
|-------|------|-------------|
| `hoa_name` | string | HOA name |
| `hoa_dues` | number | HOA dues amount |
| `hoa_dues_frequency` | enum | 'monthly', 'quarterly', 'annually' |
| `hoa_monthly_dues` | number | Monthly dues amount |
| `hoa_info` | json | Additional HOA info |
| `topa_applies` | boolean | Tenant-occupied property addendum applies |

---

## Costs & Credits (Section 3Q)

| Field | Type | Description |
|-------|------|-------------|
| `title_insurance_paid_by` | enum | 'buyer', 'seller', 'split' |
| `escrow_fees_paid_by` | enum | 'buyer', 'seller', 'split' |
| `each_pays_own_escrow_fees` | boolean | Each party pays own escrow fees |
| `home_warranty_paid_by` | enum | 'buyer', 'seller', 'split', 'custom' |
| `home_warranty_cost` | number | Home warranty cost |
| `home_warranty_company` | string | Home warranty company name |
| `home_warranty_waived` | boolean | Buyer waives home warranty |
| `nhd_paid_by` | enum | 'buyer', 'seller', 'split' |
| `home_inspection_paid_by` | enum | 'buyer', 'seller', 'split' |
| `wildfire_disclosure_paid_by` | enum | 'buyer', 'seller', 'split' |
| `safety_device_compliance_paid_by` | enum | 'buyer', 'seller', 'split' |
| `govt_inspections_paid_by` | enum | 'buyer', 'seller', 'split' |
| `govt_corrections_paid_by` | enum | 'buyer', 'seller', 'split' |
| `lender_title_policy_paid_by` | enum | 'buyer', 'seller', 'split' |
| `county_transfer_tax_paid_by` | enum | 'buyer', 'seller', 'split' |
| `city_transfer_tax_paid_by` | enum | 'buyer', 'seller', 'split' |
| `hoa_disclosure_prep_fee_paid_by` | enum | 'buyer', 'seller', 'split' |
| `hoa_certification_fee_paid_by` | enum | 'buyer', 'seller', 'split' |
| `hoa_transfer_fee_paid_by` | enum | 'buyer', 'seller', 'split' |
| `private_transfer_fee_paid_by` | enum | 'buyer', 'seller', 'split' |
| `other_fee_1_description` | string | Other fee #1 description |
| `other_fee_1_paid_by` | enum | 'buyer', 'seller', 'split' |
| `other_fee_2_description` | string | Other fee #2 description |
| `other_fee_2_paid_by` | enum | 'buyer', 'seller', 'split' |

---

## Title & Vesting

| Field | Type | Description |
|-------|------|-------------|
| `title_company` | string | Title company name |
| `vesting` | string | How title will be held |
| `title_cost_split` | enum | 'buyer', 'seller', '50/50' |
| `preliminary_title_report_reviewed` | boolean | PTR reviewed |

---

## Seller Credits

| Field | Type | Description |
|-------|------|-------------|
| `seller_credit_requested` | number | Credit amount |
| `seller_credit_purpose` | string | Purpose of credit |
| `seller_credit_notes` | string | Additional notes |

---

## Home Warranty

| Field | Type | Description |
|-------|------|-------------|
| `home_warranty_requested` | boolean | Warranty requested |
| `home_warranty_payer` | enum | 'buyer', 'seller' |

---

## Buyer Agent Compensation (BRBC)

| Field | Type | Description |
|-------|------|-------------|
| `buyer_agent_compensation_amount` | number | Fixed amount |
| `buyer_agent_compensation_percent` | number | Percentage (0-100) |
| `buyer_agent_compensation_payer` | enum | 'seller', 'buyer', 'other' |
| `brbc_executed` | boolean | BRBC signed |

---

## Disclosures & Reports

| Field | Type | Description |
|-------|------|-------------|
| `natural_hazards_reviewed` | boolean | NHD reviewed |
| `spq_completed` | boolean | Seller Property Questionnaire done |
| `tds_received` | boolean | Transfer Disclosure Statement received |
| `hoa_docs_reviewed` | boolean | HOA docs reviewed |

---

## Property Type Addenda (Section 4A)

| Field | Type | Description |
|-------|------|-------------|
| `topa_applies` | boolean | Tenant Occupied Property Addendum |
| `probate_addendum` | boolean | Probate Agreement Purchase Addendum (PA-PA) |
| `manufactured_home_addendum` | boolean | Manufactured Home Purchase Addendum (MH-PA) |
| `tic_addendum` | boolean | Tenancy in Common Purchase Addendum (TIC-PA) |
| `coop_addendum` | boolean | Stock Cooperative Purchase Addendum (COOP-PA) |
| `mixed_use_addendum` | boolean | Mixed Use Purchase Addendum (MU-PA) |

---

## Other Addenda (Section 4B)

| Field | Type | Description |
|-------|------|-------------|
| `short_sale_addendum` | boolean | Short Sale Addendum (SSA) |
| `backup_offer_addendum` | boolean | Back-Up Offer Addendum (BUO) |
| `court_confirmation_addendum` | boolean | Court Confirmation Addendum (CCA) |
| `septic_well_addendum` | boolean | Septic/Well/Monument/Propane (SWPI) |
| `buyer_1031_exchange` | boolean | Buyer Intent to Exchange Addendum (BXA) |
| `seller_1031_exchange` | boolean | Seller Intent to Exchange Addendum (SXA) |
| `other_property_type_addendum` | string | Other property type addendum (free text) |
| `addendum_numbers` | array | Generic addendum numbers (e.g., ADM) |
| `other_addenda_text` | string | Other addenda (free text) |

---

## Advisories (Section 4C)

| Field | Type | Description |
|-------|------|-------------|
| `agency_disclosure_confirmed` | boolean | Agency disclosure confirmation (Section 2A) |
| `bia_attached` | boolean | Buyer's Investigation Advisory attached |
| `wfa_attached` | boolean | Wire Fraud Advisory attached |
| `fhda_attached` | boolean | Fair Housing Disclosure Advisory attached |
| `ccpa_advisory_attached` | boolean | CCPA Advisory attached |
| `wfda_attached` | boolean | Wildfire Disaster Advisory attached (triggers WFDA) |
| `trust_advisory_attached` | boolean | Trust Advisory attached (triggers TA) |
| `reo_advisory_attached` | boolean | REO Advisory attached |
| `probate_advisory_attached` | boolean | Probate Advisory attached (triggers PA) |
| `sbsa_attached` | boolean | Statewide Buyer and Seller Advisory attached |
| `other_advisories_text` | string | Other advisories (free text) |

---

## Additional Terms & Standard Clauses

| Field | Type | Description |
|-------|------|-------------|
| `additional_terms` | string | Free-form additional terms |
| `liquidated_damages` | boolean | Buyer agrees to LD clause (default: true) |
| `liquidated_damages_seller_initials` | string | Seller initials for LD clause |
| `arbitration_clause` | boolean | Buyer agrees to arbitration (default: true) |
| `arbitration_clause_seller_initials` | string | Seller initials for arbitration |
| `all_inclusions_stay_with_property` | boolean | All inclusions stay (default: true) |
| `buyer_right_to_inspect` | boolean | Buyer inspection rights (default: true) |
| `compliance_with_local_ordinances` | boolean | Local ordinance compliance (default: true) |
| `time_is_of_essence` | boolean | Time is of essence (default: true) |

---

## Offer Details (Section 32)

| Field | Type | Description |
|-------|------|-------------|
| `offer_time` | string | Time component of offer |
| `buyer_authorized_signer_name` | string | Authorized signer for entity buyers |
| `buyer_acknowledgment` | boolean | Buyer has read and understands terms |
| `additional_signature_addendum_buyer` | boolean | Additional Signature Addendum (ASA) for buyer |

---

## Acceptance Details (Section 33)

| Field | Type | Description |
|-------|------|-------------|
| `acceptance_time` | string | Time component of acceptance |
| `smco_response` | boolean | Seller makes multiple counter offer |
| `backup_offer_response` | boolean | Seller accepts as backup offer |
| `entity_sellers` | boolean | Sellers are entities |
| `seller_entity_names` | array | Seller entity names |
| `seller_authorized_signer_names` | array | Authorized signers for entity sellers |
| `additional_signature_addendum_seller` | boolean | Additional Signature Addendum (ASA) for seller |

---

## Broker Details (Page 17)

| Field | Type | Description |
|-------|------|-------------|
| `multiple_agents_same_firm_buyer` | boolean | Multiple agents same firm - buyer side (triggers AAA) |
| `multiple_agents_same_firm_seller` | boolean | Multiple agents same firm - seller side (triggers AAA) |
| `deda_attached` | boolean | Designated Agency Disclosure Addendum attached |
| `escrow_holder_acknowledgment` | boolean | Escrow holder acknowledgment section |
| `presentation_of_offer_date` | string | Date offer was presented |
| `presentation_of_offer_time` | string | Time offer was presented |

---

## Status & Tracking

| Field | Type | Description |
|-------|------|-------------|
| `status` | enum | 'draft', 'pending', 'accepted', 'rejected', 'countered', 'expired', 'withdrawn', 'ready', 'submitted' |
| `approved_by_agent` | boolean | Agent approved |
| `created_by` | enum | 'buyer', 'agent', 'seller' |
| `expiration_date_time` | datetime | Offer expiration |
| `overridden_fields` | array | Fields changed in counter-offer |

---

## Timestamps

| Field | Type | Description |
|-------|------|-------------|
| `created_at` | datetime | Record created |
| `updated_at` | datetime | Last updated |
| `expires_at` | datetime | When offer expires |

---

## Related Documentation

- [RPA-FORM-MAPPING.md](./RPA-FORM-MAPPING.md) - Linear form-to-schema mapping
- [rpa-triggers.csv](./rpa-triggers.csv) - Conditional logic and ancillary form triggers
- [forms/README.md](../forms/README.md) - Form hierarchy and trigger conditions

---

## Field Count Summary

| Category | Count |
|----------|-------|
| Primary Identification | 11 |
| Agency Representation | 15 |
| Property Information | 6 |
| Buyer Information | 6 |
| Purchase Price & Deposits | 13 |
| Financing Terms | 13 |
| Verification Timelines | 4 |
| Closing & Possession | 7 |
| Contingencies & Investigations | 13 |
| Document Delivery Timelines | 5 |
| Occupancy | 7 |
| Property Details | 6 |
| HOA Information | 6 |
| Costs & Credits | 24 |
| Title & Vesting | 4 |
| Seller Credits | 3 |
| Home Warranty | 2 |
| Buyer Agent Compensation | 4 |
| Disclosures & Reports | 4 |
| Property Type Addenda | 6 |
| Other Addenda | 9 |
| Advisories | 11 |
| Additional Terms & Standard Clauses | 9 |
| Offer Details | 4 |
| Acceptance Details | 7 |
| Broker Details | 6 |
| Status & Tracking | 5 |
| Timestamps | 3 |
| **Total** | **~203** |
