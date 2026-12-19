# Instructions for coding agents

`scsikit` is a plan-level project (2026-12-19): `PLAN.md`, `ROADMAP.md`, `docs/sources.md` and `docs/design-memo.md`. There is no
`Cargo.toml`, so there is no build, test or lint command to run yet. Do not scaffold code until the owner confirms the open
decisions in `PLAN.md` (language, name, authentication provider, licence).

- No protocol number, field, layout or section from memory: use the `primarysource` tools and record what was read in
  `docs/sources.md`. If a document is absent, say so and stop; do not guess.
- Read-only by construction: no write-capable request type is added without the owner's word (decision D5).
- No credentials in the tree or in arguments. No connection to a real host without the owner naming it.
- Never run a formatter or linter from `D:\code`. Stage named paths. Commit with the git-config identity and no AI trailer.
- `D:\code\AGENTS.md` still applies.
