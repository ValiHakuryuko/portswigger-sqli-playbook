# Lab Matrix

This matrix keeps the repo recruiter-friendly and study-friendly at the same time.

| Lab | Focus area | What it proves | Suggested artifact |
| --- | --- | --- | --- |
| 1 | Filter bypass | Basic input-to-query reasoning | One short note on initial confirmation |
| 2 | Login bypass | Auth flow analysis and session awareness | Screenshot of request flow or login state |
| 3 | Column count discovery | Systematic column inference | Brief note on how response behavior changed |
| 4 | String column identification | Data type reasoning | Short explanation of why one column reflected data |
| 5 | UNION data extraction | Extracting cross-table data safely in labs | Evidence screenshot plus remediation note |
| 6 | Multiple values in one column | Output shaping and response constraints | Note on why concatenation was needed |
| 7 | Oracle database fingerprinting | Database-specific adaptation | Small comparison note vs MySQL or PostgreSQL |
| 8 | MySQL or MSSQL fingerprinting | Alternate DB syntax awareness | One screenshot or text snippet showing fingerprint clue |
| 9 | Non-Oracle schema enumeration | Metadata-driven discovery | Table showing tables, columns, and final output path |
| 10 | Oracle schema enumeration | DB-specific metadata usage | Comparison note with non-Oracle lab flow |
| 11 | Boolean-based blind | Signal extraction from response differences | Evidence of true vs false response behavior |
| 12 | Error-based blind | Controlled error-oracle reasoning | Short note on why error behavior matters |
| 13 | Time-based confirmation | Response timing as a signal | Timing screenshot or summarized request timings |
| 14 | Time-based extraction | Full blind workflow discipline | Reflection note on performance and optimization |

## What To Add Over Time

- a `notes/` folder with one markdown file per lab
- consistent evidence naming like `lab-05-union-extraction.png`
- a short "defender note" in each lab note explaining the fix

## What To Avoid

- dumping unsorted notes into one README
- publishing tool output without explaining why it mattered
- relying on payload lists without showing reasoning
