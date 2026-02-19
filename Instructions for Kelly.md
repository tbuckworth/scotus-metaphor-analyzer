# Instructions for Kelly

This is a **Claude Code plugin** that analyses conceptual metaphors in Supreme Court opinions. It uses three frameworks — MIPVU, Lakoff & Johnson's Conceptual Metaphor Theory, and a custom 10-category legal-metaphor taxonomy — and produces structured CSV output.

The plugin is designed to be **iteratively improved**. The idea is:

1. You run it on a real opinion
2. You look at the CSV output and spot where it gets things wrong (missed metaphors, wrong classifications, bad categories, etc.)
3. You tell Claude what went wrong, and it improves the prompts/agents
4. You run it again and repeat

Each cycle should get the analysis closer to matching your expert judgement.

---

## Step 1: Install Claude Code

Claude Code is Anthropic's command-line AI tool. Install it with:

```bash
npm install -g @anthropic-ai/claude-code
```

You'll need Node.js 18+ installed first. If you don't have it, the easiest way on a Mac is:

```bash
brew install node
```

After installing, run `claude` once to authenticate — it will walk you through linking your Anthropic account.

Full docs: https://docs.anthropic.com/en/docs/claude-code

## Step 2: Clone This Repository

```bash
git clone https://github.com/tbuckworth/scotus-metaphor-analyzer.git
cd scotus-metaphor-analyzer
```

You should have received a GitHub collaborator invitation from Titus — accept that first so you can push changes back.

## Step 3: Add Your Opinion Files

Put the full text of each Supreme Court opinion you want to analyse into `data/opinions/` as plain text files:

```
data/opinions/obergefell-v-hodges.txt
data/opinions/dobbs-v-jackson.txt
```

Name them in kebab-case. The text should include the full opinion (majority + concurrences + dissents) since the pipeline analyses all of it.

## Step 4: Run the Analysis

Start Claude Code from inside the repo directory:

```bash
cd scotus-metaphor-analyzer
claude
```

Claude will automatically detect the plugin. You can then run:

```
/analyze-metaphors obergefell-v-hodges
```

Or to process everything:

```
/analyze-metaphors all
```

This kicks off the full pipeline: chunking the opinion, running three independent analysis frameworks in parallel on each chunk, deduplicating, and producing a CSV in `data/output/`.

To view a summary of existing results:

```
/metaphor-report obergefell-v-hodges
```

## Step 5: Review and Iterate

Open the CSV in Excel or Google Sheets and review the results against your own expert analysis. When you spot problems, tell Claude what went wrong. For example:

> "In paragraph 14, you classified 'the fabric of society' as conventional but I think it's deliberate because Kennedy is consciously extending the textile metaphor across three sentences."

> "You're missing a lot of the journey/path metaphors in the dissent. The taxonomy description might need to be more specific about what counts."

> "The MIPVU agent is flagging too many dead metaphors. Can you raise the threshold for what counts as metaphorically used in legal register?"

Claude will then modify the relevant agent prompts or reference files and you can run it again.

## Step 6: Save Your Changes

After Claude makes improvements, commit and push so the changes are saved:

```
/commit
```

Then push to GitHub so Titus can see what's changed:

```bash
git push
```

---

## Using Plan Mode

Claude Code has a feature called **plan mode** that is very useful for this kind of iterative work. When you ask Claude to do something non-trivial — like restructuring how an agent works, or changing the classification criteria — you should ask it to plan first.

### What plan mode does

Instead of immediately writing code/prompts, Claude will:

1. **Explore** the relevant files to understand the current state
2. **Design** an approach and write it up as a step-by-step plan
3. **Show you the plan** for approval before making any changes

This means you get to review and redirect before anything changes, which prevents Claude from going off in the wrong direction on a complex modification.

### How to use it

You can ask Claude to enter plan mode explicitly:

> "Plan how you would change the MIPVU agent to better handle dead metaphors in legal register"

> "I want to add a new custom category for 'foundation/construction' metaphors. Plan this out first."

Or Claude may enter plan mode on its own for complex tasks. Either way, you'll see the plan before any files are modified, and you can say things like:

> "That looks good, go ahead"

> "Actually, don't change the deduplicator — just modify the MIPVU agent"

> "I'd prefer approach B"

### Why it matters here

This plugin has a lot of interconnected parts (6 agents, reference files, CSV schema, commands). Changing one thing can affect others. Plan mode lets you and Claude think through the implications before making changes, which saves a lot of back-and-forth.

### Keyboard shortcut

You can also toggle plan mode with **Shift+Tab** at any time during a conversation.

---

## Project Structure

Here's what's in the repo and what each part does, so you know what to ask Claude to modify:

```
.claude-plugin/plugin.json    — Plugin manifest (you shouldn't need to edit this)

agents/
  chunk-extractor.md          — Splits opinions into ~800-word analysis chunks
  mipvu-analyst.md            — Bottom-up MIPVU + Deliberate Metaphor Theory analysis
  cmt-analyst.md              — Top-down Conceptual Metaphor Theory analysis
  custom-classifier.md        — Your 10-category rhetorical function classification
  deduplicator.md             — Merges findings from the three analysts
  csv-formatter.md            — Validates and writes the final CSV

commands/
  analyze-metaphors.md        — The main command that orchestrates the full pipeline
  metaphor-report.md          — Generates summary reports from existing CSVs

skills/
  metaphor-theory/
    SKILL.md                  — Core knowledge about the three frameworks
    references/
      mipvu-framework.md      — MIPVU procedure details and criteria
      cmt-framework.md        — Lakoff & Johnson framework and legal metaphor catalogue
      legal-metaphor-taxonomy.md — The 10-category custom taxonomy definitions
      csv-schema.md           — Column definitions for the output CSV

templates/
  csv-header.txt              — The CSV header row

data/
  opinions/                   — Put your opinion text files here
  output/                     — Analysis CSVs appear here
```

### What to modify when

| Problem | What to change |
|---|---|
| Missing metaphors | `agents/mipvu-analyst.md` or `agents/cmt-analyst.md` — make criteria more sensitive |
| Wrong classifications (deliberate/conventional) | `skills/metaphor-theory/references/mipvu-framework.md` — adjust deliberateness criteria |
| Wrong custom categories | `skills/metaphor-theory/references/legal-metaphor-taxonomy.md` — refine category definitions |
| Need a new category | `legal-metaphor-taxonomy.md` + update `custom-classifier.md` + update `csv-schema.md` |
| Too many false positives | The relevant analyst agent — raise the threshold or add exclusion criteria |
| Deduplication problems | `agents/deduplicator.md` — adjust merge logic |
| CSV format issues | `templates/csv-header.txt` + `skills/metaphor-theory/references/csv-schema.md` |
| Want different output | `commands/metaphor-report.md` — change the report template |

---

## Tips

- **Be specific** when telling Claude what's wrong. "Paragraph 23, you said X but it should be Y because Z" is much more useful than "the results aren't great."
- **Use real examples** from your opinions as test cases. The more concrete the feedback, the better Claude can adjust the prompts.
- **One thing at a time** — if you have multiple issues, fix them in separate iterations so you can tell what helped.
- There's a **fictional example opinion** in `data/opinions/hartwell-v-national-park-service.txt` you can use to test the pipeline before using your real data.
- The pipeline uses Opus-level agents for the analysis steps, which gives the best results but uses more API credits. If you want to experiment cheaply, you can ask Claude to switch agents to Sonnet.
