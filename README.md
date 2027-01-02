# Veridict

Public landing page for Veridict — a candidate document check for US
staffing recruiters (work visa, Green Card, US citizen documents; one
ready / review / hold verdict before client submission).

This repository is the landing page only. It has no product code, no
document handling and no JavaScript. The checker itself is private and
proprietary; access is by request while it stays private.

Site: https://amanvicky.github.io/veridict-site/

Copyright (c) 2026 Aman Elugam. All rights reserved.


## Veridict Complete Verification

Veridict it before the client sees it. End to end from our end: intake + on-device OCR, file/pixel forensics, identity cross-check, status/class/dates, document chain + missing alternatives, guided government evidence (CBP/USCIS/CEAC), final RIGHT/WRONG/INSUFFICIENT EVIDENCE conclusion, client packet + audit. Government sites require a human (CAPTCHA, no public CBP/CEAC API), so Veridict cannot log in or scrape them; it guides that one step, reads the result back, and concludes automatically. USCIS automatic check is available via the official Case Status API through an agency backend.
