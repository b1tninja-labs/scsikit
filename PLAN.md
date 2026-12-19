# scsikit plan: SCSI commands, sense data and VPD pages (read-only subset)

Written 2026-12-19 as a plan-level project from the storage-protocols split memo (`docs/design-memo.md`). Nothing here is built:
there is no `Cargo.toml` yet, so no command in this directory will run. Wave: 1 (blocked on a source). The deliverable of this stage is
the decisions and the obligation matrix in `ROADMAP.md`.

## Scope

A Rust crate, sans-I/O: build the CDBs and parse the replies a block-device reader needs: INQUIRY and the supported, serial-number and device-identification VPD pages, TEST UNIT READY, REPORT LUNS, READ CAPACITY (10 and 16), READ (10 and 16), REQUEST SENSE, and fixed and descriptor sense data. It is a library for any transport that carries SCSI: `iscsikit` first; USB mass storage, virtio-scsi and the MS-RSVD tunnel later. **Blocked: the T10 standards are not in `primarysource`; no byte layout may be written from memory.**

## Language

Rust, sans-I/O core, a separate `std` adapter and a CLI, following `rdpkit`, `dnskit`, `pcapkit` and `diskkit`. This is a
recommendation for the owner to confirm (decision D2); Python bindings are a later question.

## Depends on

none at runtime. Blocked on the owner providing T10 SAM, SPC and SBC (owner decision D8).

## What is deliberately not built

- Any CDB that changes the medium or the device (WRITE, FORMAT UNIT, UNMAP, SECURITY PROTOCOL OUT). The types do not exist.
- Tape, optical and media-changer command sets; SES; persistent reservations.
- A transport of any kind.

## Owner decisions that touch this project

D1 authentication provider (extract `gsskit` from `rdpkit`, or depend on it by path); D2 language and bindings; D3 the
name (unchecked on crates.io, PyPI and GitHub); D4 licence, visibility and remotes; D5 write support; D6 which hosts may be
used for live verification (nothing has connected anywhere); D7 CRC-32C in `cryptokit`; D8 T10 documents. The full list is
in `docs/design-memo.md`. No decision was taken for the owner.
