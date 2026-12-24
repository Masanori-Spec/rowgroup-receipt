# RowgroupReceipt 1.0

[配布ZIPをダウンロード](./RowgroupReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline HTML row-group table conversion

HTML rowspan="0" extends a cell through the remainder of its own row group. A reader that treats zero as a single row can omit a repeated department label and shift the rest of a row to the left without changing the table dimensions. A value may then be associated with the wrong column.

RowgroupReceipt audits a restricted local HTML table fragment into a grid of occupied slots and records the originating cell, row group, source line and effective rectangle for every slot. A hash-bound confirmation produces finite-span HTML, a flat data-only HTML table and a text-preserving XLSX workbook with a separate origin grid and source-cell ledger. Repeated merged values are not independent source observations.

## Quick start

Python 3.10+; requirements.txt (tested Python 3.12.16, lxml 6.1.1, XlsxWriter 3.3.5, openpyxl 3.1.5). Optional native pandas check uses requirements-pandas.txt (pandas 2.2.3). Use trusted installed dependencies or their official package index versions. No network or paid service is used.

```sh
python rowgroup_receipt.py audit examples/dispatch.html --pandas-check
python rowgroup_receipt.py export examples/dispatch.html examples/dispatch-plan.json reviewed --pandas-check
```

1. Supply an XML-compatible table fragment only (see scope). Audit shows declared/effective spans, source cell IDs, source lines, row-group bounds, origin and normalized text grids. All coordinates and line numbers are 1-based.
2. Optional --pandas-check measures the real reader. For tbody/td-only input it reads the exact source; otherwise a geometry-only proxy converts all cells to td and groups to tbody to isolate placement from header inference. The report labels the measured path.
3. Review repeated slots and mismatches. Copy only plan_template to a separate JSON file, set confirm_expand to true, and preserve source_sha256 and grid_sha256.
4. Export with the same source and a new output directory. Artifacts are built and verified before destination creation. Existing directories are refused. A partial new directory can remain if storage fails mid-write; use a new destination for retry.
5. Open review.xlsx. Grid repeats the literal-text values; Origins identifies the physical source cell; Sources lists one row per original cell with declared/effective spans, group, coordinates, line, XML-decoded and normalized text. Metadata includes the source hash. Count actual observations using Sources/Origins, not repeated Grid values. An empty source cell may appear blank in Grid but its origin is still present.

Success JSON/stdout and exit 0; refusal exit 2/stderr. Do not redirect onto input. Source unchanged. Reports contain source text and may be confidential.

## Worked examples

dispatch.html is a fictional 6×4 table containing two tbody groups. North begins at the second row of the first group with rowspan=0; South begins the second group. There is also a merged note, empty cell, Japanese status, leading-zero code, and string "=A1" (not a formula).

The actual pandas 2.2.3 reader returned the same 6×4 dimensions while 10 slots differed. Finite-span and flat HTML both matched all 24 slots with text converters. XLSX holds 0012 and =A1 as literal strings.

headers.html has thead/th, tbody and tfoot. Its actual all-td/tbody geometry-only proxy shows 6 mismatches across 15 slots with zero spans; both finite and flat proxy checks match. Finite HTML retains header structure, so this does not promise pandas reads its headers as data rows. Flat HTML intentionally emits every row as data.

## Output contract

- finite.html: rebuilt plain table retaining td/th, ordered groups and caption text; zero rowspan is replaced by its remaining explicit group row count. Cell text normalized, not original bytes. Table ID and visual presentation are not copied.
- flat.html: one tbody, all td, one cell per slot, no spans. Header/footer rows are data. Useful when an importer still mishandles positive spans; native type inference can still differ.
- review.xlsx: literal text via XlsxWriter, no formula or URL conversion, separate Origins, Sources and Metadata. Numeric strings, leading zeroes and formula-looking strings remain text. Sources retains the XML-decoded text even where Grid normalizes it. Empty strings may be read as blank cells; Origins still distinguish them.
- receipt.json: source SHA, grid SHA, per-artifact digest/size, reparse/XLSX readback checks and optional pandas comparison.

Text rule: collapse runs of ASCII space/tab/CR/LF/form-feed to a single space and trim ordinary spaces. Non-ASCII whitespace is not normalized. XML line-ending and entity handling occurs first. This is a deliberate data conversion rule, not full browser/CSS rendering. Native readers may normalize Unicode whitespace or infer types even in flat HTML; report such differences and use XLSX for verified text.

The next physical cell is placed at its row's first free column. Overlaps and holes are refused; zero spans are local to their explicit group. Positive spans crossing a group are refused, not extended. The two HTML outputs are parsed again for grid/finite geometry equality. Actual openpyxl reopen checks literal cell text, origin IDs, source ledger and source hash. No original-byte patch, CSS, header-association algorithm or visual-layout preservation.

## Primary sources and difference

- [WHATWG HTML table specification](https://html.spec.whatwg.org/multipage/tables.html): zero rowspan extends to the rest of its row group and the table model defines slot occupancy.
- [pandas.read_html](https://pandas.pydata.org/docs/reference/api/pandas.read_html.html) describes span handling and DataFrame-oriented parsing. [Pandas issue #60210](https://github.com/pandas-dev/pandas/issues/60210) reports other span-placement trouble. The tested zero-span examples here are separate actual measurements.
- Existing readers expand spans but do not necessarily expose the source anchor identity. This adds measured geometry-vs-header comparison, two HTML representations, and literal-text spreadsheet with per-slot source IDs. Local README and Masanori-Spec searches for rowspan/HTML table found no directly overlapping previous project; prior DOCX/ODS table work addresses different formats. Limited search, not exhaustive novelty.

## Strict scope

Trusted well-formed XML-compatible UTF-8 fragment: explicit closing tags, unnamespaced lowercase table root (optional id), optional plain caption, ordered thead? / nonempty tbody+ / tfoot?, direct tr rows, plain text-only td/th cells, canonical decimal rowspan/colspan attributes. No BOM, declaration, DTD/entity declaration, comments, CDATA, processing instruction, nested markup, CSS, links, events, implicit rows/groups, other attributes including scope/headers, or HTML-only named entities (XML predefined/numeric references allowed). Each row/column needs an anchored cell and every slot must be covered exactly once. Many ordinary web tables are deliberately refused instead of guessing HTML5 recovery.

Input ≤4 MiB, plan ≤1 MiB, ≤2,048 rows, 128 columns, 100,000 slots, 10,000 original anchors, 4,096 characters per source cell/caption and 8 million expanded characters. Generated HTML reparse cap 40 MiB and full slot count of anchors. No browser DOM, CSS visibility, colgroups, nested tables, page extraction, media, or complete HTML sanitizer. Real user files, browser layout/accessibility, general spreadsheet interchange, Windows/macOS and demand unverified.

## Verification

```sh
python tests/oracle.py
python tests/cli_guards.py
# Optional installed LibreOffice Calc native re-save test
python tests/native_calc.py
```

Independent geometry oracle constructs rectangular tilings and known grid maps before rendering HTML; varies row groups, th/td, zero/positive spans, ASCII whitespace, Japanese and numeric/formula-looking strings. Native pandas/openpyxl consumer checks use an independently generated expected geometry/text map. 120 generated tables, 429 row groups, 2,716 anchors (502 zero-rowspan), 4,851 independently expected slots and equal literal-text/origin workbook slots. All 120 finite and flat grid checks passed. Actual pandas compared 40 generated tables: 22 source grids exact, 18 differed by 109 total slots, and all 40 finite plus all 40 flat grids exact under the fixed text converters. A separate NBSP control shows that flat pandas can still lose leading Unicode whitespace while XLSX retains it. 20 deterministic artifact sets, 10 actual CLI audit/export pairs, 48 actual CLI refusal cases, single-row zero-span control and source bytes unchanged. Actual LibreOfficeDev Calc 26.8.0.0.alpha0 opened and re-saved both worked XLSX files with the explicit Calc XLSX filter, and reopened Grid/Origins (39 slots), all 32 source ledger rows, literal text and metadata hash matched. Earlier 60-second default-filter and 75-second simple-control attempts timed out; the subsequent completed explicit-filter runs show this consumer worked on these two examples, not reliable conversion speed or general compatibility. Details in verification/.

Rebuild the worked examples:

```sh
python tests/fixtures.py rebuilt
python rowgroup_receipt.py audit rebuilt/dispatch.html --pandas-check > rebuilt/dispatch-audit.json
python rowgroup_receipt.py audit rebuilt/headers.html --pandas-check > rebuilt/headers-audit.json
python tests/make_plan.py rebuilt
python rowgroup_receipt.py export rebuilt/dispatch.html rebuilt/dispatch-plan.json rebuilt/dispatch-export --pandas-check > rebuilt/dispatch-receipt.json
python rowgroup_receipt.py export rebuilt/headers.html rebuilt/headers-plan.json rebuilt/headers-export --pandas-check > rebuilt/headers-receipt.json
```
