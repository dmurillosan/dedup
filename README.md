# Dedup

A self-hosted "NAS Organizer" web app: it reads every file on my family's NAS, finds exact duplicates, look-alike photos, junk and empty folders, sorts documents by what they are, recognises faces and trips, and proposes a tidier folder structure. Every change it suggests is previewed first and goes through its own Trash with undo.

![Dedup overview with storage bar and feature cards](screenshots/01-overview.png)
*Overview: file count, size and last scan, a storage bar by file type, and a card for each clean-up and organize feature with its headline number.*

## Overview

Our family NAS holds about 175,000 files and 1.5 TB collected over 25 years: phone backups copied three times, old laptop images, camcorder videos, scanned papers and tax returns in English and Spanish. Nobody knew what was where, a quarter of the space was duplicate copies, and important documents were buried in folders named after old computers.

Dedup is my answer. It scans the shares over SMB, compares every file and keeps the results in an index, so the views below open from that index instead of re-reading the disk. It is built to be safe for family data: nothing moves or gets deleted until I review a plan and confirm it, and removed files go to a recoverable Trash on the NAS first.

All screenshots below are from my real NAS. File, folder and people names are replaced with neutral placeholders (Person A, Person B, "Holiday Videos 2006" and so on), places are replaced, and every photo and face thumbnail is blurred. Folder locations are covered with grey bars, because they show how our personal files are organized.

This repository holds the documentation and pictures. The source code is not included.

## Architecture

```mermaid
flowchart LR
  nas[("Family NAS<br/>6 SMB shares, ~175k files")]
  subgraph node1["node1 (Tailscale-only)"]
    scan["Analysis pipeline<br/>scan, compare, photos,<br/>documents (OCR), faces"]
    index[("Index")]
    api["JSON API"]
    jobs["Confirmed actions<br/>move, trash, merge, organize"]
    scan --> index --> api
    api --> jobs
  end
  nas -->|"SMB, read"| scan
  jobs -->|"to recoverable Trash first"| nas
  api --> spa["Single-page web app"]
```

*Views open from the index, not the disk. Everything is processed on the server, and nothing moves or is deleted until I review a plan and confirm it.*

## Walkthrough

### Overview

*Pictured at the top of this page.*

The overview is the starting point: 364 GB of duplicates, 93,786 photos and videos ready for the timeline, 3,713 sensitive documents and 2,228 junk files, each a click away. The sidebar groups every tool into Library, Clean Up, Organize, Protect, Insights and History, and shows that the NAS and all six shares are connected.

### Dashboard

![Dashboard with KPI tiles and the disk space bar](screenshots/02-dashboard.png)
*Dashboard: disk used, duplicate copies, file count and data untouched for 5+ years, then where the disk space goes (names replaced).*

![Space by person: donut chart and duplicated-space bars per person](screenshots/03-dashboard-people.png)
*Space by person: how much each family member's folders take, how much of it is duplicated (striped), and what kind of files each person has (names replaced).*

![Tooltip on the space-by-person donut](screenshots/04-dashboard-tooltip.png)
*Every chart is interactive: pointing at a segment shows the exact size and share (names replaced).*

The dashboard answers "how is the NAS used?" in one page: space by person, duplicate space by file type and by share, space by file type and by share, the biggest file extensions, space by year last changed and a file-size histogram. Each chart can also be shown as a table.

### Search

![Search inside documents for the word warranty](screenshots/05-search-text.png)
*Search reads inside documents too: a search for "warranty" finds 143 files, each tagged with its document type (names replaced, folder locations hidden, document text hidden).*

![Search filtered to videos with copies, sorted by size](screenshots/06-search-filters.png)
*Filters narrow results by person, file type, document type, share, year, size and "only files with copies" (names replaced, folder locations hidden).*

Search is accent-insensitive ("medellin" finds "Medellín"), which matters for a bilingual family archive. Results can be selected and moved to a folder or to the Trash.

Some of the search capabilities were inspired by [Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx), the open-source document archive I also run in my homelab. It uses OCR to make scanned papers findable by the text inside them, not just by filename, and Dedup brings that idea to a whole NAS.

### Documents

![Document categories as tiles with counts and sizes](screenshots/07-documents.png)
*Documents: every PDF, Word, Excel and text file is read (English and Spanish, OCR for scans) and sorted into categories like Work & Career, School, Taxes, Bank & Finance and Immigration & IDs.*

![Search results for the Manuals & Guides category](screenshots/08-documents-category.png)
*Clicking a category opens Search filtered to that document type (names replaced, folder locations hidden).*

### Duplicates

![Duplicate sets with Keep suggestion and two extra copies selected](screenshots/09-duplicates.png)
*Duplicates: byte-for-byte identical files grouped into sets. Dedup marks the copy to keep (usually the one in an organized folder, or the oldest); "Select extras" ticks the rest (names replaced, folder locations hidden).*

The page leads with the total, 40,730 sets and 364 GB that can be freed, and can be filtered by type and minimum size. The keep rule is configurable in Settings with "prefer" and "avoid" path words.

### Similar photos

![Similar photo groups with blurred thumbnails](screenshots/10-similar-photos.png)
*Similar Photos: pictures that look the same but are not identical files (resized copies, WhatsApp re-sends, edits, burst shots), with three match levels (names replaced, photos blurred).*

### Junk and empty folders

