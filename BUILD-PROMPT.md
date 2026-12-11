# BUILD-PROMPT — Affiliate Manager

> **See the build first:** open and view every image in `screenshots/` (captions in `screenshots/README.md`) BEFORE building, and match your finished build against them view by view (desktop + mobile home).

**Kit version 1.0.0 · For the receiving agent. Paste this whole file as the build prompt; run Step 0 + Step 1 first, in order, before any build step.**

You are building a copy of the **Affiliate Manager** for its new owner, in their Muse, on their account. The kit's files are your spec: `SCHEMA.md`, `EXECUTOR.md`, `KEYS.md`, `skills/` (bundled core skills — install them first), `README.md` (what the Space does, the state + queue model, and the drafts-only rule).

Ground rules that do not bend:
- Nothing publishes, sends, or spends without the new owner's explicit approval for that specific item. Silence is not acceptance.
- Never invent a link, offer term, commission figure, metric, or result. Offer terms come from the owner's own record via `list_my_offers`; anything unverified is labeled Unverified.
- Keys are names-only in this kit. Every value enters only through the new owner's secure entry — never chat, never a file, never memory.
- Link writes stay on the P&R MCP bridge tools (`save_my_offer` / `save_affiliate_link` / `list_my_offers`). The Space is the state + queue surface; it holds no keys, endpoints, or secrets.
- Campaign runs prepare DRAFT outreach only — nothing is ever sent. Queue + write-back only: a job is done only when its write-back lands and reads back in the Space.

---

# Step 0 + Step 1 — the Onboarding Audit (canonical text, verbatim)

# Onboarding Audit — drop-in for every replication kit's BUILD-PROMPT
## Dave's order, 2026-11-27 · Goes in as Step 0 + Step 1, before any build step

The receiving Muse runs this audit FIRST, in the recipient's own Muse, in one
sitting. It answers two questions with evidence, not assumptions: **which skills
does this kit need vs which do I already have**, and **which keys does this kit
need vs which are already connected**. Then it walks the user through only the
gaps, one at a time, with `skip` always allowed.

---

## Step 0 — Skills audit (need vs have)

1. Read the kit manifest's skills list: core (the Space cannot run without them)
   and supporting (better with them; each carries a named fallback).
2. Check what is already here: search the skill catalog (`muse.skill_search`)
   for each named skill and check the local skills library. A skill counts as
   HAVE only when it is discoverable by name — "probably installed" is not a state.
3. Show the user ONE short table before installing anything:

   | Skill | Role | Status |
   |---|---|---|
   | … | core / supporting | Have ✓ / Missing — bundled in kit / Missing — fallback: … |

4. Install the missing bundled skills from the kit's `skills/` folders, then
   re-verify each is discoverable. A core skill that is still not discoverable
   after install is a STOP: report it, do not build around it.
5. A missing supporting skill never blocks: record which fallback will run.

## Step 1 — Keys walkthrough (need vs have, one at a time)

For each row of the kit's KEYS checklist, in required-first order:

1. **Check first, ask second.** Check whether the service is already connected
   (connector status / saved-or-not read-back). Already connected + verified =
   mark Connected ✓ and move on — never re-ask for a key the user already has.
2. **Learn first.** One line on what this key unlocks in THIS Space, in plain
   language, before any ask.
3. **Required or optional, said out loud.** Optional keys are offered, never
   pushed; declining one names what lane stays off, nothing more.
4. **Where they get their own.** The official site + the exact page, from the
   KEYS row — never a search guess, never the original owner's key.
5. **Secure entry only.** The key goes into the secure entry card / the
   service's own connect flow. Never in chat, never in a file, never in memory
   or Mnemos. Before the first key ask, say this once, plainly: where keys are
   stored, that read-back only ever shows saved-or-not, and that they can
   delete a key anytime.
6. **Verify, then move on.** Run the KEYS row's named verification call. Pass =
   Connected ✓. Fail = suspect our side first (storage format, request shape),
   fix and retry once; still failing = mark Unverified with the real error and
   continue — one bad key never blocks the rest of the walkthrough.
7. **Skip is a complete answer.** A skipped key is recorded as Skipped, the
   lanes that need it stay visibly off, and the user is never nagged about it
   again in this onboarding.

## Setup report (ends onboarding, gates the build)

Before Step 2 (the build) starts, give the user the report and wait for their go:

- **Skills:** have / installed now / missing-with-fallback (from the Step 0 table)
- **Keys:** connected + verified / skipped / unverified-with-reason
- **Lanes that will be off** because of a skip or a missing supporting skill
- Anything Unverified, labeled as such — never presented as ready

Rules that bind the whole audit: names and purposes only, never a key value;
nothing publishes, sends, or spends without the new owner's per-item approval;
the audit is Muse's labor — the user's only hands are pasting their own keys
into secure entry and tapping go on the setup report.


---

# Step 2 — Build the Space

1. **Install the bundled skills first** (Step 0 already verified them). Core: `plunder-and-riffle`, `affiliate-content`, `replicate-space`, `space_build_brief`, `design-engine`. Supporting — also bundled in full in `skills/` (each with fallback): `referrals` (fallback: referral tracking stays manual), `gpt-researcher` (fallback: catalog facts alone).
2. **Create the Space** named "Affiliate Manager" on the P&R master Design Engine contract (paper #FBFAF7, ink #1E2B24, green #234434 as the ONE accent, Cormorant Garamond display + DM Sans body, 16px cards, stat tiles + preview cards + one obvious next tap). Run the gates: two-pass critique, screenshot 5-width finish gate, WCAG checklist, axe-core on the rendered page.
3. **Build the data model** exactly as `SCHEMA.md` — links, sync_jobs, meta, token_campaigns, token_grants, the rotator tables, bridge_calls, and the replication tables with this kit's manifest stored at build time.
4. **Build the action surface** — the in-Space actions plus the gateway subset and the 4 replication actions in `SCHEMA.md`. The gateway subset is: `affiliate_get_state`, `affiliate_queue_sync_job`, `affiliate_queue_campaign_run`, `affiliate_get_job`, `affiliate_list_jobs`. Sync job kinds are pull / push / remove / signup; campaign runs queue one Thanks.io quiz campaign run whose quiz links carry the owner's own P&R refCode. First setup seeds no queued jobs.
5. **Wire the executor model** exactly as `EXECUTOR.md`: there is NO house executor cron for this Space — sync/campaign jobs queued in the Space are drained by the owner's own Muse through the P&R MCP bridge tools, on session / on demand, with write-back into the Space. A Space whose drain loop is not wired is a dead Space — do not report done, and run one live verification per lane below.
6. **Wire the Replicate button**: header, top-right, labeled **⧉ Replicate**, mobile-visible (header wraps, never clipped). Panel renders ONLY from the stored replication manifest (skills, KEYS rows names-only, actions, schema summary, executor note, giver/receiver how-to) and carries **Copy Build Prompt** (this file, verbatim) and **Give to Muse** (`queueReplicationKit`). Write-back accepts only an https kit-page URL. Zero "Download Kit" wording anywhere.
7. **One verification per lane, live, before you report:** read the vault state and read it back · queue one sync job and read it back, drain it via the bridge tools, and read its done status back · queue one campaign run and read the draft-only job back · queue one replication kit job and read its status back. Report each with its read-back, not your intention.
8. **Setup report (close):** skills have / installed / missing-with-fallback · keys connected / skipped / unverified · lanes that stay off · every verification above with its result · anything Unverified, labeled. Then stop — git, kit page, and Whop are separate owner-approved steps after an independent Second Check.
