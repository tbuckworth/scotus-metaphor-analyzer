---
description: "Generate a summary report from existing metaphor analysis CSV files."
arguments:
  - name: "case"
    description: "Case name to report on, or 'all' for a cross-case summary"
    required: true
allowed_tools:
  - Read
  - Glob
  - Grep
---

# Metaphor Report

Generate a summary report from previously produced metaphor analysis CSV files in `${CLAUDE_PLUGIN_ROOT}/data/output/`.

## Step 1: Find CSV Files

- If `$ARGUMENTS` is "all", find all `*-metaphors.csv` files in `${CLAUDE_PLUGIN_ROOT}/data/output/`
- Otherwise, find the matching CSV for the specified case name
- If no CSV found, inform the user they need to run `/analyze-metaphors` first

## Step 2: Parse CSV Data

Read each CSV file and parse the data. For each row, extract:
- `classification` (deliberate/conventional/borderline)
- `custom_category` (the 10-category taxonomy)
- `framework_used` (which frameworks identified it)
- `source_domain` and `target_domain`
- `justice` and `opinion_type`

## Step 3: Generate Report

### For a Single Case

```
## Metaphor Analysis Report: {Case Name}
**Citation**: {citation}
**Source file**: data/output/{filename}.csv

### Overview
- Total metaphors: {N}
- Deliberate: {N} ({%})
- Conventional: {N} ({%})
- Borderline: {N} ({%})

### Classification by Custom Category

| Category | Total | Deliberate | Conventional | Borderline |
|---|---|---|---|---|
| constitutional_architecture | {N} | {N} | {N} | {N} |
| rights_as_property | {N} | {N} | {N} | {N} |
| balancing_weighing | {N} | {N} | {N} | {N} |
| organic_living_document | {N} | {N} | {N} | {N} |
| boundary_line_drawing | {N} | {N} | {N} | {N} |
| journey_path | {N} | {N} | {N} | {N} |
| warfare_conflict | {N} | {N} | {N} | {N} |
| illumination_darkness | {N} | {N} | {N} | {N} |
| personification_of_law | {N} | {N} | {N} | {N} |
| other | {N} | {N} | {N} | {N} |

### Top Conceptual Mappings
{List the 5 most frequent conceptual_mapping values with counts}

### Most Common Source Domains
{List the top 5 source_domain values with counts}

### Framework Agreement
- Identified by all 3 frameworks: {N} ({%})
- By 2 frameworks: {N} ({%})
- By 1 framework only: {N} ({%})

### By Opinion Section
| Justice | Opinion Type | Total Metaphors | Deliberate |
|---|---|---|---|
{one row per justice/opinion_type combination}

### Notable Deliberate Metaphors
{List the 3-5 most interesting deliberate metaphors with their exact quotes, conceptual mappings, and justifications}

### Cross-Framework Disagreements
{List instances where frameworks disagreed on classification, with brief explanation}
```

### For "All" Cases (Cross-Case Summary)

Include everything above for each individual case, plus an additional section:

```
## Cross-Case Comparative Analysis

### Metaphor Density
| Case | Total Metaphors | Per 1000 Words | Deliberate Rate |
|---|---|---|---|
{one row per case, sorted by metaphor density}

### Category Distribution Across Cases
{Table showing custom_category counts per case}

### Shared Conceptual Mappings
{Conceptual mappings that appear in 3+ cases, with case-specific counts}

### Case-Specific Patterns
{2-3 sentences per case highlighting what makes its metaphor usage distinctive}

### Research Observations
{3-5 observations about patterns across cases that may be relevant for the dissertation/research}
```

## Error Handling

- If a CSV file is malformed, report which rows had issues and skip them
- If no CSV files exist, direct the user to run `/analyze-metaphors` first
