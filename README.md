# ready-answer-packs
Downloadable reference materials and content packs for Ready Answer.
# Ready Answer: downloadable content

This repository hosts the optional downloads for **Ready Answer**, a free, offline Bible study
app: the Greek and Hebrew interlinear packs and the study library, plus app videos. The app's
source code is not here.

- **Releases** hold the files, one release per content version (`packs-YYYY.MM.N`). A published
  release never changes. Each release's notes list every file with its SHA-256, and its
  `SHA256SUMS` and `LICENSES.md` are attached.
- **`channels/`** holds the download lists the app reads: `production.json` (reviewed, approved
  content) and `preview.json` (for testers; may include drafts). Each list names files at full
  addresses pinned to one release, with their size and SHA-256. The app checks every download
  against them before installing it.

## Licences

Each pack is converted and arranged from openly licensed sources. Full credits and terms are in
each release's `LICENSES.md`. In short:

- **Greek and Hebrew packs:** public-domain texts, with word alignments (Clear Bible, Inc.) and
  Hebrew grammar (MACULA Hebrew, Biblica, Inc.; Open Scriptures Hebrew Bible) under **CC BY 4.0**.
- **Study library:** adapted from the Aquifer Open Bible Dictionary and Open Study Notes (from
  Tyndale), Theographic Bible Metadata and OpenBible.info. The pack as a whole is licensed
  **CC BY-SA 4.0**: you may reuse it on the same terms.
- **Videos:** Ready Answer's own work; see the release notes.

Ready Answer is not affiliated with or endorsed by any of these sources.

## Reporting a problem

Open an issue naming the release and file.
