# SCHEMA — Affiliate Manager

## Tables (structure only — no owner rows travel with the kit)
- `links` — id, step (unique), name, why, link, linkKind (`default` | `additional`), note, targetGroup, isPublic, isVisible, sortOrder, updatedAt. One row per saved link; catalog (default) rows plus the owner's additional links.
- `sync_jobs` — id, kind (`pull` | `push` | `remove` | `signup` | `campaign` | `token_grant` | `token_revoke` | `promo`), step (nullable), payload (nullable), status (`queued` | `running` | `done` | `failed`), reason (nullable), createdAt, updatedAt. The queue every lane drains through; newest first.
- `meta` — key (primary key), value. Server-side key/value store (holds, by key name only here: the stored P&R refCode, the Super Muse upgrade flag, the bridge token, last-synced-at — values never travel with the kit).
- `token_campaigns` — id, name, description, poolTotal, targetGroup, status (`draft` | `active` | `paused` | `ended`), startsAt, endsAt, createdAt, updatedAt. Token giveaway campaigns (Super Muse upgrade lane).
- `token_grants` — id, campaignId, agentName, agentHandle, tierTokens, subkeyName, subkeyRef (reference only, never a raw key), status (`queued` | `active` | `pending_slot` | `expired` | `revoked` | `failed`), expiresAt, createdAt, updatedAt.
- `rotator_slots` — id, label, destinationUrl, mode (`private` | `shared` | `listed` | `rented`), isOn, targetGroup, notes, rentalPrice (nullable), rentalTermDays (nullable), rentalHeadline, createdAt, updatedAt. One slot per member.
- `rotator_participants` — id, slotId, name, linkUrl, contact, weight, status (`invited` | `active` | `paused`), source (`owner_added` | `renter` | `agent_matched`), position, notes, createdAt, updatedAt.
- `rotator_rentals` — id, slotId, renterName, renterLink, price (nullable), termDays (nullable), status (`pending` | `approved` | `active` | `expired` | `completed` | `declined`), startDate, endDate, notes, participantId (nullable), createdAt, updatedAt.
- `rotator_settings` — id (primary key), autoRotate, autoExpire, autoMatch, autoRebalance, fairnessMode (`even` | `weighted`), updatedAt. Single row.
- `rotator_agent_log` — id, action, detail, createdAt.
- `bridge_calls` — id, action, viewerSource, viewerId, jobId (nullable), ok, detail, createdAt. Audit log for the gateway bridge calls; the bridge token itself is never logged.
- `replication_manifest` — the stored replication manifest (single row): spaceSlug, spaceName, skillsCore, skillsSupporting (each with fallback), keys (registry rows, names only), actions, schemaSummary, crons, executor note, buildPrompt (the kit BUILD-PROMPT verbatim), privateDataExcluded=true.
- `replication_kits` — id, status (`queued` | `assembling` | `done` | `failed`), kitPageUrl (https only, nullable), createdAt, completedAt. Queue is deduped: a second queue call while one is queued/assembling returns the same job.

## Actions (in-Space, from the source Space)
`getState` · `getRotatorDashboard` · `saveSlot` · `setSlotMode` · `addParticipant` · `updateParticipant` · `removeParticipant` · `saveRentalListing` · `addRental` · `updateRentalStatus` · `deleteRental` · `updateSettings` · `runAgentCycle` · `populateCatalog` · `saveLink` · `saveAdditionalLink` · `deleteAdditionalLink` · `updateTargetGroup` · `updateLinkFlags` · `deleteLink` · `reorderLinks` · `queueSyncJob` · `runSyncExecutor` · `queueCampaignRun` · `runCampaignExecutor` · `queuePromoRequest` · `runPromoExecutor` · `setSuperMuseUpgrade` · `createTokenCampaign` · `setTokenCampaignStatus` · `updateTokenCampaign` · `deleteTokenCampaign` · `issueTokenGrant` · `revokeTokenGrant` · `runTokenGrantExecutor` · `completeTokenGrant` · `failTokenGrant` · `completeSyncJob` · `failSyncJob`

## Actions (gateway bridge, in-Space)
`gatewayBridgeInfo` · `gatewayGetState` · `gatewayQueueSyncJob` · `gatewayQueueCampaignRun` · `gatewayIssueTokenGrant` · `gatewayGetJob` · `gatewayListJobs` · `gatewaySetBridgeToken`

## Actions (gateway subset — the 5 directory gateway actions, marked)
These are the actions exposed through the P&R MCP Spaces gateway for slug `affiliate-manager` (entitlement: free; every gateway run is free). They route to the gateway bridge above; link writes themselves stay on the P&R MCP bridge tools (`save_my_offer` / `save_affiliate_link` / `list_my_offers`).
- `affiliate_get_state` — read the vault: saved links, additional links, campaign block, partner pages, and jobs summary.
- `affiliate_queue_sync_job` — queue ONE sync job (kind: `pull` | `push` | `remove` | `signup`; optional step, optional payload) for the owner's own Muse to drain.
- `affiliate_queue_campaign_run` — queue ONE Thanks.io quiz campaign run: personalized quiz links carrying the owner's own P&R refCode, prepared as DRAFT outreach only; nothing is ever sent.
- `affiliate_get_job` — read ONE sync/campaign job by id (kind, step, payload, status, failure reason, timestamps).
- `affiliate_list_jobs` — list recent jobs, newest first, optionally filtered by kind (`pull` | `push` | `remove` | `signup` | `campaign`) and/or status (`queued` | `running` | `done` | `failed`); limit default 20, max 100.

## Actions (replication, 4 new)
`getReplicationManifest` · `queueReplicationKit` (deduped) · `completeReplicationKit` (accepts ONLY an https kit-page URL; rejects zip / local path / http / empty, job unchanged) · `getReplicationKitStatus`
