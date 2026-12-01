---
title: Import a library from another service
description: Move MangaBaka, Kototoro, Usagi or Aniyomi exports into Hyoukan, match each title to a source, and carry over progress, notes and tracking where available.
---

This tutorial takes a library export from another service and turns it into real, readable Hyoukan entries. You will prepare the export, match each title to a source, and check that its chapters, progress and tracking arrived as expected.

| | |
|---|---|
| **Time** | 15 minutes, plus one source match per entry |
| **Needs** | Hyoukan 2.0.0 or newer, a supported export, internet access and at least one configured source |
| **Ends with** | Source-backed library entries and a resumable record of what has been imported or skipped |

## What you'll build

An import starts as a list of **shells**: titles and metadata from the export, with no chapters to read. Each shell becomes a library entry only after you choose its source. That manual match is what connects an old library record to a working catalogue in Hyoukan.

This is not a backup restore. Use this tutorial for another service's export; use [Backup & sync](/hyoukan/guide/backup-sync/) to restore Hyoukan's own `.tachibk` snapshot.

## Before you start

| Check | Where | Expected |
|---|---|---|
| A safety backup exists | **More → Settings → Data and storage → Create backup** | A recent Hyoukan `.tachibk` file |
| Sources work | **Browse → Sources** or **Browse → Extensions** | At least one source that can find the titles you want to import |
| Tracker is connected (optional) | **Settings → Tracking** | The service used by the export shows "Logged in" |
| Export is on the device | Your Files app | The original `.json`, `.bk.zip` or `.tachibk` file, not a renamed or extracted copy |

Install and test sources before importing. Hyoukan searches the sources you already have; it does not infer or install the source named by another app. See [Sources & extensions](/hyoukan/guide/sources/) if the catalogue you need is missing.

> [!WARNING]
>
> Importing changes your library one entry at a time. Make the safety backup first, especially if you plan to import into a library that already contains the same titles.

## Step 1 — Export your old library

Choose the service that made your library. Keep the completed export file available in the same device or shared storage location for the next step.

### MangaBaka

