# Tinyworks Extension for Gemini CLI

Build, preview, host, and run real business websites directly from **Gemini CLI** using Tinyworks' Remote MCP server (`https://app.tinyworks.io/api/mcp`).

## Install

```bash
gemini extensions install https://github.com/christophersherman/tinyworks-gemini-extension
```

When prompted (or by running `/mcp auth tinyworks`), complete browser OAuth 2.1 + PKCE sign-in with your free Tinyworks account (GitHub, Google, or email link). No static API keys required.

## What You Can Do (23 MCP Tools)

- **Build & Preview (All plans — Free forever for 1 live site):** `list_sites`, `create_site`, `deploy_files`, `get_site`, `read_file`, `get_capabilities`, `check_publication`
- **Media & Lead Magnets:** `list_media`, `upload_media`, `set_media_access` (`private`, `public`, `email_gate`, `members_only`)
- **Zero-Server `/_tw/*` Backend:** `get_backend_state`, `configure_form`, `configure_collection`, `configure_bookings`, `configure_members`, `configure_payments` (Stripe Connect Standard checkout)
- **Daily Business Ops (Pro):** `get_analytics_summary`, `list_inquiries`, `reply_to_inquiry`, `list_bookings`, `manage_collection_items`, `configure_email_automations`, `draft_broadcast`

## Human-in-the-Loop Safety

- Every `deploy_files` call publishes to a **private HTTPS preview** — only you can click **Publish** live in Tinyworks.
- Replies to customer inquiries require explicit confirmation (`confirmSend: true`).
- Audience newsletters always save as drafts for approval before sending.

## Links

- Website: https://tinyworks.io
- Remote MCP Documentation: https://tinyworks.io/mcp/
- Pricing (Free $0 · Launch $19 · Pro $49): https://tinyworks.io/pricing/
- Privacy Policy: https://tinyworks.io/privacy/
- Terms of Service: https://tinyworks.io/terms/
