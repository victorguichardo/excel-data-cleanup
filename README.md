# Excel / CSV Data Cleanup — Portfolio Sample

**Sample only.** Every customer in these files is fictional. No real client data is included.

## Files
- `messy-data-before.xlsx` — the raw list as received: duplicates, inconsistent
  capitalization, mixed phone formats, mixed date formats, stray spaces, blank fields.
- `cleaned-data-after.xlsx` — the same list cleaned and standardized, ready to import
  into a CRM, mailing tool, or database.

## Transformations applied
1. **Duplicates removed** — exact and near-duplicate rows (same email) collapsed to one
   record, keeping the most complete version.
2. **Names standardized** — trimmed extra spaces, consistent Title Case.
3. **Emails standardized** — lowercased, spaces removed; obviously invalid entries flagged
   in a `Notes` column instead of silently deleted.
4. **Phones standardized** — converted to a single format: `+1 (XXX) XXX-XXXX`.
5. **Dates standardized** — all signup dates converted to ISO `YYYY-MM-DD`.
6. **Cities/states normalized** — consistent spelling and two-letter state codes.
7. **Blanks handled** — missing values left blank and counted in the summary below,
   never invented.

## Summary (sample)
- Data rows before: 17 (16 customer rows + 1 blank separator row)
- Rows after: 12 unique customers
- Duplicates removed: 4 · Invalid emails flagged: 1 · Phones reformatted: 8 · Dates reformatted: 8

## How I work on a real project
You send the file; I return the cleaned file plus a short change summary like this one.
Your data stays confidential, and nothing is deleted without being reported.

## About the author
Victor Guichardo — IT Support & Systems Specialist (bilingual English/Spanish),
with a banking systems background in data reporting (SQL/MySQL) and administration.
