# EXECUTOR — Affiliate Manager

There is NO house executor cron for Affiliate Manager. Do not invent one. Sync and campaign jobs queued in the Space are drained by the OWNER'S OWN Muse through the P&R MCP bridge tools. A replicated Space is live only when this drain loop is wired and understood by the owner's Muse — the Space itself never calls the bridge directly.

## The drain loop (on session / on demand)

Each drain, run by the owner's own Muse in session or when the owner asks:

1. Read queued jobs in the Space (`affiliate_list_jobs` with status `queued`, or the in-Space job list in `getState`). None = drain is done, no report.
2. Per queued job, execute through the P&R MCP bridge tools on the owner's own record:
   - **pull** — read the owner's saved links via `list_my_offers` and write the result back into the Space.
   - **push** — write the queued link change via `save_my_offer` (catalog links) or `save_affiliate_link` (additional links), exactly as queued — never invent, shorten, or substitute a link or a term.
   - **remove** — remove the named link via the bridge tool the job names, only for the step the job carries.
   - **signup** — queue-only in the source Space: signup jobs are not drained by the generic sync lane; leave them queued and surface them to the owner rather than acting on them silently.
   - **campaign** — prepare the Thanks.io quiz campaign run as DRAFT outreach only: personalized quiz links carrying the owner's own P&R refCode (never their Whop code, never their Muse invite code). Nothing is ever sent, posted, or published.
3. Write back the outcome for every job touched: `completeSyncJob` on success, `failSyncJob` with the exact reason on failure. A job is not done until its write-back lands and reads back in the Space.
4. Never claim a sync or a campaign happened from the queue alone — the job's done status in the Space is the only proof.

Replication kit jobs are NOT drained by a cron either: they queue in the Space and are assembled by the owner's Muse in session via queue + write-back (the panel says so honestly). No dedicated replication cron is invented.

Transient errors: wait ~60s, retry up to 3x; a recovered call counts as success; never blindly retry a write whose outcome is unknown — read back first.
