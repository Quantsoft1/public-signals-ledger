# public-signals-ledger

## Public download page

The GitHub Pages site reads public GitHub Releases for this repository and links to their `.csv` assets. Attach the cumulative closed-signals CSV to each release; no data files are copied into the site.

To publish the site, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. The workflow deploys the root page on pushes to `page-implementation`.

The public repository should contain only approved closed-signal data and verification evidence. Do not publish open signals.
