# Library import tutorial design

## Goal

Add one end-to-end tutorial that helps a reader move a library from MangaBaka, Kototoro, Usagi or Aniyomi into Hyoukan 2.0.0. The tutorial complements the existing Library imports reference instead of repeating its full format and storage details.

## Content structure

Create `wiki/tutorials/import-a-library.md` with the established tutorial frontmatter and summary table. Cover:

1. The finished result and the important distinction between a library import and a backup restore.
2. Prerequisites: a current Hyoukan backup, usable sources, optional tracker logins, and the export file.
3. Service-specific export preparation for MangaBaka, Kototoro, Usagi and Aniyomi. Use only steps confirmed by official service documentation or source, and identify version-dependent instructions where necessary.
4. Hyoukan preparation: enable **Settings → Data and storage → Library interoperability** for Kototoro, Usagi and Aniyomi; MangaBaka remains available without it.
5. The shared import flow: choose the file, inspect the resumable session, match each shell to a source, select applicable progress/tracking/note options, and import.
6. Session management: skip, move back to pending, resume, open an original series URL, and delete a session without deleting imported library entries.
7. Observable checks for library membership, source metadata and chapters, read progress, and local tracker links.
8. A troubleshooting table for disabled adapters, rejected or empty files, wrong search results, failed source fetches, missing tracking options, and expectations for categories/downloads/metadata.
9. Links to Library imports, Sources & extensions, Tracking, and Backup & sync.

## Site integration

- Add the page to the Tutorials section of `tools/wiki-nav.json`.
- Add it to the table in `wiki/tutorials/index.md`, including time, requirements and outcome.
- Add a tutorial link to `wiki/guide/library-imports.md`.
- Regenerate `hyoukan/` with `node tools/build-wiki.mjs`; never edit generated files directly.

## Verification and constraints

- Verify Hyoukan labels and behaviour against upstream commit `4e72a5147080302fb8be61dfcac0e422f9b7001c`, the current wiki review cursor.
- Verify external-service export steps against primary sources and avoid inventing menu labels.
- Use British spelling, sentence-case headings, existing callout syntax and existing tutorial style.
- Do not change the documented version or upstream review cursor: this documents already-reviewed behaviour.
- Inspect the build diff, confirm the new page appears in generated HTML, navigation, search index and sitemap, and check that no unrelated generated page changed unexpectedly.
