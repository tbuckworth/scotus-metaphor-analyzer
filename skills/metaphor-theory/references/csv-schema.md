# CSV Output Schema

## Overview

Each row in the output CSV represents a single identified metaphor instance. The CSV uses 16 columns that capture the location, linguistic form, conceptual structure, and classification of each metaphor.

## Column Definitions

| # | Column Name | Type | Required | Description |
|---|---|---|---|---|
| 1 | `case_name` | string | yes | Short case name (e.g., "Brown v. Board of Education") |
| 2 | `case_citation` | string | yes | Standard legal citation (e.g., "347 U.S. 483 (1954)") |
| 3 | `justice` | string | yes | Authoring justice's last name (e.g., "Warren"). Use "Per Curiam" for unsigned opinions. |
| 4 | `opinion_type` | enum | yes | One of: `majority`, `concurrence`, `dissent`, `per_curiam` |
| 5 | `section_heading` | string | if available | The section or part heading, if the opinion uses them. Leave empty if none. |
| 6 | `paragraph_number` | integer | yes | Sequential paragraph number within the opinion (1-indexed). Approximate if exact count is uncertain. |
| 7 | `exact_quote` | string | yes | The metaphorical expression in its immediate sentential context. Include enough surrounding text (typically 1-2 sentences) to make the metaphor interpretable. Use double quotes and escape inner quotes. |
| 8 | `source_domain` | string | yes | The concrete/embodied domain from which the metaphorical meaning is drawn (e.g., "BUILDING", "WAR", "JOURNEY", "BALANCE/SCALE"). Use UPPER_CASE. |
| 9 | `target_domain` | string | yes | The abstract domain being understood metaphorically (e.g., "CONSTITUTION", "RIGHTS", "JUDICIAL_REASONING"). Use UPPER_CASE. |
| 10 | `conceptual_mapping` | string | yes | The conceptual metaphor in TARGET IS SOURCE format (e.g., "CONSTITUTION IS A BUILDING", "RIGHTS ARE POSSESSIONS"). |
| 11 | `custom_category` | enum | yes | One of the 10 custom taxonomy categories: `constitutional_architecture`, `rights_as_property`, `balancing_weighing`, `organic_living_document`, `boundary_line_drawing`, `journey_path`, `warfare_conflict`, `illumination_darkness`, `personification_of_law`, `other` |
| 12 | `classification` | enum | yes | One of: `deliberate`, `conventional`, `borderline` |
| 13 | `framework_used` | enum | yes | Which framework(s) identified this metaphor: `mipvu`, `cmt`, `custom`, `mipvu+cmt`, `mipvu+custom`, `cmt+custom`, `all` |
| 14 | `deliberateness_justification` | string | yes | Brief explanation of the deliberateness classification, citing specific criteria from Steen's DMT. For conventional: note why (e.g., "stock legal phrase, high-frequency in judicial register"). For deliberate: cite criteria (e.g., "novel extension, developed across 3 sentences"). For borderline: explain the uncertainty. |
| 15 | `rhetorical_function` | string | yes | What argumentative work the metaphor performs (e.g., "Frames constitutional text as authoritative command", "Heightens urgency of rights claim", "Presents judicial analysis as objective measurement"). 1-2 sentences. |
| 16 | `notes` | string | no | Optional. Use for: secondary custom categories, cross-framework disagreements, connections to other metaphors in the opinion, unusual or noteworthy features. |

## Formatting Rules

### General
- Use UTF-8 encoding
- Use standard CSV format (RFC 4180)
- First row is the header row
- One metaphor instance per row

### String Fields
- Wrap all string fields in double quotes
- Escape internal double quotes by doubling them (`""`)
- Preserve original spelling, capitalization, and punctuation in `exact_quote`
- Do not include line breaks within fields; replace with a space if necessary

### Enum Fields
- Use exactly the values specified (lowercase with underscores)
- `opinion_type`: `majority`, `concurrence`, `dissent`, `per_curiam`
- `custom_category`: `constitutional_architecture`, `rights_as_property`, `balancing_weighing`, `organic_living_document`, `boundary_line_drawing`, `journey_path`, `warfare_conflict`, `illumination_darkness`, `personification_of_law`, `other`
- `classification`: `deliberate`, `conventional`, `borderline`
- `framework_used`: `mipvu`, `cmt`, `custom`, `mipvu+cmt`, `mipvu+custom`, `cmt+custom`, `all`

### Naming Convention for Output Files
- Format: `{case-name-kebab-case}-metaphors.csv`
- Example: `brown-v-board-of-education-metaphors.csv`
- Multi-case summary: `all-cases-metaphors.csv`

## Example Row

```csv
"Brown v. Board of Education","347 U.S. 483 (1954)","Warren","majority","","12","Separate educational facilities are inherently unequal. To separate them from others of similar age and qualifications solely because of their race generates a feeling of inferiority as to their status in the community that may affect their hearts and minds in a way unlikely ever to be undone.","PHYSICAL_MARK","RACIAL_DISCRIMINATION","DISCRIMINATION IS A MARK/WOUND","illumination_darkness","deliberate","all","Extended metaphor: 'feeling of inferiority' and 'affect their hearts and minds' develop the psychological-wound source domain across two clauses, serving clear rhetorical purpose of making discrimination's harm tangible.","Frames segregation as causing lasting psychological injury, making the abstract harm of discrimination concrete and visceral.","Also fits rights_as_property (status in community as something affected/diminished)"
```

## Validation Checklist

Before finalizing CSV output, verify:
- [ ] Header row matches the 16 columns exactly
- [ ] All required fields are populated (non-empty)
- [ ] All enum fields use valid values
- [ ] `exact_quote` is properly escaped and contains enough context
- [ ] `conceptual_mapping` follows TARGET IS SOURCE format
- [ ] `deliberateness_justification` cites specific criteria (not just "seems deliberate")
- [ ] No duplicate rows (same exact_quote + same framework_used)
- [ ] File is valid CSV (parseable by standard tools)
