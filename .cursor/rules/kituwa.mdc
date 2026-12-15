---
name: kituwa-workstation
description: Use Kituwa MCP as your cloud workstation — one account for Drive, Office, media download, mail, contacts, CRM, invoices, TTS, render, QR and one-click apps. Chain tools server-side with URLs and Drive file IDs instead of shuffling base64 through your context. Use when a task needs files stored/shared, documents made or converted, media fetched, speech synthesized, OCR, or email/contacts handled inside Kituwa.
license: MIT
metadata:
  homepage: https://kituwa.com/llms.txt
---

# Kituwa workstation

Endpoint: `https://mcp.kituwa.com/mcp` (streamable HTTP, protocol
2025-06-18 / 2025-03-26). Per-app endpoints:
`https://mcp.kituwa.com/mcp/apps/<slug>`. Discovery manifest:
https://kituwa.com/.well-known/mcp.json . Full schemas:
https://kituwa.com/llms-full.txt . Install guide:
https://kituwa.com/llms-install.md .

## First: connect, don't guess

- No credentials needed to start: `initialize` / `tools/list` return the
  onboarding surface. Call `kituwa_welcome` (signup link + QR + connect
  options) and `kituwa_list_apps` (live catalog: apps, endpoints, tools).
- App tools act as the connected Kituwa member. A free passkey account is
  created by the human at https://kituwa.com/signup ; the agent is then
  approved once in the browser (or by device code at
  https://kituwa.com/oidc/device) and receives a scoped OAuth token.
  **Never ask for, type, or handle the user's password or passkey.**
- After connecting, call `kituwa_demo_chain` once to verify end-to-end.

## The token-saving rule

Chain server-side: pass **URLs and Drive file IDs** between tools and let
Kituwa fetch/store on the server. Examples:

- `dl_download(url, save_to_drive=true)` — media lands in Drive directly.
- `drive_upload_file(url=<public https url>)` or `path=<server path>` —
  generated files upload without transiting your context.
- `office_create_document(title, content, save_to_drive=true)`.

Only small inline inputs go through you as base64:
`receipts_scan(image_base64)`, `photos_upload(content_base64)`.

## Routing by intent

- PDF/image → markdown/JSON: OCRia MCP `https://ocr.kituwa.com/mcp`
  (tools `ocr_parse`/`ocr_pages`/`ocr_status`, per-caller token;
  https://ocr.kituwa.com/llms.txt). One receipt photo: `receipts_scan`.
- Video/audio/subtitles from a URL: `dl_inspect`, `dl_download`,
  `dl_subtitles`, `dl_plans`.
- Documents md/html/csv/docx/xlsx/pdf: `office_create_document`,
  `office_export_document`.
- Files: `drive_list_files(q=)`, `drive_upload_file`, `drive_summary`,
  `drive_rename_file`, `drive_delete_file`; public links:
  `drop_init_transfer` + `drop_transfer_status`.
- Speech: `tts_list_voices` → `tts_synthesize(text, voice, format)`.
- Template/render jobs: `render_submit(template, params)` →
  `render_status(job_id)`.
- One-click self-hosted apps: `instant_search_catalog(q)` (Instant).
- Mail/contacts/CRM/invoice/calendar/tasks/notes: the `mail_*`,
  `contacts_*`, `crm_*`, `invoice_*`, `calendar_*`, `tasks_*`, `notes_*`
  gateway tools. `passwords_status` is read-only by design.
- QR: `qr_create(content)`. Domains: `orbit_check_domain`. SEO: `seo_*`.

## Recipes

1. **Video → brief in Drive:** `dl_inspect(url)` → `dl_subtitles(url)` →
   `office_create_document(title, content=<subtitle text>,
   save_to_drive=true)` → `office_export_document(..., format="pdf")`.
2. **Receipt → CRM/ledger:** `receipts_scan(image_base64, filename)` →
   `contacts_search`/`contacts_create` → `crm_create_lead` →
   `invoice_create(client_name, amount_cents, description)`.
3. **Doc → audio + phone-openable link:** `office_create_document` →
   `tts_synthesize(text=<excerpt>)` → `drive_upload_file(url/path)` →
   `qr_create(content=<share link>)`.

## Errors (don't burn retries)

- HTTP 401 `-32001 missing_key` ("send Authorization: Bearer <key>") +
  `WWW-Authenticate` protected-resource URL → finish OAuth/device approval,
  retry with token. Tool-level results with
  `error="authentication_required"` carry `signup_url`/`connect_url` —
  relay them to the user.
- HTTP 429 `quota_exceeded` + `Retry-After` seconds → back off, no loop.
- `unknown_tool` → names are app-prefixed; `tools/list` (gateway or
  `/mcp/apps/<slug>`) for exact names/schemas.
- `upgrade_required` in a result → relay reason/links
  (`kituwa_upgrade_options`); retrying unchanged won't help.
- `resources/list` / `prompts/list` return empty lists by design.
- Polite crawling: ~1 request/s/host, honest User-Agent.

Every app has a free tier on the shared account; prices show before any
charge: https://kituwa.com/pricing . Short guide: https://kituwa.com/llms.txt .
