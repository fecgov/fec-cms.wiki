The new regulations search displays Explanation and Justification (E&J) records
from [`fec/legal/data/regulation-history.json`](https://github.com/fecgov/fec-cms/blob/develop/fec/legal/data/regulation-history.json). A Django management command builds
this file from the published FEC citation indexes and conversion tables. Updates
require a manual import, review, and application deployment.

## 1. Update the source pages (Content team)

In the CMS, update and publish the affected [E&J citation-index page](https://www.fec.gov/legal-resources/regulations-and-rulemakings/explanations-and-justifications/explanations-and-justifications-citation-index/):

1. Enter the relevant regulation citation, subsection, subject, and four-digit year. Make sure to keep the existing table structure: citation, subsection, subject, year.
1. Link the **year** to the E&J document. The importer reads the link in that cell and without one, it links readers to the citation index page.
1. If a citation changed, update the corresponding [conversion table's](https://www.fec.gov/legal-resources/regulations-and-rulemakings/explanations-and-justifications/appendix-e-j-s/) current citation, subsection, and previously cited-at fields. Preserve any explicit “no E&J available” note for an earlier citation if applicable.
1. Notify the website engineering team so that they can re-run the E&J importer to update the regulations search.

The importer reads published pages on **www.fec.gov**, so draft or staging edits will not appear in the import. If a source citation index or conversion table page is added or its URL changes, update `CITATION_INDEX_URLS` or `CONVERSION_TABLE_URLS` in `fec/home/management/commands/import_regulation_history.py`.

## 2. Rebuild the index (Website engineering team)

Use a configured `fec-cms` development environment with its Python dependencies
and environment variables loaded. From the repository root:

```sh
cd fec
python manage.py import_regulation_history --dry-run
```

Check the updated section, E&J event, and/or redesignations for unexpected changes. The dry run fetches all configured pages without writing a file. Once the totals look good, generate the replacement index and return to the root:

```sh
python manage.py import_regulation_history
cd ..
git diff -- fec/legal/data/regulation-history.json
```

Each import rebuilds the **entire index**. Review additions, changes, removals, and document links, including records outside the section you updated. An HTTP success alone does not guarantee complete data if a source table's markup changed. If updates are needed, make corrections in the citation index and/or conversion tables pages only and reimport; manual JSON edits will be overwritten by the next import.

Run the pytests using the project's Python environment at the root of the project:

```sh
pytest
```

Commit the reviewed JSON and any importer URL list changes (if any), submit a pull request, and deploy through the normal release process. After deployment, check the affected pages and open their document links.

## PDF-only changes

Replacing a PDF at the **same URL**, with no displayed metadata changes, does not require an index import. Changing its URL, citation, subject, or year requires updating the citation index and/or conversion table pages, rebuilding the index, and deploying the reviewed file.

# eCFR fallback plan
If the eCFR is unavailable, we'll keep regulation browsing and text available by using the published Title 11 XML snapshot in the CMS documents: https://www.fec.gov/resources/cms-content/documents/title-11-2026-12-15.xml

## Refresh the published snapshot

1. On a machine that can reach eCFR, open
   https://www.ecfr.gov/api/versioner/v1/titles.json and locate Title 11
   (`number: 11`). Use its `up_to_date_as_of` value as the requested date.
2. Download the complete title for that date, without section or part filters.
   For example: https://www.ecfr.gov/api/versioner/v1/full/2026-12-15/title-11.xml
3. Save the original response as `title-11-YYYY-MM-DD.xml`, using the API date,
   and upload it to the CMS S3 documents location. Keep older dated uploads. The filename date supplies the date shown in the outage notice.
4. Set `ECFR_SNAPSHOT_URL` to the new file's exact published URL and restart
   the CMS. The URL should be like this: "https://www.fec.gov/resources/cms-content/documents/title-11-YYYY-MM-DD.xml". The application reads only the configured public URL.
