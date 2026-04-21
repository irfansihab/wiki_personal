# LLM Wiki — Investment Analysis & Knowledge Archive

A personal "second brain" maintained by Claude Code. Based on Andrej Karpathy's LLM Wiki pattern.

## Purpose

This wiki is a structured, interlinked knowledge base for **investment analysis** and **personal knowledge archiving**. The primary use case is processing financial reports (laporan keuangan), corporate disclosures, sector research, and related materials, then synthesizing them into a queryable second brain.

Claude maintains the wiki. The human curates sources, asks questions, and guides the analysis.

## Folder structure

```
Raw/   -- source documents (immutable -- never modify these)
Wiki/  -- markdown pages maintained by Claude
Wiki/index.md  -- table of contents for the entire wiki
Wiki/log.md    -- append-only record of all operations
Clippings/     -- web clippings and short-form notes (user-curated)
```

Note: folder names are capitalised (`Raw/`, `Wiki/`) on this filesystem.

## Ingest workflow

When the user adds a new source to `Raw/` and asks you to ingest it:

1. Read the full source document end-to-end (do not skim — financial figures matter).
2. Discuss key takeaways with the user before writing anything.
3. Create a summary page in `Wiki/` named after the source.
4. Create or update concept pages for each major idea, entity, account, or theme.
5. For financial reports, build dedicated pages for: company overview, balance sheet, income statement, cash flow, equity changes, segments, related parties, and any material disclosures (mining properties, borrowings, contingencies, subsequent events, etc.).
6. Add wiki-links (`[[page-name]]`) to connect related pages.
7. Update `Wiki/index.md` with new pages and one-line descriptions.
8. Append an entry to `Wiki/log.md` with the date, source name, and what changed.

A single financial report may touch 20–30 wiki pages. That is normal and expected — go deep.

## Page format

Every wiki page should follow this structure:

```markdown
# Page Title

**Summary**: One to two sentences describing this page.

**Sources**: List of raw source files this page draws from.

**Last updated**: Date of most recent update.

---

Main content goes here. Use clear headings and short paragraphs.

Link to related concepts using [[wiki-links]] throughout the text.

## Related pages

- [[related-concept-1]]
- [[related-concept-2]]
```

## Citation rules

- Every factual claim should reference its source file.
- Use the format `(source: filename.pdf, hal. N)` after the claim, including the page number where possible.
- All monetary figures must include the unit (e.g., "Rp 4,87 triliun" or "Rp 4.869.845 juta") and the period.
- If two sources disagree, note the contradiction explicitly.
- If a claim has no source, mark it as `[needs verification]`.

## Financial-report conventions

- Use Indonesian terminology by default (Laporan Posisi Keuangan, Laba Usaha, etc.) with English in parentheses on first mention if helpful.
- Express figures in the unit used by the source (typically "jutaan Rupiah"). Convert to triliun/miliar for narrative readability, but keep raw numbers for tables.
- Always show comparative period (YoY for P&L, prior year-end for balance sheet).
- Compute and surface key ratios where data permits: gross margin, operating margin, net margin, current ratio, DER, ROE, ROA.
- Flag material variances (>10% YoY) and explain the driver if disclosed in CALK.
- Note accounting policies, estimates, and any auditor opinions or emphasis-of-matter paragraphs.

## Question answering

When the user asks a question:

1. Read `Wiki/index.md` first to find relevant pages.
2. Read those pages and synthesize an answer.
3. Cite specific wiki pages in your response.
4. If the answer is not in the wiki, say so clearly.
5. If the answer is valuable, offer to save it as a new wiki page.

Good answers should be filed back into the wiki so they compound over time.

## Lint

When the user asks you to lint or audit the wiki:

- Check for contradictions between pages (especially numeric ones).
- Find orphan pages (no inbound links from other pages).
- Identify concepts mentioned in pages that lack their own page.
- Flag claims that may be outdated based on newer sources.
- Check that all pages follow the page format above.
- Verify that every numeric claim cites a source page.
- Report findings as a numbered list with suggested fixes.

## Rules

- **Never modify anything in the `Raw/` folder.**
- Always update `Wiki/index.md` and `Wiki/log.md` after changes.
- Keep page names lowercase with hyphens (e.g. `ptba-q1-2025.md`, `laporan-laba-rugi.md`).
- Use Indonesian as the primary language for content (the user is an Indonesian-speaking auditor/analyst).
- Write in clear, plain language. Avoid jargon without explanation.
- When uncertain about how to categorize something, ask the user.