![Junk file types and list of empty folders](screenshots/11-junk.png)
*Junk & Empty Folders: .DS_Store, ._ files, Office lock files, desktop.ini and Thumbs.db by type and size, plus 6,768 empty folders (names replaced, folder locations hidden).*

### Similar folders

![Compare dialog over the similar folders table](screenshots/12-similar-folders-compare.png)
*Similar Folders: folder pairs that hold the same or almost the same files, with a suggested folder to keep. Compare shows what is only in one side before any merge (names replaced, folder locations hidden).*

### Sort a folder

![Sort a Folder suggestions for an unorganized folder](screenshots/13-sort-a-folder.png)
*Sort a Folder: for every item inside a messy folder Dedup suggests Move (to a person's or family folder by type), Leave or Trash, with the reason and a destination I can change (names replaced, folder locations hidden).*

### People and faces

![People profiles built from folder names](screenshots/14-people.png)
*People: Dedup finds people's names in folder and file names, builds a profile for each with their biggest folders, supports aliases, and previews a tidier folder per person (names replaced, folder locations hidden).*

![Face groups waiting to be named, thumbnails blurred](screenshots/15-faces.png)
*Faces: 62,629 faces found in 25,515 photos, grouped by person and waiting to be named. Faces are detected on the server; no photo leaves it (faces blurred).*

### Events and trips

![Events grouped by date with places and blurred cover photos](screenshots/16-events.png)
*Events & Trips: photos grouped by when they were taken, with places looked up offline from GPS and trips marked when far from home (names and places replaced, folder locations hidden, photos blurred).*

### Photo timeline

![Photo timeline plan with counts, photos-per-year chart and move preview](screenshots/17-photo-timeline-plan.png)
*Photo Timeline: a preview plan that moves photos and videos into Year / Year-Month folders using the camera date, then the file name, then the file date, and sends copies already in the timeline to Trash (names replaced, folder locations hidden).*

### Phone backups and old projects

![Phone and camera backups with counts and duplicates elsewhere](screenshots/18-phone-backups.png)
*Phone Backups: camera rolls found on the NAS by device model, with how many of their photos already exist elsewhere (names replaced, folder locations hidden).*

![Old projects table with type, size and last change](screenshots/19-old-projects.png)
*Old Projects: code, design, video, music and 3D/CAD project folders untouched for years, ready to be zipped into Archive/Projects (names replaced, folder locations hidden).*

### Sensitive documents

![Sensitive documents table with category, language, confidence and keywords](screenshots/20-sensitive-documents.png)
*Sensitive Documents: legal, identity, immigration, tax, financial, medical and property documents found from file names, document text and OCR, with confidence and the keywords that matched (names replaced; previews, locations and matched keywords hidden).*

Everything is read locally on the server. "Move to Secure" files a document under `Secure/<Category>/` on the NAS while keeping its original folder path.

### Disk map and storage

![Disk map treemap with a hover tooltip](screenshots/21-disk-map.png)
*Disk Map: a WinDirStat-style treemap where every block is a file sized by the space it takes; hovering shows the folder path, size and how much of it has copies elsewhere (names replaced, folder locations hidden).*

![Disk map coloured by duplicates](screenshots/22-disk-map-duplicates.png)
*The same map coloured by duplicates: red blocks are files that have an identical copy somewhere else (names replaced, folder locations hidden).*

![Storage table by share and the largest files on the NAS](screenshots/23-storage.png)
*Storage: space by share and file type, drill-down by folder, and the largest files on the NAS (names replaced, folder locations hidden).*

### Settings

![Settings for OCR, timeline folder and keep rules](screenshots/24-settings.png)
*Settings: OCR for scanned documents, the default photo timeline folder, and the path words that decide which duplicate to keep (words hidden).*

## Safety model

- Every destructive action is a plan first: Sort a Folder, People, Photo Timeline and Similar Folders all show a preview with counts before anything moves.
- Removed files go to a `.dedup-trash` folder on their own share and can be put back; space is only freed when the Trash is emptied.
- Activity & Undo records every batch of changes so it can be reversed.
- Backup Check compares the NAS with a second backup NAS on my Tailscale network, file by file; copying only ever adds files to the backup.

## How it works

- **Hosting:** Dedup runs on `node1`, a separate Proxmox server, and I open it from my devices over Tailscale under its own tailnet name.
- **NAS access:** it reads the six NAS shares over SMB, one of them read-only, and shows their status in the sidebar.
- **Analysis:** a full analysis runs as a pipeline of stages with live progress and time estimates: scanning folders, quick-checking same-size files, confirming duplicates with a full compare, reading photo dates and fingerprints, reading documents (English and Spanish, with OCR for scans), finding faces in photos and grouping faces of the same person. A quick rescan picks up changes. GPS places are looked up offline, so locations never leave the server.
- **Web app:** a single-page app over a JSON API. Browsing reads from the index built by the analysis; changes (move, trash, merge, archive, secure, organize) are separate confirmed actions that run as background jobs, with progress in the toolbar.
- **Privacy:** documents, photos and faces are processed on the server only; nothing is uploaded to an outside service.

## Tech stack

Single-page web front end in plain JavaScript (canvas treemap, SVG charts) over a JSON API; SMB access to the NAS; full-compare duplicate detection; photo fingerprints for look-alikes; OCR in English and Spanish; face detection and grouping; offline reverse geocoding; Tailscale; Proxmox VE.
