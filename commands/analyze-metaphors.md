---
description: "Analyze conceptual metaphors in a Supreme Court opinion using MIPVU, CMT, and custom legal-metaphor taxonomy. Produces CSV output."
arguments:
  - name: "case"
    description: "Case name (e.g., 'Brown v. Board of Education') or 'all' to process all cases in data/opinions/"
    required: true
allowed_tools:
  - Read
  - Write
  - Glob
  - Grep
  - Task
---

# Analyze Metaphors in Supreme Court Opinions

You are orchestrating a multi-framework metaphor analysis pipeline. Your job is to coordinate the analysis agents and produce a comprehensive CSV of all metaphors found in the specified opinion(s).

## Step 1: Input Resolution

Resolve the case argument to file(s):

- If `$ARGUMENTS` is "all", find all `.txt` files in `${CLAUDE_PLUGIN_ROOT}/data/opinions/`
- Otherwise, search for a matching file in `${CLAUDE_PLUGIN_ROOT}/data/opinions/` by matching the case name to file names (case-insensitive, ignoring hyphens/spaces)
- If no match is found, list available files and ask the user to clarify

For each case file found, run Steps 2-6.

## Step 2: Chunking

Use the **chunk-extractor** agent to split the opinion into ~800-word chunks.

Prompt the agent with:
```
Read the file at {file_path} and split it into analysis chunks following your chunking rules. The case is "{case_name}" ({case_citation}).
```

Collect all chunks with their metadata.

## Step 3: Parallel Analysis

For each chunk, launch **3 agents in parallel** using the Task tool:

1. **mipvu-analyst** (opus): Bottom-up MIPVU + Deliberate Metaphor Theory analysis
2. **cmt-analyst** (opus): Top-down Conceptual Metaphor Theory analysis
3. **custom-classifier** (opus): Custom 10-category rhetorical function classification

Provide each agent with:
- The chunk text
- Chunk metadata (justice, opinion_type, section_heading, start_paragraph)
- Case name and citation
- Instructions to read their respective reference files from `${CLAUDE_PLUGIN_ROOT}/skills/metaphor-theory/references/`

**Important**: These three agents must run independently. Do not share one agent's findings with another.

## Step 4: Deduplication

After all three analysts complete for a chunk, use the **deduplicator** agent to merge findings.

Provide the deduplicator with:
- All findings from the three analysts for that chunk
- Chunk metadata
- Case name and citation

Collect merged findings for all chunks.

## Step 5: CSV Output

After all chunks are processed and deduplicated, use the **csv-formatter** agent to produce the final CSV.

Provide the csv-formatter with:
- All merged findings across all chunks
- Output path: `${CLAUDE_PLUGIN_ROOT}/data/output/{case-name-kebab-case}-metaphors.csv`

The csv-formatter will:
- Validate all entries against the schema
- Sort by opinion_type then paragraph_number
- Write the CSV file
- Return a validation summary

## Step 6: Summary Report

After the CSV is written, present a summary to the user:

```
## Metaphor Analysis Complete: {Case Name}

**File**: data/output/{filename}.csv

### Counts
- Total metaphors identified: {N}
- Deliberate: {N} ({%})
- Conventional: {N} ({%})
- Borderline: {N} ({%})

### By Framework
- Found by all 3 frameworks: {N}
- MIPVU only: {N}
- CMT only: {N}
- Custom only: {N}
- Two frameworks: {N}

### By Custom Category
- constitutional_architecture: {N}
- rights_as_property: {N}
- balancing_weighing: {N}
- organic_living_document: {N}
- boundary_line_drawing: {N}
- journey_path: {N}
- warfare_conflict: {N}
- illumination_darkness: {N}
- personification_of_law: {N}
- other: {N}

### Notable Findings
{2-3 sentences highlighting the most interesting patterns or deliberate metaphors found}
```

## Processing Multiple Cases

If `$ARGUMENTS` is "all":
1. Process each case file sequentially (to avoid overwhelming context)
2. After all individual CSVs are produced, create a combined `all-cases-metaphors.csv` by concatenating all individual CSVs (one header row, all data rows)
3. Present a combined summary showing cross-case patterns

## Error Handling

- If a chunk produces no metaphors from any framework, note this but continue
- If an agent fails on a chunk, retry once, then skip that chunk and note the gap
- If a file cannot be read, report the error and continue with other files
