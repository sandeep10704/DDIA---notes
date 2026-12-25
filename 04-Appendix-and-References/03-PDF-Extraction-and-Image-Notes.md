# PDF Extraction, Blank Pages, and Image-Only Pages Log

> **Source PDF:** `Designing Data Intensive Applications.pdf` (613 PDF pages | `24,975,901` bytes — left completely unmodified; symlinked inside `DDIA-Complete-Notes/Designing_Data_Intensive_Applications.pdf`).
> **Verified Offset Formula:** `PDF Page = Book Page + 22` (verified on Ch 1 p. 3 = PDF 25, Ch 5 p. 151 = PDF 173, Ch 10 p. 389 = PDF 411, Glossary p. 553 = PDF 575, Index p. 559 = PDF 581).

---

## Extraction Method

- Primary extraction: native PDF `page_text` layer across all body chapters, Part introductions, Preface, Table of Contents, and Glossary.
- Selective visual inspection (`page_image` rendering) was performed on complex technical figures, byte-layout diagrams, concurrency timelines, and non-text pages to confirm accuracy and verify whether empty text extractions represented blank separators or illustrated frontispieces.

---

## Complete Log of Non-Text, Blank, and Image-Only Pages

No body text page of any chapter (`Ch 1–12`), TOC, Preface, Part introduction, or Glossary was corrupted or unreadable. Every page that returned no extracted text was classified as either a standard blank separator/verso page or a full-page rotated decorative chapter map illustration:

| PDF Page(s) | Book Page(s) | Classification | Verified Details |
|---|---|---|---|
| PDF pp. 1–2, 5–8 | Front matter | Cover / graphic / quote / blank | Not body text; title & copyright verified on PDF pp. 3–4 |
| PDF p. 24 | Book p. 2 | Blank verso | Separator between Part I intro (`PDF p. 23`) and Chapter 1 (`PDF p. 25`) |
| PDF p. 48 | Book p. 26 | Blank verso | End of Chapter 1 |
| PDF p. 90 | Book p. 68 | Image-only illustration | Rotated full-page decorative map facing Chapter 3 (*Sea of Storage & Retrieval*), confirmed via `page_image` |
| PDF pp. 131–132 | Book pp. 109–110 | Blank chapter-end | Following Chapter 3 References (`PDF p. 130`) |
| PDF p. 166 | Book p. 144 | Blank separator | End of Part I / Chapter 4 (References end on `PDF p. 165`) |
| PDF pp. 171–172 | Book pp. 149–150 | Blank separator | Between Part II intro (`PDF pp. 167–170`) and Chapter 5 (`PDF p. 173`) |
| PDF p. 220 | Book p. 198 | Blank separator | End of Chapter 5 |
| PDF p. 242 | Book p. 220 | Image-only illustration | Full-page decorative map frontispiece introducing Chapter 7 (*Transactions*), confirmed via `page_image` |
| PDF p. 294 | Book p. 272 | Image-only illustration | Rotated full-page illustration introducing Chapter 8 (*The Trouble with Distributed Systems*), confirmed via `page_image` |
| PDF p. 341 | Book p. 319 | Blank separator | Confirmed via `page_image` |
| PDF p. 342 | Book p. 320 | Image-only illustration | Rotated full-page illustrated map introducing Chapter 9, confirmed via `page_image` |
| PDF p. 406 | Book p. 384 | Blank separator | End of Part II / Chapter 9 after References |
| PDF p. 410 | Book p. 388 | Blank verso | Between Part III intro (`PDF pp. 407–409`) and Chapter 10 (`PDF p. 411`) |
| PDF pp. 459–460 | Book pp. 437–438 | Blank separator | End of Chapter 10 |
| PDF p. 510 | Book p. 488 | Image-only illustration | Rotated full-page illustration opening Chapter 12 (*Sea of Derived Data / Realm of Dataflow*), confirmed via `page_image` |

---

## Notable Visual Figure Inspections (`page_image`)

Because O'Reilly vector/raster book figures do not carry full diagram geometry in plain `page_text`, authors visually inspected key figures directly in the PDF before translating concepts into original Mermaid diagrams:

- **Ch 1:** PDF pp. 27, 34, 36, 39 (Figures 1-1 through 1-5: architecture blocks, Twitter fan-out, response time percentiles)
- **Ch 2:** PDF pp. 53, 72, 84 (Figures 2-1, 2-5, 2-6)
- **Ch 4:** PDF pp. 139–142, 145–146, 152 (Figures 4-1 through 4-7: hex byte layouts, varint/ZigZag, Thrift/Protobuf/Avro schema evolution; note recorded regarding Figure 4-6 `union {null, long}` vs. strict Avro promotion rules)
- **Ch 5:** PDF pp. 185, 197, 198, 211 (Figures 5-3, 5-8, 5-9, 5-13/5-14)
- **Ch 6:** PDF pp. 233, 237 (Figures 6-6, 6-7, 6-8)
- **Ch 7:** PDF pp. 262, 269, 285, 286 (Figures 7-7 MVCC, 7-8 write skew, 7-10 SSI stale read, 7-11 SSI tripwires)
- **Ch 8:** PDF pp. 300, 305, 314, 324, 325 (Figures 8-1 through 8-5)
- **Ch 9:** PDF pp. 350, 368, 378, 381 (Figures 9-4 linearizability/CAS, 9-8 Lamport timestamps, 9-9 2PC success, 9-10 2PC coordinator crash)
- **Ch 10:** PDF pp. 423, 427, 442, 443 (Figures 10-1 MapReduce, 10-3 sort-merge join)
- **Ch 11:** PDF pp. 470, 475, 476, 482, 492 (Figures 11-3 through 11-7)

---

## Pages Not Fully Reproduced

- **Index & Colophon (`Book pp. 559–591 | PDF pp. 581–613`):** The alphabetical book index at the end of the PDF is superseded in this knowledge base by searchable Markdown files, `INDEX.md`, and the 109-entry linked glossary in [07-Glossary/](../07-Glossary/README.md). No technical concepts were dropped.
