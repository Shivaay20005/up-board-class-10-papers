# UP Board (UPMSP) Class 10 PYQ 2022-2026 — Year-wise & Chapter-wise

Searchable offline library of **187 UP Board Class 10 previous-year question papers** across **8 allowed subjects** and **5 exam years (2022-2026)**. Open [`index.html`](index.html) in a browser; it works offline once the folder is downloaded.

## What is inside

- **Year-wise view** — sections for 2026, 2025, 2024, 2023 and 2022, each grouped by subject with direct PDF links and a one-tap jump to that subject's chapter-wise view.
- **Chapter-wise view** — subject → unit/group (with marks) → chapter navigation built from the official UPMSP Class 10 syllabus (session 2026-27). Every chapter opens all papers of its subject, grouped by exam year, because each paper is full-syllabus.
- **All papers** — search, subject/year filters, sorting, saved shortlist (localStorage), page-1 preview modal with SHA-256 and file path, direct PDF open.
- **Visual guide & contact sheets** — 5 infographics and 8 subject contact sheets.
- **Official syllabus PDFs** — bundled in `syllabus/` and linked from each subject panel.
- **Subject-wise PYQ analysis (HTML + TXT)** — open [`analysis.html`](analysis.html) for the styled, searchable version; raw text is [`UP_Board_Class10_PYQ_2022-2026_SubjectWise_Analysis.txt`](UP_Board_Class10_PYQ_2022-2026_SubjectWise_Analysis.txt). Both cover exam pattern, marks split, syllabus weightage, OCR topic-frequency, must-study list and actual board wording for all 187 papers (2022-2026) across the 8 subjects.

## Coverage

| Exam year | Papers |
|---|---|
| 2026 | 36 |
| 2025 | 39 |
| 2024 | 40 |
| 2023 | 35 |
| 2022 | 37 |

| Code | Subject | Papers | Chapters | Units/Groups | Official syllabus PDF |
|---|---|---|---|---|---|
| 801 | Hindi | 35 | 44 | 8 | syllabus/801-hindi-syllabus-2026-27.pdf |
| 802 | Elementary Hindi | 2 | 30 | 6 | syllabus/802-elementary-hindi-syllabus-2026-27.pdf |
| 817 | English | 33 | 40 | 6 | syllabus/817-english-syllabus-2026-27.pdf |
| 818 | Sanskrit | 15 | 37 | 6 | syllabus/818-sanskrit-syllabus-2026-27.pdf |
| 819 | Pali | 1 | 23 | 7 | syllabus/819-pali-syllabus-2026-27.pdf |
| 822 | Mathematics | 35 | 14 | 7 | syllabus/822-mathematics-syllabus-2026-27.pdf |
| 824 | Science | 34 | 13 | 5 | syllabus/824-science-syllabus-2026-27.pdf |
| 825 | Social Science | 32 | 23 | 5 | syllabus/825-social-science-syllabus-2026-27.pdf |

Total: **187 PDFs**, **1771 pages**, **340180494 bytes**, **224 chapters**.

## Folder layout

```
index.html                 Standalone dashboard (manifest + chapters embedded)
manifest.json              Full file metadata, stats, chapters block, assets, integrity
chapters.json              Official 2026-27 syllabus chapter taxonomy (224 chapters)
index.csv                  Spreadsheet of all 187 papers
checksums.sha256           SHA-256 for every bundled PDF
papers/<code>-<slug>/      Paper PDFs grouped by subject
syllabus/                  8 official UPMSP Class 10 syllabus PDFs (2026-27)
images/                    Visual guide, contact sheets and page-1 thumbnails
```

## Verify

```sh
sha256sum -c checksums.sha256
```

Every PDF is checked for `%PDF-` header, byte size and SHA-256 at build time. Manifest hashes are unique across all 187 papers.

## Chapter-wise note

Chapter names and unit marks follow the official UPMSP Class 10 syllabus for session 2026-27. Papers from 2022-2025 may include topics from older syllabus editions; each chapter therefore links to all papers of its subject rather than claiming a per-year chapter split.
