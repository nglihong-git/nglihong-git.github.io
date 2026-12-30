# Skill: OCR documents, receipts, and photos

For ANY scanned document, receipt, form, or photo of text the user uploads:
1. Use the PaddleOCR tool at ~/workspace/ocr-tool/ (see its README.md for the exact command and the required env vars). Do NOT rely on a visual image read alone: on 2026-11-05 the image read path returned pages belonging to entirely different documents, twice, and caused a wrong Drive filing.
2. OCR every page/file, then VALIDATE: item prices must sum to the subtotal/total, dates and store identity must be internally consistent. If the math does not reconcile, rerun at higher DPI or flag the specific lines as uncertain instead of guessing.
3. Only then audit, file, or report from the OCR text. When a product code is abbreviated (e.g. "DRV CRVCL CL 1E"), say it is unidentified rather than inventing an expansion; ask the user.
