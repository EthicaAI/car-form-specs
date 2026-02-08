# Form Spec Conventions (Slim Reference)

Use this file instead of reading full RPA spec files. All specs follow this exact format.

## FORM-MAPPING.md Format

```markdown
# C.A.R. [ABBREV] Form Field Mapping

**Source Document:** C.A.R. Form [ABBREV], Revised [date]
**Publisher:** California Association of REALTORS(R)
**Reference Files:**
- PDF: `docs/forms/car/[path]`
- Schema: `packages/schemas/src/schemas.ts`
**Last Updated:** [date]

## Legend
| Symbol | Meaning |
|--------|---------|
| ✅ | Mapped | ⚠️ | Partial | ❌ | Gap | 📎 | Triggers form |

## Section N: [Title] (Page X)
| Para | Form Field | Schema Field | Status |
|------|-----------|--------------|--------|
```

End with Coverage Summary: fields mapped / total, percentage.

## FIELDS.md Format

```markdown
# Complete [ABBREV] Field Reference
**Source:** `packages/schemas/src/schemas.ts`
**Last Updated:** [date]

## [Category Name]
| Field | Type | Description |
|-------|------|-------------|
| `field_name` | type | What it captures |
```

Group by logical category, not form order.

## triggers.csv Format

```csv
trigger_field,trigger_value,action,target_form,target_form_name,notes
```

## Schema Conventions

- `z.string().optional()` for text
- `z.boolean().optional()` for checkboxes
- `z.number().optional()` for numbers
- `z.enum([...]).optional()` for multiple-choice
- `z.string().datetime().optional()` for dates
- All fields `.optional()`
- Comments: `// --- [ABBREV] Section X: Name ---`
- snake_case names, prefix with form abbrev when ambiguous

## Field Naming

- Suffixes: `_days`, `_date`, `_amount`, `_type`, `_name`, `_attached`
- Booleans: `is_`, `has_`, or descriptive (`seller_disclosure_provided`)

## Coverage Exclusions (OK to skip)

- Signature capture fields
- Page numbers / revision dates
- Standard legal boilerplate with no data entry
- Broker/agent signature blocks
