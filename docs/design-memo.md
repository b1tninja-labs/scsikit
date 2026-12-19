# Network storage access (SMB and iSCSI): split recommendation

Written 2026-12-19 for the owner. Research and planning only: nothing was built, connected, downloaded or pushed.
A copy lives in `D:\code\smbkit\docs\design-memo.md`.

## What the workspace already has (measured 2026-12-19)

| Need | Already here | Consequence |
|---|---|---|
| NTLM crypto (NTOWFv2, responses, sign/seal keys), Kerberos crypto (RFC 3961/3962/4757/8009), MD4/MD5/HMAC, CRC-32 | `cryptokit` ROADMAP rows `ntlm.v1_v2`, `kerberos.*`, `hash.md4`, `kdf.crc32` | Use it. No CRC-32C row exists (iSCSI digests need it). |
| NTLM messages, SPNEGO (RFC 4178 / MS-SPNG), Kerberos AS/TGS/AP client, GSS tokens, NDR 2.0 primitives | `rdpkit/src/{credssp,spnego,kerberos,ndr}.rs`, Kerberos run live against a Windows Server 2025 DC | The auth stack exists but lives inside `rdpkit`. A third copy would be wrong. |
| Windows SSO (current user, no password) | `sspikit` (Negotiate/NTLM loopback tested; Kerberos not run) | Plug in behind an `Authenticator` trait. |
| Byte-source trait, partitions | `diskkit::ByteSource` (sync, sans-I/O) | An SMB file or an iSCSI LUN is a `ByteSource`; no new bridge project. |
| Container and filesystem readers | `vhdkit`, `ntfskit`, `fatkit`, `wimwire`, `iso9660`, `udfvol`, `winhive`, `cabread` | Reuse as they are. |
| SMB/NFS/iSCSI client or server code | none (`nas/` is an operations repo for a Samba host, not a library) | Nothing to duplicate. |
| Sibling conventions | Rust, sans-I/O core, std adapter crate, CLI crate (`rdpkit`, `dnskit`, `pcapkit`, `diskkit`); PyO3 only in `isotpkit` | Rust. Python bindings are a later, separate decision. |

## What `primarysource` holds (queried 2026-12-19)

Readable: MS-SMB2 (negotiate contexts, transports, keys, DFS FSCTL handling), MS-NLMP, MS-SPNG, MS-KILE, MS-RPCE,
MS-SRVS, MS-SMBD, MS-DTYP, MS-FSCC, MS-ERREF, MS-CSSP; RFC 7143 (current, obsoletes 3720/3980/4850/5048), RFC 3721,
RFC 1994, RFC 4171, RFC 7146, RFC 4178, RFC 4120, RFC 4121; IANA registry (`microsoft-ds` 445, `iscsi-target` 3260).
Also found: MS-RSVD and MS-VSOD (SCSI tunnelled over SMB for shared virtual disks), MS-HVRS (Hyper-V remote storage).

Catalogued but no pages stored (search returns nothing): MS-CIFS, MS-SMB, MS-DFSC, MS-SAMR, MS-WKST, MS-FSA, MS-LSAT,
MS-BRWS. Not in any collection: DCE 1.1 RPC (C706, the NDR and PDU authority; `rdpkit` notes say so too), and the T10
standards (SAM, SPC, SBC, SES). RFC 4544 is obsolete (successor RFC 7147): out of scope anyway.

## Recommendation

Four Rust projects, sans-I/O cores, each its own repository, no code duplicated from `rdpkit`/`cryptokit`:

1. **`smbkit`** (wave 1): SMB 2.0.2 to 3.1.1 wire codec and client session. Negotiate with contexts, session setup through an
   `Authenticator` trait, tree connect, create, read, query directory, query info, ioctl, close, signing, AES encryption,
   DFS referral through ioctl. Read-only by type (no write/set-info/delete in the first milestones). `std` TCP adapter on
   port 445, a CLI (`ls`, `cat`, `stat`), and a `diskkit` feature so a file on a share is a `ByteSource` (VHDX on a share
   goes `vhdkit -> diskkit -> ntfskit`).
2. **`msrpckit`** (wave 2, needs `smbkit` pipes): connection-oriented DCE/RPC PDUs, NDR 2.0, authenticated bind, the
   `srvsvc` interface for share listing, `wkssvc` later. Separate because `rdpkit` already carries three private copies of
   the same PDU/NDR work (`ndr.rs`, `tsgu_rpc`, `scard`) and DCOM will want it too. `rdpkit` is not edited by this plan.
