UP Board (UPMSP) Class 10 - Additional Unique Papers from UPBoardHub
=====================================================================

Source platform : UPBoardHub (https://upboardhub.app)
Collection      : Class 10 only, exam years 2022-2027
Kept subjects   : Hindi (801), Prarambhik Hindi / Elementary Hindi (802), English (817),
                  Sanskrit (818), Mathematics (822), Science (824), Social Science (825)
Unavailable     : Pali (819) - no UPBoardHub subject page / no papers listed
Destination     : /sdcard/Download/UP-Board-Papers/Class 10th UPBoardHub Papers 2022-2027

START HERE
----------
Open index.html in Chrome for the interactive offline library:
  - search by subject, code, exam year, set, tag or paper type
  - filter by subject, exam year and paper type
  - preview page 1 with metadata, SHA-256 and source links
  - save a local shortlist with the star button (browser localStorage)
  - browse the visual guide and subject contact sheets inside the page
  - open the full PDF with one tap

Open pyq-2022-2026/index.html for the Class 10 PYQ 2022-2026 dashboard
(year-wise and chapter-wise view of all 187 allowed-subject papers with
official syllabus PDFs).

TOTALS
------
PDF files       : 72
Total bytes     : 11320098 (10.80 MB)
By type         : board=12, model=14, half_yearly=33, pre_board=13
By year/type    : 2022-board=1, 2023-board=5, 2024-board=2, 2025-board=4, 2025-model=7,
                  2026-half_yearly=33, 2026-model=7, 2027-pre_board=13
By subject      : 801 Hindi,12; 802 Prarambhik Hindi (Elementary Hindi),2; 817 English,10;
                  818 Sanskrit,10; 822 Mathematics,11; 824 Science,10; 825 Social Science,17

FOLDER CONTENTS
---------------
index.html              Interactive offline dashboard (metadata embedded, works from file://)
index.csv               One row per PDF, 17 metadata columns, 72 data rows
manifest.json           Full metadata, counts, exclusions, assets and integrity checks
checksums.sha256        Standard SHA-256 lines for all 72 PDFs (72 lines)
README.md               Formatted guide with embedded visual guide images
README.txt              This plain-text guide
72 x *.pdf              Unique question papers, flat at the top level
images/01-collection-overview.png
images/02-selection-pipeline.png
images/03-how-to-use.png
images/04-subject-year-matrix.png
images/05-filename-anatomy.png
images/thumbs/01.jpg ... 72.jpg       First-page thumbnails in manifest.files order
images/contact-sheets/                Seven subject contact sheets (JPG)

PAPER TYPE NOTES
----------------
board       : UP Board Class 10 board exam papers with printed set code
              (AS, DL, DN, DP, DS, FD, HP, IY, CW, CT, CS, CV).
model       : Model papers. 7 are labelled 2025 (session 2024-25) and 7 are labelled 2026
              (session 2025-26).
half_yearly : Half-yearly / half-yearly exam papers labelled 2026
              (sessions 2025-26 and 2026-27 present).
pre_board   : Pre-board papers labelled 2027 (session 2026-27).

FILENAME PATTERN
----------------
UP Board Class 10 <Subject> <Paper Type> <Exam Year> (<Tag>).pdf

The original source title and tag are preserved in index.csv and manifest.json.
Only characters awkward on Android filesystems (/ : ? * " < > |) are replaced by '-'.

DEDUPE / SELECTION SUMMARY
--------------------------
- UPBoardHub directory scan across 7 available subjects, 2022-2027: 261 items in allowed subjects.
- 179 items skipped before download because their board-paper identity (subject code + set + year)
  was already present in the existing PYQ archive (Class 10th PYQ 2022-2026).
- 82 remaining candidates downloaded from the public PDF endpoint:
  https://upboardhub.app/api/public/pdf/{uuid}
- Every downloaded PDF was SHA-256 hashed and compared against every PDF already under
  /sdcard/Download/UP-Board-Papers (PYQ year-wise, PYQ subject-wise, official UPMSP model folder
  and the raw "up board" folder): 242 existing archive hashes, 0 byte-identical matches,
  0 internal hash duplicates.
- Content/text review removed 10 items from the 82 candidates, leaving 72 unique papers:
    * 9 model papers labelled 2027: 7 duplicate the existing official UPMSP Class 10 Model Papers
      2026-27 folder (session 2026-27; extracted text Jaccard ~1.00), 1 is a Class 12 English
      model paper (100 Marks), and 1 is a duplicate Social Science 2027 model paper.
    * 1 Maths "Board Exam Paper 2025 (70 Marks)" (slug up-board-class-10-maths-board-exam-2025-7):
      rendered page 2 matches existing archive "822 BV 2025" questions 1-6 exactly, so it was
      excluded as the same paper/identity even though PDF bytes and scan layout differ.
- Near-duplicate text review of the remaining 72 found no other duplicate sets. One Hindi pair
  (Half-Yearly 2026 session 2025-26 vs Half-Yearly 2026 Set A) has moderate token overlap but
  different session/set and page counts (6 vs 4 pages), so both are distinct papers.
- Model papers labelled 2025 (session 2024-25) and 2026 (session 2025-26) are kept because their
  sessions differ; the 2027 UPBoardHub models were dropped because they duplicate the existing
  official 2026-27 session model folder.

METADATA FILES
--------------
index.csv    : columns filename, title, subject, subject_code, exam_year, session, paper_type,
               set_code, tag, pages, bytes, sha256, source_platform, source_url, pdf_url,
               api_uuid, api_filename.
manifest.json: full machine-readable metadata, counts, exclusions, dedupe summary, asset map
               (visualGuide, thumbnails, contactSheets, dashboard) and integrity results.
Session column: taken from the paper title/PDF text where explicit; for board, model and pre-board
               papers a missing session is filled from the standard exam session (year-1 to year).
               Half-yearly 2026 papers with no explicit session are left blank rather than guessed.

VISUAL GUIDE
------------
01-collection-overview.png  : 72 PDFs, 7 subjects, 4 types, 10.80 MB, year coverage.
02-selection-pipeline.png   : 261 listed -> 179 identity skips -> 82 downloaded -> 10 excluded -> 72.
03-how-to-use.png           : dashboard, CSV, JSON and checksum workflows.
04-subject-year-matrix.png  : subject x exam year counts with paper-type colour markers.
05-filename-anatomy.png     : how to read the filename pattern and tags.

INTEGRITY
---------
All PDFs are valid "%PDF-" files. Bytes, pages and SHA-256 values are recorded in index.csv and
manifest.json, and checksums.sha256 contains standard lines for all 72 PDFs. Verified after
writing the final folder: 72 PDFs, 0 mismatches, 0 archive hash collisions, 0 internal duplicates.
Verify with: sha256sum -c checksums.sha256   (72 lines ending in OK)

Generated: 2026-12-20T01:05:27.999Z (original selection build)
Enhanced : dashboard, visual guide, contact sheets, checksums and README added in place.
