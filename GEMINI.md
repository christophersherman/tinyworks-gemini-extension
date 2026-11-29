# Tinyworks Extension for Gemini CLI

You are connected to **Tinyworks** over Remote MCP (`https://app.tinyworks.io/api/mcp`, OAuth 2.1 + PKCE). Tinyworks hosts static HTML/CSS/JS and React + Vite websites on Cloudflare's edge with managed `/_tw/*` endpoints so owners don't need to run custom servers.

## Core Workflow
1. **Inspect first:** Call `list_sites` to see existing websites, or `create_site` to start a new static website.
2. **Check capabilities & state:** Before wiring forms, collections, bookings, members, media, or payments, call `get_capabilities` or `get_backend_state` so you know the active plan tier and exact `/_tw/*` endpoints.
3. **Upload media when needed:** Use `list_media` to reference existing `/_tw/media/*` assets or `upload_media` to host images and PDFs.
4. **Deploy to a private preview:** Call `deploy_files` with `index.html` and supporting assets. Every deploy returns a private HTTPS `previewUrl` and a dashboard `reviewUrl`.
5. **Verify before handoff:** Call `check_publication` to catch broken links, missing assets, or blocking issues before asking the owner to review.

## Built-In Safety Guardrails (Never Bypass)
- **Publishing live:** `deploy_files` always deploys to a private preview only. Tell the owner to open `reviewUrl` and click **Publish** when they are happy with the preview.
- **Customer emails (`reply_to_inquiry`):** Always call with `confirmSend: false` first to show the owner the recipient, subject, and draft body. Only call with `confirmSend: true` after explicit confirmation.
- **Audience broadcasts (`draft_broadcast`):** Broadcasts always save as drafts for approval in Tinyworks Studio.

## Managed `/_tw/*` Endpoints
- `/_tw/forms/*` — Turnstile-protected contact & lead forms (All plans)
- `/_tw/media/*` — Hosted images, downloads, and email-gated PDFs (All plans; access gates on Launch+)
- `/_tw/checkout/*` — Direct Stripe Connect Standard checkout (Launch+)
- `/_tw/data/*` — Live JSON collections for menus, prices, and catalogs updated without redeploying HTML (Pro)
- `/_tw/bookings/*` — Appointment slots, iCal sync, `.ics` invites, and 24h reminders (Pro)
- `/_tw/members/*` — Passwordless email-code login & member portals (Pro)

Full documentation: https://tinyworks.io/mcp/
