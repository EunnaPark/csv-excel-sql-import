# CSV / Excel → SQL Server import with row-level checks

A one-click import tool that loads CSV or Excel files into SQL Server or Azure SQL, checks every row first,
and reports exactly what happened to every row.

> **Showcase repository.** This repo contains screenshots, sample inputs and real output from the tool.
> The source code is not public. It is delivered to clients as part of a project.

![Upload page and recent runs](docs/gallery/1-upload.png)

## Demo: 144,048 rows of public data

The tool was run on the Statistics Canada monthly retail price table (18-10-0245-01), loaded into an Azure SQL Database.

| Rows read | Loaded | Rejected | Time |
|---:|---:|---:|---:|
| 144,048 | 144,008 | 40 (empty price, with the reason for each row) | about 28 s |

![Run result: counts and row outcome](docs/gallery/2-result.png)

After loading, the tool checks that the database matches the file. Every check passed:

![Reconciliation checks and rejected rows by reason](docs/gallery/4-rejects-spare.png)

## What every run produces

| Output | What it is for |
|---|---|
| **Validation report** (text and JSON) | Rows read, valid, rejected, inserted, updated and unchanged, plus 5 checks proving every row is accounted for |
| **Rejected rows file** (CSV, opens in Excel) | The original row, untouched, with its row number and a plain-English reason, ready to send back to whoever made the file |
| **Run history** | Which file (SHA-256), when, which counts, which outcome |

**[Sample import report (PDF, 2 pages)](docs/sample-import-report.pdf)**: the 144,048-row run above as a
readable report, with the checks and the rejected rows.

Real output of a smaller demo run: [report.txt](docs/sample-output/report.txt), [report.json](docs/sample-output/report.json),
[rejected_rows.csv](docs/sample-output/rejected_rows.csv). The input files are in [`samples/`](samples/).

## Checks before anything is written

- Required values, numbers in the file's own format (`1,250.00` vs `1.149,00`), real dates, allowed currencies,
  price limits, duplicate keys, shifted columns.
- Every problem in a row is reported, not only the first, so the file can be fixed in one pass.
- Ambiguous values (is `12,75` 12.75 or 1275?) are rejected, never guessed.

## Safety

- **All or nothing.** One transaction per run. If a check fails, the database is left unchanged.
- **Safe to re-run.** Unchanged rows are not written. Importing the same file twice changes nothing.
- **No deletes.** A row missing from a file is left alone, so a partial file cannot wipe data.
- **Reconciliation before commit.** Row counts, a read-back of every loaded row, and a control total of prices must
  all match the file.
- **No passwords in files.** The database password is kept outside the program.

## Fits your files and your tables

- A new file layout (other column names, another sheet, header on row 3, comma decimals) is a settings change, not new code.
- Rows can go into your existing table with your own table and column names. Your table is never created or altered.
- Runs as a double-click Windows program with an upload page, as a scheduled job (Task Scheduler, cron), or as a REST API.

## Performance

100,000-row CSV on a laptop: first load 6.9 s, same file again 5.9 s (0 rows written), next file with almost every
price changed 9.9 s. Every reconciliation check passed.

## Built with

Java 17, Spring Boot, SQL Server / Azure SQL, Apache POI, Apache Commons CSV. 118 automated tests.

## Data and credits

- The supplier files in `samples/` and the supplier names are fictional, made up for this demo.
- Retail price data: Statistics Canada, Table 18-10-0245-01. Contains information licensed under the
  [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada).
