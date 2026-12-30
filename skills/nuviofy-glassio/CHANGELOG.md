# Changelog
## v1.6.0, 2026-12-29
- Screenshot pipeline: raw PNG never to vision, 960 JPEG + title crop + dhash diff + OCR text first, vision only relevant crop. Benchmarked vs PaddleOCR/RapidOCR and external MCP candidates, local pipeline adopted.
## v1.5.0, 2026-12-29
- Generic production editors: collection cover URL edit and exact shared home row reorder promoted to shared core (tool v2.14.0), collapsed Home card, backup/confirm/concurrency/verify/Undo, sandbox inherits, account values runtime input only.
## v1.4.0, 2026-12-29
- Production vs sandbox: personal one-time operations stripped from production entirely via shared core template, sandbox-only markers, and build flag with leak check. Sandbox local only, never published. Supersedes v1.3.0 hidden-in-production placement.
## v1.3.0, 2026-12-29
- One-time operations are not public main-UI buttons. Generic reusable features stay public; account-specific builds, redos, repairs, and named addon fixes move behind collapsed Advanced maintenance with a config-driven operation runner, preserving backup, confirm, verify, and Undo.
## v1.2.0, 2026-12-29
- Enforced web tool UI rules: uniform dark mobile system, summary top, jump pills, hidden helper text, compact equal rows/buttons, masked URLs copy/edit only, no long scroll, mobile screenshot publish gate.
