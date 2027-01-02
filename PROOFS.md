# Veridict proofs

Proof here means things you can open and check yourself, not promises.
Every case below is **made up (fictional and illustrative)**: the real tool
ran on invented sample packs. No real candidate, client, user, logo or
testimonial is shown, and none is claimed anywhere in Veridict.

## Evidence packets (illustrative)

| Case | Verdict | File | SHA-256 of file |
|---|---|---|---|
| Clean H-1B pack | READY | `evidence/clean-report.md` | `3abbd454fc943dbb7158e65296f06fa1d0acd82e5ff39d023cee35be55ebbd9a` |
| Edited I-94 (submitted 2028 vs fresh CBP 2026) | HOLD | `evidence/edited-report.md` | `5cc44d9b0b4b411941c39f2c9a4708f045cc02fd3c52a9ba585915678cc7b572` |
| Green Card basis | READY | `evidence/green-card-report.md` | `a0df1e29499a4e78ee9674790e0c3a8dc5c55f033aa041515d433e5a11b874fa` |
| US citizen basis | READY | `evidence/us-citizen-report.md` | `3c4c2c9d94d2fe083dfce1d2788e57deb9679707b8f3bc713467935807059086` |

Check a copy yourself (hash = file fingerprint): `sha256sum evidence/clean-report.md` and compare
with the hash above. The packets show the exact format a client receives:
verdict, masked identifiers, key dates, evidence table, findings, checks
that passed, limits, checker/vendor/date and the packet integrity hash.

What this proves: the verdict, masking, packet wording and fingerprints
work as described on known cases — an edited date ends in HOLD and a pack
with missing documents never ends in READY.
What it does not prove: that people use it, that it is right on every real
pack, or that any real document is genuine.

## Verdict snapshots (illustrative)

Rendered from the same fictional sample output. Page design may have moved
on since a snapshot was rendered; the packet text above is authoritative.

| Snapshot | File | SHA-256 of file |
|---|---|---|
| Clean case verdict snapshot | `evidence/clean-sample.png` | `760edb7d2e08d114580aa44972d7649baa3efe9699c3f0585b407b4045f4abb9` |
| Edited case verdict snapshot | `evidence/edited-sample.png` | `f3d2a45c37e59ddaa042d5bc1c2865067e5e562a20f671e89e982bf9d8b23e50` |
| Mobile verdict snapshot | `evidence/mobile-sample.png` | `6bea606eb7d86855b42883986425d7f22b23170a1deceef9c0778e237327b250` |

## Tests

218 regression tests in `test.mjs`, run before every release
(`node test.mjs`), covering false-ready holes, false holds, packet/audit
hash equality, injection into packet/CSV/ICS, proprietary-rights wording,
no fake proof, checksum match, and that the public landing carries no
product code. A green run proves those cases pass; it is not a safety
certification.

## Governance record

`GOVERNANCE.md` records a sequential 30-role review (CEO through Chief of
Staff, 2026-12-31), each role rechecked after later fixes. Green means no
unresolved issue inside the stated scope — one recruiter, one pack, before
submission, free and local. Honest blockers stay listed there: browser OCR
limits, no enterprise accounts/audit server/SLA, immigration-counsel
review before company-wide use, CI workflow permission.

## Release hashes

`SHA256SUMS.txt` lists SHA-256 for the release files (page, core, app,
docs, evidence packets, landing). Verify with `sha256sum -c SHA256SUMS.txt`.
Matching hashes prove files are unchanged since the release record was
made — integrity evidence, not a signature and not proof of genuineness.