1. Sign in to MangaBaka and open **Library → [Import / Export](https://mangabaka.org/my/library/import)**.
2. Under **Export to**, choose **MangaBaka** — described as "Everything, with the source ids for each series" — and download the JSON backup.

The current download has `schema_version: 2`; Hyoukan also accepts the older API shape. Keep the original file name, which normally contains `mangabaka` or `manga_baka`, so the format is easy to recognise.

The current site export does not include cover images. When you open its import session, Hyoukan can fetch missing covers from MangaBaka's public series endpoint.

### Kototoro

1. Open **Settings → Backup and restore → Backup**.
2. Choose where to save the generated `kototoro_<date>.bk.zip` file and wait for the backup to finish.

Hyoukan reads the Kotatsu-compatible library data, including source, URL, cover, author, genres, categories and last-read chapter. Those fields describe the import shells; the matching flow does not assign the old categories to new entries. Tracker accounts and app settings do not transfer.

### Usagi

1. Open **Settings → Backup and restore → Create data backup**.
2. Choose where to save the generated `usagi_<date>.bk.zip` file and wait for the backup to finish.

Usagi and Kototoro use compatible ZIP-of-JSON library backups, with the same carry-over limits in Hyoukan. You still need to enable Hyoukan's interoperability setting before picking the file.

### Aniyomi

1. Open **More → Data and storage → Create backup**.
2. Choose where to save the `.tachibk` file. This is the same route shown in Aniyomi's official [backup guide](https://aniyomi.org/docs/guides/backups).

Hyoukan accepts Aniyomi's gzip-compressed protobuf backup, including both manga and anime entries. Do not decompress the file or confuse it with a Hyoukan backup: it belongs in **Library imports**, not **Restore backup**.

> [!WARNING]
>
> Export files can contain private notes, reading history and, depending on the service, tracker or source settings. Treat them as sensitive even though Hyoukan does not import those accounts or upload the file.

## Step 2 — Enable the formats you need

MangaBaka JSON imports are always available. For Kototoro, Usagi or Aniyomi:

1. Open **More → Settings → Data and storage → Library interoperability**.
2. Turn on **Library interoperability**. It is off by default.
3. Return to **Data and storage** before opening **Library imports**.

The switch also reveals **Export to Kototoro** and **Export to Usagi**. Those buttons create backups for the other apps; they are not part of this import tutorial.

## Step 3 — Start an import session

1. Open **More → Settings → Data and storage → Library imports → Import a library export**.
2. On the **Library imports** screen, tap **Import file**. Once any browser download has finished, pick the export file itself rather than an extracted folder.
3. Wait while Hyoukan reads the file.
4. The new session opens with the export's file name and a list of pending entries.

Picking the same export again continues its existing session instead of creating a duplicate. Imported and skipped rows retain their state, and sessions survive an app restart.

> [!NOTE]
>
> Hyoukan accepts import files up to 256 MiB. A Kototoro or Usagi archive can have an opaque file name; the app also checks its contents when choosing an adapter.

## Step 4 — Match the first entry to a source

1. Under **Waiting for a source**, tap a pending row. Hyoukan searches your sources using the exported title.
2. Compare the results carefully. The same title can have different editions, languages or scanlation releases. Refine the query or source filter if the first search is too broad.
3. Optionally long-press a result to inspect its entry before choosing it.
4. Tap the correct result. The import dialog shows the source name and every applicable carry-over option, pre-checked:

| Option | What Hyoukan does |
|---|---|
| **Read progress up to chapter …** | Marks previously unread chapters at or below that number as read, but only when the source gives them recognisable chapter numbers |
| **Track with …** | Creates a local tracker row using the export's remote id, status, score and dates, where supported |
| **Note** | Copies the note from the export onto the library entry |

5. Clear any option you do not want, then tap **Import**.

Hyoukan fetches the entry and its chapter list from the chosen source, adds it to your library, and returns to the session with the row marked **Imported**. The source supplies the real entry's metadata and chapters; the export shell does not overwrite them.

**Track with …** appears only when the export contains a usable link for a tracker that is logged in. Importing that row does not upload anything. The next tracker refresh adopts the service's values, and an existing track for the same tracker is not replaced.

> [!TIP]
>
> Import one or two entries first. Check their editions, chapter numbering and tracking before working through the rest of the session.

## Step 5 — Work through the session at your own pace

- **Skip this entry** moves a row out of the pending list without adding it. Use **Move back to pending** to reconsider it.
- Long-press a row to open its original series URL in a browser when the export contains one.
- Leave the screen or close Hyoukan at any time. Return through **Settings → Data and storage → Library imports → Import a library export** and select the session.
- **Delete import session** removes the session's checklist but keeps entries already added to your library.

Moving an imported row back to pending does **not** remove the library entry that was already created. Treat that action as a checklist change, not an undo.

Categories, custom covers, downloads and volume progress do not come through this flow. Downloaded chapters must be fetched again from the chosen source.

## Check it worked

Pick one imported row and confirm all of the following:

- The session marks it **Imported**, and the title appears in your Hyoukan library.
- Opening the library entry shows details and a chapter list from the source you selected.
- Chapters up to the exported progress are read where their numbers could be recognised.
- Any copied note appears on the entry.
- If you selected tracking, the entry's tracking sheet shows the expected service without replacing an existing tracker row.
- Skipping alone does not add a title to the library, and skipped rows can be moved back to pending.
- Reopening **Library imports** after an app restart shows the same session and progress.

## If something goes wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| **That file is not a readable library export** | Interoperability is off, the file is the wrong format, it is over 256 MiB, or it is damaged | Enable the required adapters before opening the import screen; use the original completed export and try a fresh copy |
| Kototoro, Usagi or Aniyomi files are rejected | **Library interoperability** is off | Turn it on, then reopen **Library imports**; restart Hyoukan if the import screen was already open |
| **That export has no entries** | The file is valid but contains no supported library entries | Recreate the export with a non-empty library |
| A search returns nothing useful | The source is missing or offline, the query is too specific, or another edition has a different title | Test the source in Browse, broaden the query, change the source filter, or try another configured source |
| **Could not import this entry** | The selected source could not fetch the entry or its chapters | Try another result or source; a dead extension or removed series cannot be imported |
| **Track with …** is missing | The tracker is logged out or the export has no supported link for it | Log in under **Settings → Tracking** before opening the entry's source search |
| Read progress is incomplete | The source uses different or unrecognised chapter numbering | Check the chapter list and adjust progress manually rather than choosing an edition with different numbering |
| Categories, custom covers or downloads are missing | They are outside this import flow | Reassign categories and custom covers in Hyoukan and download chapters again from the source |
| A title looks right before import but has different details afterwards | The chosen source now supplies the real metadata | Expected; if it is the wrong edition, remove that library entry and match the shell to a better result |

## Where to go next

- [Library imports](/hyoukan/guide/library-imports/) — the adapters, session storage and carry-over rules in full.
- [Sources & extensions](/hyoukan/guide/sources/) — install and troubleshoot the catalogues used for matching.
- [Tracking](/hyoukan/guide/tracking/) — tracker logins, progress sync and existing-track behaviour.
- [Backup & sync](/hyoukan/guide/backup-sync/) — restore a Hyoukan backup instead of importing another service's library.
