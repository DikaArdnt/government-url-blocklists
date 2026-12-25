# Contributing

Thanks for helping keep this list accurate. This repo collects official government and regulator blocklists that are available as a machine-readable dataset, an API, a documented restricted bulk export, or an official PDF/HTML list that needs manual extraction.

## Before you open a pull request

- Check that the source is official: a government body, a regulator, or a portal they publish on. Mirrors and scraped copies don't belong here.
- Search the README for the country and authority first. If the country is already listed, add the source to that entry instead of creating a second country entry.
- Keep each pull request focused on one source when possible.
- Accepted sources are bulk lists, APIs that expose the collection, documented restricted bulk datasets, and official PDF/HTML-only lists. Regulators, reporting portals, single-URL checkers and whitelists don't belong here. PDF/HTML sources go in their regional section and are marked as requiring manual extraction.

## Required information

Every entry must have:

- **Country**
- **Authority**: the body that publishes or maintains the list.
- **Category**: what the list covers (illegal gambling, piracy, sanctions, ...).
- **Format**: verified (CSV, JSON, XML, TXT, XLSX, PDF, HTML); mention encoding or delimiter when it matters.
- **Official source page**: the page that documents or hosts the dataset.
- **Direct download or API URL**: the file or endpoint itself.

Add what you know about:

- **Access restrictions**: CAPTCHA, JavaScript challenge, required headers, login, subscription.
- **Update frequency**: daily, weekly, monthly or irregular, and how to find the latest snapshot.
- **Legal scope**: the law or order behind the blocking, whether it is court-ordered, and whether the list is exhaustive.
- **Licensing and commercial use**: the terms, or `Unknown`.

Include the date you verified the source. If a host is unreachable or no dataset page exists, write `Source: Not available` instead of guessing a URL, and explain it in the notes.

## Single source for a country

Add a normal row to the regional table:

| Country | Authority | Category | Format | Source | Download |
|---|---|---|---|---|---|
| Country | Authority | Category | Format | [Page](https://example.gov/) | [CSV](https://example.gov/list.csv) |

## Multiple sources for the same country

Keep one entry per country and use a `<details>` block. Put the country name and source count in the summary:

```html
<details>
<summary>Country (2 sources)</summary>

| Authority | Category | Format | Source | Download |
|---|---|---|---|---|
| Authority A | Category | CSV | [Page](https://a.gov/) | [CSV](https://a.gov/list.csv) |
| Authority B | Category | JSON | [Page](https://b.gov/) | [JSON](https://b.gov/api) |

</details>
```

Keep the blank line after `<summary>` and before `</details>`, or GitHub will not render the table. Countries with a single source stay as ordinary rows.

## Country notes

Put country-specific notes below the regional table they belong to, under that region's `### Notes` heading. Don't put them inside the `<details>` block and don't collect them in a global notes section. Notes cover access quirks, update cadence, legal scope, what extraction a PDF/HTML source needs, and anything else needed to parse the list correctly.

Notes that don't belong to a region go in a general notes section. Licensing and commercial-use information stays in its own section.

## Machine-readable vs PDF/HTML-only

- CSV, JSON, XML, TXT and XLSX datasets go in the regional table for their country.
- Official PDF or HTML lists that need extraction or scraping go in the same regional table, under the same country. Keep the real format in the Format column and append `manual extraction`, e.g. `PDF (manual extraction)` or `HTML (manual extraction)`. Include the same metadata and describe the extraction work in the regional notes.
- Never imply that a PDF or HTML page provides a direct machine-readable bulk dataset: don't label it as a bulk download, and say in the notes that the list has to be parsed or scraped.
- If the country already has a machine-readable source, merge the PDF/HTML source into that country's existing entry, using the `<details>` layout above when the country ends up with more than one source.

## Avoiding duplicates

- A country can have several authorities. Add each source under the same country entry instead of adding the country again.
- If the same dataset is published on several portals, prefer the authority's own page and mention the mirror in the notes.
- If you can't tell whether a link is a new dataset or a new URL for an existing one, compare the file contents or checksum before adding it.

## Style

- Keep descriptions short and factual.
- Use `Unknown` for metadata you couldn't verify; don't fill gaps with guesses.
- Preserve URLs exactly as published.
- Don't reformat or reorder unrelated rows in the same pull request.
