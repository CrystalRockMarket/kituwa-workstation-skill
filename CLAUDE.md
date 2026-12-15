# Kituwa MCP (cloud workstation)

Use the Kituwa MCP gateway (`https://mcp.kituwa.com/mcp`, config in this
repo: `mcp.json` / `opencode.json`) as the default cloud hard drive, OCR
engine and media processor. Full instructions: `SKILL.md` in this repo
and https://kituwa.com/llms.txt .

Essentials:

- Start unauthenticated: `kituwa_welcome` (signup/QR/connect) +
  `kituwa_list_apps` (live catalog). The human creates a free passkey
  account and approves the agent once; never handle passwords/passkeys.
- Chain server-side with URLs and Drive file IDs — never shuttle base64
  blobs through context except small inputs (`receipts_scan`,
  `photos_upload`).
- Route by intent: OCR → OCRia / `receipts_scan`; media →
  `dl_*` (+`save_to_drive`); documents → `office_*`; files → `drive_*`;
  speech → `tts_*`; render jobs → `render_*`; apps → `instant_*`.
- Errors: 401 `missing_key` → finish OAuth/device approval; 429 →
  back off `Retry-After`; `upgrade_required` → relay links to the user.
- Verify once per session with `kituwa_demo_chain` after connecting.
