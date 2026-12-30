# PDF Packet Assembly Checks

## Identify the destination copy

- Confirm which copy the user will print, send, or view before editing, such as the cloud file behind their link rather than a local packet part with a similar name.

- Verify the finished packet by reopening or re-downloading that destination copy. A local output with the right page count does not prove the destination changed.

## Judge pages from the rendered page

- Render every page you propose to remove or consolidate and read the image. Never call a page blank, filler, or duplicate from extracted text alone, because filled form values, signatures, stamps, and scans may not appear in the text layer.

- Show the user the candidate pages and the reason for each removal before removing pages the user did not name. Keep a page when its rendered content or its place in a signed set is uncertain.

- Preserve the completeness of a signed form set, including a blank final or evaluation page that belongs to the signed original. Removing it can make the set look incomplete even when it carries no filled data.

- Consolidate repeated form sets only after comparing the rendered pages and confirming the pages kept once are identical. Keep every page that differs, such as separate evaluation or signature pages, in date order.

## Merge fillable forms safely

- Flatten each fillable form from its filled source before merging it into a packet, so field values are baked into the page and cannot drop during the merge.

- Render the merged packet pages that came from forms and confirm the filled values, signatures, and dates still show. Compare against the source when a page renders blank.

- Cross-check the final page count by arithmetic, starting count minus named removals plus named additions, and check the packet contents against any cover letter or index that promises specific documents.

## Prove an exact replica before claiming it

- Treat words like exact, one to one, replica, and verified as a measurement claim, not a visual impression. Do not report a replica as done and verified from wording, page count, and a page by page look alone.

- Measure source and replica the same way before delivery. Compare page size, margins, line pitch, paragraph gaps, line wraps, heading and seal positions, checkbox and box sizes, and where content ends on each page, and record the numbers for both.

- Inventory every barcode, QR code, and data matrix in the source by page. Decode each one in the source and in the replica and compare payloads, so the count that decodes identically is known before delivery, not after the user asks.

- When a barcode will not decode in the replica, fix it from the original crop at a size and contrast that decodes, or report it as unreadable or missing. A barcode that is merely present in the layout is not a match.

- Name every deliberate deviation, such as a replica footer, and every remaining mismatch in the delivery message. Call a close recreation close, and reserve exact for a replica whose measurements and decoded payloads actually match.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the destination file and verifying the copy the user views.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep the untouched source files beside the assembled packet, so any page can be restored from the original rather than rebuilt.

- Send the user a short page map of the final packet when the packet is long, so they can spot a missing or duplicated document before printing.
