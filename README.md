# LinupWeb
LinupWeb is a lightweight, deployable web application that enables git repository management to a local IndexDB via a browser. You can only pull public gits.


---

![LinupWeb](https://raw.githubusercontent.com/mdbench/LinupWeb/master/demo.png)

---

## What It Does

* **Repository Import & Batched Downloads**
  * Imports public GitHub and GitLab repositories over HTTPS as well as local or drag-and-drop `.zip` archives into browser IndexedDB
  * Downloads remote files in paced batches with a live progress bar showing file counts, percentage, and active path, writing records in IndexedDB batches to keep the UI responsive on large repositories
  * Pulls updates (`Update Repo`) for remote repositories and exports repositories into downloadable `.zip` archives (`Archive .ZIP`)
* **File Explorer & Fullscreen Read-Only Viewer**
  * Browses nested folders and files with sorting, text/tag filtering, custom repository/folder/file tags, and context menu actions (rename, tag, delete)
  * Opens files in a fullscreen read-only viewer supporting collapsible JSON node trees, color-coded `.env` and config files, Markdown with embedded HTML and relative images, HTML previews, CSV/TSV tables, images, PDFs, audio, video, text/code, and hex dumps for binary files
* **Telemetry & Metric Popups**
  * Displays live top-bar counters for IndexedDB payload size (`DB Used`), origin storage usage vs. quota (`Quota`), repository and file counts, and active cronjobs
  * Opens a detail modal when clicking any metric to explain what it measures and how origin storage differs from LinupWeb's database footprint
* **Git Info, Version Checkpoints, Cronjobs & Google Drive Sync**
  * Displays repository metadata, upstream commit logs (when available from remote fetches), and recorded version checkpoints
  * Runs per-repository scheduled fetch intervals (`Cronjobs`) that can save fetched payloads, generate a basic `dist/index.html` bundle, run a minimal WebAssembly check, or execute custom JavaScript actions
  * Supports optional Google Drive `.zip` archive listing, upload, and polling sync configured through the settings modal

## Due-Outs
- Add more cloud options.

## Want to contribute?
Send a pull request.