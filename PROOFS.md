# Veridict proofs

Proof here means things you can open and check yourself, not promises.
Every case below is **made up (fictional and illustrative)**: the real tool
ran on invented sample packs. No real candidate, client, user, logo or
testimonial is shown, and none is claimed anywhere in Veridict.

## Evidence packets (illustrative)

| Case | Verdict | File | SHA-256 of file |
|---|---|---|---|
| Clean H-1B pack | LEGIT | `evidence/clean-report.md` | `ba1704b6383f9e00b5156ed6ae65ff755b7581e1b17dcb9f118ceefb03e7df60` |
| Edited I-94 (submitted 2028 vs fresh CBP 2026) | FAKE | `evidence/edited-report.md` | `df3f2e65f239f7e8603b1988fefc0f73f083c4df7e72f474879df66aa6eb35c7` |
| Green Card basis | LEGIT | `evidence/green-card-report.md` | `a7ca721b7d074b2e531683f47cadca51c5152fe436f1215fcff5ab681bfddeaf` |
| US citizen basis | LEGIT | `evidence/us-citizen-report.md` | `77f9ba54a4f7530397120ac16d20bee1ff041f612389fd4ab0caefa3a53f338c` |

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
