# Tinyworks Extension for Gemini CLI

Build, preview, host, and run real business websites directly from **Gemini CLI** using Tinyworks' Remote MCP server (`https://app.tinyworks.io/api/mcp`).

## Install

```bash
gemini extensions install https://github.com/christophersherman/tinyworks-gemini-extension
```

When prompted (or by running `/mcp auth tinyworks`), complete browser OAuth 2.1 + PKCE sign-in with your free Tinyworks account (GitHub, Google, or email link). No static API keys required.

## What you can do

- **Build and preview** with `list_sites`, `create_site`, `deploy_files`, `get_site`, `read_file` and `get_capabilities`. Free includes a seven-day live trial. Check the returned trial status for each site.
- **Media & Lead Magnets:** `list_media`, `upload_media`, `set_media_access` (`private`, `public`, `email_gate`, `members_only`)
- **Zero-Server `/_tw/*` Backend:** `get_backend_state`, `configure_form`, `configure_collection`, `configure_bookings`, `configure_members`, `configure_payments` (Stripe Connect Standard checkout)
- **Daily Business Ops (Pro):** `get_analytics_summary`, `list_inquiries`, `reply_to_inquiry`, `list_bookings`, `manage_collection_items`, `configure_email_automations`, `draft_broadcast`

## Human-in-the-Loop Safety

- `deploy_files` creates a private preview. Review it in Studio and click **Publish**. On connections with `publish_site` and your permission for that site, you can also approve the exact revision in chat.
- Replies to customer inquiries require explicit confirmation (`confirmSend: true`).
- Audience newsletters always save as drafts for approval before sending.

## Links

- Website: https://tinyworks.io
- Remote MCP Documentation: https://tinyworks.io/mcp/
- [Plans and pricing](https://tinyworks.io/pricing/)
- Privacy Policy: https://tinyworks.io/privacy/
- Terms of Service: https://tinyworks.io/terms/