3. **`scsikit`** (wave 1, blocked on a source): SCSI CDB, sense and VPD codec for the read-only subset (INQUIRY, TEST UNIT
   READY, REPORT LUNS, READ CAPACITY 10/16, READ 10/16, REQUEST SENSE). Separate because USB mass storage, virtio-scsi and
   the RSVD tunnel also speak SCSI. Blocked until the owner provides T10 SAM/SPC/SBC.
4. **`iscsikit`** (wave 2, needs `scsikit`): RFC 7143 PDU codec, login negotiation, CHAP (RFC 1994) and no-auth, SendTargets
   discovery, a sans-I/O initiator session, a `std` TCP adapter on 3260, and a LUN adapter implementing `diskkit::ByteSource`.

Why not one big project: the SMB and iSCSI stacks share only the byte-source seam; a codec that a Python or Rust consumer
can take without a socket is the workspace's habit; each unit has its own source gap and its own wave.

Auth: do not write a fourth NTLM/Kerberos client. Recommendation (owner decision D1): extract `rdpkit`'s NTLM, SPNEGO and
Kerberos client into one `gsskit` that `rdpkit`, `smbkit` and `msrpckit` all use. Until then `smbkit` takes an
`Authenticator` trait and the first adapter is the `rdpkit` modules by path dependency. No `gsskit` shell was generated
because that is a refactor of another project.

Deliberately not built: server side; write support (owner decision); SMB1/CIFS beyond detecting an SMB1-only server and
refusing; multichannel, RDMA (MS-SMBD is readable but excluded), SMB over QUIC, leases/oplocks, durable handles, change
notify; iSNS (RFC 4171), error recovery above level 0, multiple connections per session, IPsec (RFC 7146); NFS (RFC 8881,
RFC 5531 are in the catalogue; a later `nfskit` would reuse `msrpckit`'s thinking but not its code, ONC RPC differs).

## Order

W0 owner: provide/approve sources (below). W1: `smbkit` M0-M3 and `scsikit` in parallel (independent). W2: `msrpckit`
and `iscsikit`. W3: verification against hosts the owner names, and the `diskkit` adapters' end-to-end tests.

## Sources: what is missing

| Missing | Needed by | Who acts |
|---|---|---|
| T10 SAM-x, SPC-x, SBC-x (INCITS; not freely redistributable) | `scsikit`, `iscsikit` | Owner provides PDFs; an import into `primarysource` is a separate task. I downloaded nothing. |
| MS-CIFS, MS-SMB pages | only to recognise and refuse SMB1 | Low priority; fetch via the existing `openspecs` sync when the owner agrees. |
| MS-DFSC pages | `smbkit` DFS referral row | Same sync. |
| MS-SAMR, MS-WKST, MS-LSAT pages | `msrpckit` after `srvsvc` | Same sync. |
| DCE 1.1 RPC (C706, Open Group) | `msrpckit` PDU and NDR layouts | Owner provides or approves a download (file name, source, size to be stated at that time). |
| CRC-32C | `iscsikit` digests | RFC 3720/7143 define the polynomial; check `rfc_read`. `cryptokit` has CRC-32 only: owner decides to add it there. |
| Test vectors | all | MS-NLMP has some; MS-SMB2 has few. Real-server runs need hosts the owner names. |

## Owner decisions

- D1 Extract `gsskit` from `rdpkit` (recommended) or depend on `rdpkit` by path.
- D2 Rust for all four (recommended, following `rdpkit`/`dnskit`/`diskkit`); Python bindings later or never.
- D3 Names `smbkit`, `msrpckit`, `scsikit`, `iscsikit`: not checked against crates.io/PyPI/GitHub (no network was used).
- D4 Licence, public or private, remotes, `publish = false`.
- D5 Write support, ever, and its policy.
- D6 Which real servers or targets may be used for verification (the `nas` Samba host? a VM?). No connection was made.
- D7 Whether to add CRC-32C to `cryptokit`.
- D8 Whether T10 documents may be added and how.
- D9 Registration in `PORTFOLIO.md` and the `projecthub` registry (not done; it is the coordinator's and lives in other repositories).
- D10 NFS as a fifth project.
- D11 Whether `hyperward` should consume these (MS-RSVD/VSOD/HVRS exist); not assumed.
