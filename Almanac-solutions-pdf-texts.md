> A copy of [docs/almanac/solutions/pdf-texts.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/solutions/pdf-texts.md) at commit `700a395`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

# Texts of PDFs

Three of four acts have only a PDF. Their text comes from its text layer,
read by `pdftotext` of poppler (`src/core/parsing/pdf.ts`).

- Most old PDFs are scans with the recognised text of Adobe Paper Capture.
  It is kept uncorrected, and the producer goes into the record so a reader
  knows which texts these are.
- About 1 in 100 has no text layer at all: listed in
  `texts/<journal>/<year>.scans.jsonl`, waiting for OCR.
- A damaged PDF is listed there too, with poppler's complaint in `error`.
- Glyphs mapped to nothing come out as control characters; they are
  dropped, and a line made only of them goes away whole.
- A producer kept as UTF-16 without its mark is read back.

## Cases

- [A damaged PDF stops the whole text run](Almanac-cataclistics-damaged-pdf)
- [The producer of some PDFs reads as Chinese](Almanac-cataclistics-utf16-producer)
- [A markdown text taken for a binary file](Almanac-cataclistics-hub-binary-text)

See also [processing](https://github.com/Sarverott/P-jol-roll/blob/development/docs/guides/processing.md).
