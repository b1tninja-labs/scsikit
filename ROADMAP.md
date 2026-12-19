# scsikit roadmap: the obligation matrix

Written 2026-12-19. `PLAN.md` holds the scope and what is not built. Rows are `Status | Obligation | Anchor | Test`; the
row id leads the Obligation cell and the milestone closes it.

Status: `[open]` is unbuilt, and every test cell says `(to be written)` because no code or test exists. `[ok]` is reserved for a row
whose named test exists and passed. In the Anchor column, "found by search, not read in full" means a `primarysource` search
returned the section; "sections to be read" means the row's detail must be checked against the text before it is built;
"absent" means no collection holds the document. No field, number or section here comes from memory.

## Milestones

| Milestone | Ends with | Rows |
|---|---|---|
| M0 | Sources provided and read; this matrix | src.provided, src.read, kit.stubs |
| M1 | CDB builders and reply parsers | cdb.inquiry, vpd.pages, cdb.tur, cdb.reportluns, cdb.readcap, cdb.read, cdb.sense, sense.parse |
| M2 | Hostile input and a block-reader helper | hostile.sweep, reader.blocks |

## Obligations

| Status | Obligation | Anchor | Test |
|---|---|---|---|
| [open] | `src.provided`: the T10 SAM, SPC and SBC editions are provided by the owner and imported into `primarysource`, or the project stays blocked (M0) | owner decision D8 | (to be written) |
| [open] | `src.read`: read the clauses each row cites and record edition and clause in `docs/sources.md` (M0) | docs/sources.md | (to be written) |
| [open] | `kit.stubs`: every `[open]` row has an ignored test stub that names it (M0) | this file | (to be written) |
| [open] | `cdb.inquiry`: INQUIRY CDB and the standard data parse (M1) | T10 SPC (absent: blocked) | (to be written) |
| [open] | `vpd.pages`: VPD pages for supported pages, unit serial number and device identification (M1) | T10 SPC (absent: blocked) | (to be written) |
| [open] | `cdb.tur`: TEST UNIT READY (M1) | T10 SPC (absent: blocked) | (to be written) |
| [open] | `cdb.reportluns`: REPORT LUNS and LUN encoding (M1) | T10 SPC, SAM (absent: blocked) | (to be written) |
| [open] | `cdb.readcap`: READ CAPACITY (10) and (16), including the 32-bit overflow case (M1) | T10 SBC (absent: blocked) | (to be written) |
| [open] | `cdb.read`: READ (10) and READ (16) with block-count and LBA bounds (M1) | T10 SBC (absent: blocked) | (to be written) |
| [open] | `cdb.sense`: REQUEST SENSE (M1) | T10 SPC (absent: blocked) | (to be written) |
| [open] | `sense.parse`: fixed and descriptor sense formats, key/ASC/ASCQ, retryable versus fatal classification (M1) | T10 SPC (absent: blocked) | (to be written) |
| [open] | `hostile.sweep`: mutated and truncated replies cause errors and never a panic (M2) | AGENTS.md invariant | (to be written) |
| [open] | `reader.blocks`: a transport trait and a helper that reads a byte range as whole blocks, for `iscsikit`'s `ByteSource` adapter (M2) | PLAN.md layering | (to be written) |
