# public-signals-ledger

## Public download page

The static site catalogs CSV files from published GitHub Releases, with the newest release selected by default. Visitors can switch to older releases and files, inspect the original rows, select any columns, search all fields, filter tickers and the inclusive `entry_date` range, sort columns, and page through 25 rows at a time. Custom CSV downloads include all filtered rows across pages and the selected columns. The original CSV remains available unchanged. The interface is bilingual, with English as the default.

The publication evidence view lists attached allowlisted manifest, checksum, signature, and timestamp files. When a published hash is available, the page calculates SHA-256 for the original CSV and reports whether it matches that source. A matching hash confirms byte equality only; it does not establish a signature or verify the release process. Custom CSV files are derived and are not represented as retaining the original hash. Missing evidence is shown as unavailable, and the original download remains enabled.

To publish the site, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. The workflow deploys the root page on pushes to `page-implementation` or a manual dispatch targeting that branch. Runs targeting other branches are skipped; `main` does not deploy the site.

To make the data available to everyone, set the Pages visibility to **Public**. Only attach approved closed-signal data to published releases; the workflow copies their CSVs and allowlisted evidence files into the Pages artifact. Do not publish open signals. Review release attachments before publishing because Pages serves the copied files publicly.

After publishing a new release, run the workflow again to refresh the release catalog and its CSV/evidence copies. No database migration or external service is needed. The glossary and methodology content remain pending.
