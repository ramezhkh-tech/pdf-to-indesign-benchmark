# PDF to InDesign: a 20-file benchmark

Twenty invented PDFs (29 pages), converted to InDesign files (IDML) by Adobe's conversion
service and by [SourceBack](https://sourceback.app/) on 16 November 2026. InDesign 2026 opened and exported
every result, and each export was compared with the PDF it came from.

**Disclosure:** the maker of SourceBack ran this, so check it yourself. The PDFs are in `pdfs/` and
the side-by-side pages (source, Adobe, SourceBack) in `compare/`.

SourceBack matched the page more closely on 13 files and Adobe on 3; the other 4 were even
(within 1 point). Adobe's 3 are the scans: it keeps a scan as one picture, which looks exact but has no
text to edit.

"Look" is the match to the source page, 0 to 100. "Text" is the share of words in the right order.

| File | Look: Adobe | Look: SourceBack | Text: Adobe | Text: SourceBack | Notes |
|---|---|---|---|---|---|
| [Contract, 5 pages](pdfs/contract_textheavy.pdf) ([compare](compare/contract_textheavy.jpg)) | 58.4 | 100.0 | 97.5 | 100.0 | Adobe dropped the bold clause headings and numbered clauses 1, 2 instead of 1.1, 2.1. |
| [Figure with caption](pdfs/mixed_figure.pdf) ([compare](compare/mixed_figure.jpg)) | 14.2 | 99.8 | 100.0 | 100.0 | Adobe's gradient figure opens as an empty box. |
| [Rotated and vertical text](pdfs/rotated_text.pdf) ([compare](compare/rotated_text.jpg)) | 45.2 | 100.0 | 87.0 | 100.0 | Adobe lost the heading and set the rotated line flat. |
| [Arabic page](pdfs/rtl_arabic.pdf) ([compare](compare/rtl_arabic.jpg)) | 76.2 | 99.9 | 0.0 | 100.0 | Adobe's Arabic is reversed and unjoined. |
| [Arabic brochure](pdfs/arabic-brochure.pdf) ([compare](compare/arabic-brochure.jpg)) | 96.4 | 98.7 | 14.4 | 99.1 | Adobe's Arabic is reversed; 77 of its text frames are overset (hidden). |
| [Chinese, Japanese, Korean](pdfs/cjk.pdf) ([compare](compare/cjk.jpg)) | 61.0 | 92.6 | 28.6 | 100.0 | Adobe's heading shows empty boxes. Fonts on our test PC may play a part. |
| [Two-column report](pdfs/cols.pdf) ([compare](compare/cols.jpg)) | 69.3 | 100.0 | 100.0 | 100.0 | Adobe set the columns wider, so its lines break differently. SourceBack keeps every break and links the two columns. |
| [6 pt text, two columns](pdfs/tiny_font.pdf) ([compare](compare/tiny_font.jpg)) | 68.3 | 100.0 | 100.0 | 100.0 | Adobe moved and resized the text. |
| [Pricing table](pdfs/table.pdf) ([compare](compare/table.jpg)) | 84.5 | 98.7 | 100.0 | 100.0 | Both build one real InDesign table. Adobe's rows are taller, so its table runs lower than the PDF's. |
| [White text on dark](pdfs/white_on_dark.pdf) ([compare](compare/white_on_dark.jpg)) | 86.8 | 97.5 | 100.0 | 100.0 | Both keep the text and its line breaks; Adobe's lines sit slightly off position. |
| [Annual report](pdfs/annual-report.pdf) ([compare](compare/annual-report.jpg)) | 86.3 | 98.9 | 98.3 | 100.0 | Both build the real table; SourceBack also links its two text columns. Adobe's file doesn't include its Source Serif 4 font, so InDesign shows a substitute unless it's installed. |
| [Designed deck, 3 pages](pdfs/design_deck.pdf) ([compare](compare/design_deck.jpg)) | 84.1 | 91.2 | 86.6 | 100.0 | Adobe moved the cover lines and lost the dots between the small capitals. SourceBack splits one spaced-out word on the cover ("P ALETTES"). |
| [Text in Georgia](pdfs/multipage_text.pdf) ([compare](compare/multipage_text.jpg)) | 95.9 | 95.5 | 100.0 | 100.0 | Both keep every line break. |
| [Three-column newsletter](pdfs/three_col.pdf) ([compare](compare/three_col.jpg)) | 90.6 | 94.7 | 100.0 | 100.0 | SourceBack links the three columns and keeps every line break. Adobe moved the text slightly. |
| [Brand guide, 2 pages](pdfs/brand-guide.pdf) ([compare](compare/brand-guide.jpg)) | 99.5 | 100.0 | 100.0 | 100.0 | Both match. |
| [Transparent shapes](pdfs/transparency.pdf) ([compare](compare/transparency.jpg)) | 99.4 | 100.0 | not measured | not measured | Both match. |
| [Vector drawing](pdfs/vector_heavy.pdf) ([compare](compare/vector_heavy.jpg)) | 99.4 | 100.0 | not measured | not measured | Both match. |
| [Scanned cover](pdfs/scanned_cover.pdf) ([compare](compare/scanned_cover.jpg)) | 100.0 | 81.0 | not measured | not measured | Adobe keeps the scan as one picture: it looks exact but has no text to edit. SourceBack's text is editable but its type doesn't match the scan. |
| [Scanned deck, 3 pages](pdfs/scanned_deck.pdf) ([compare](compare/scanned_deck.jpg)) | 99.9 | 94.8 | not measured | not measured | As above: Adobe a picture with no text, SourceBack editable text that looks less like the scan. |
| [Scanned flyer](pdfs/scanned-flyer.pdf) ([compare](compare/scanned-flyer.jpg)) | 96.5 | 75.6 | not measured | not measured | As above: Adobe a picture with no text, SourceBack editable text that looks less like the scan. |

## Limits

- Adobe was tested through its online conversion service. InDesign's own File > Open PDF wasn't tested and may differ.
- Both tools change. These results are from 16 November 2026 only.
- Look measures appearance, not how clean the file's structure is.
- Twenty invented files can't stand for every document. Try your own.

The same results as a web page: https://sourceback.app/compare/adobe-benchmark
