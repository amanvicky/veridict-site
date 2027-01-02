# Veridict proofs

Proof here means things you can open and check yourself, not promises.
Every case below is **made up (fictional and illustrative)**: the real tool
ran on invented sample packs. No real candidate, client, user, logo or
testimonial is shown, and none is claimed anywhere in Veridict.

## Evidence packets (illustrative)

| Case | Verdict | File | SHA-256 of file |
|---|---|---|---|
| Clean H-1B pack | LEGIT | `evidence/clean-report.md` | `18a515a6a95aee6dc24eae6ffab08b3746f9fd51ab3303a5079c389fee40bf3f` |
| Edited I-94 (submitted 2028 vs fresh CBP 2026) | FAKE | `evidence/edited-report.md` | `26a25e33a0a72315007d65b6d9f85e72be2d2e1219ca79ca2961c234efe4aad7` |
| Green Card basis | LEGIT | `evidence/green-card-report.md` | `9aa5d0fc0b38409500e61787730718f401d7ff28e1c435ed5d201e2387516f14` |
| US citizen basis | LEGIT | `evidence/us-citizen-report.md` | `a96cc3982a4c77629fe854cc2b249e0e9939377dbb348b4af0bc0b0b45045800` |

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

221 regression tests in `test.mjs`, run before every release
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
