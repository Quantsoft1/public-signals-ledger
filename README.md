# public-signals-ledger

## Public download page

On each deployment, the workflow copies the `.csv` assets from published GitHub Releases into the Pages artifact. The site lets visitors preview each file, choose columns, search rows, and download a tailored CSV or the original. Draft releases are excluded.

To publish the site, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. The workflow deploys the root page on pushes to `page-implementation`.

To make the data available to everyone, set the Pages visibility to **Public**. Only attach approved closed-signal data to published releases; those CSV files will be served publicly with the site. Do not publish open signals.

After publishing new release data, deploy the `page-implementation` branch again to refresh the catalog and its CSV copies.
