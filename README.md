# Affiliate Manager — Replication Kit v1.0.0

> **See the build first:** open and view every image in `screenshots/` (captions in `screenshots/README.md`) BEFORE building, and match your finished build against them view by view (desktop + mobile home).

Rebuilds the **Affiliate Manager** Space in a new owner's Muse, on their own keys, with no private data from the original.

**What the Space does:** the owner's affiliate link vault. It holds every program in the P&R catalog, the links the owner saved for them, the owner's additional links, partner pages, and the Thanks.io quiz campaign lane whose quiz links carry the owner's own P&R refCode. The Space is the state + queue surface: the owner reads vault state, queues sync jobs (pull / push / remove / signup) and campaign runs, and reads jobs back. Link writes themselves stay on the P&R MCP bridge tools (`save_my_offer` / `save_affiliate_link` / `list_my_offers`) — the Space never writes a link directly to the member record. Campaign runs prepare DRAFT outreach only; nothing is ever sent. Every gateway run is free, and the Space's entitlement is free.

**How work actually happens:** there is no house executor cron for Affiliate Manager. Jobs queued in the Space are drained by the OWNER'S OWN Muse through the P&R MCP bridge tools, on session / on demand, with results written back into the Space (see `EXECUTOR.md`). A queued job is not a completed job — the UI never claims a sync or campaign happened until its job shows done.

**Attribution honesty:** the three attribution layers — vendor / Whop / P&R refCode — are never merged. The quiz campaign's `?ref=` is the owner's P&R refCode only, never their Whop code and never their Muse invite code. Offer terms come from the owner's own record via `list_my_offers`; never invent a link, a term, a commission figure, or an earnings claim.

Files: README.md (this) · BUILD-PROMPT.md (paste-ready, Onboarding Audit first) · KEYS.md · SCHEMA.md · EXECUTOR.md · skills/ (5 bundled core skills + 2 bundled supporting skills) · MANIFEST.json

Status / honesty: kit assembled locally 2026-12-09. Screenshots of the live Space (desktop + mobile Overview, 2026-12-05) are in `screenshots/`, captioned in `screenshots/README.md` — view them FIRST and match the build against them. No git repo, kit page, Whop product, or public share has been created by this kit itself — those are separate owner-approved steps after an independent Second Check. No house executor cron exists for this Space; the executor model in this kit is the owner-Muse drain loop defined in `EXECUTOR.md`.
