# Privacy Policy

Last updated: 2026-11-27

This Privacy Policy explains how the Decrypt game (the "App") handles data when used on Reddit.

## 1. Data We Process

The App processes the following categories to provide gameplay:

- A Reddit account identifier and installation identifier. These remain in
  installation-scoped Devvit Redis. Before an identifier is sent to durable
  storage, it is replaced with a versioned HMAC-SHA256 subject.
- An internal random player ID and generated public alias. Public leaderboards
  use these identifiers instead of a raw Reddit user ID.
- Gameplay and progression data, including sessions, attempts, puzzle progress,
  mistakes, powerups, wallet balance, inventory, quests, streaks, ratings,
  leaderboard results, and aggregate engagement.
- Community challenge submissions, moderation state, votes, and creator
  acclaim. Reddit usernames and avatars used for local display remain in
  Devvit Redis and are not stored in Supabase. Reddit post identifiers are
  replaced with a separately keyed HMAC subject before durable processing.
- Purchase fulfillment data. Raw Reddit order IDs may remain only in
  provider/payment detail held in Devvit Redis for up to 30 days. Replay and
  migration records use a separately keyed HMAC order subject. Durable storage
  receives that subject, normalized product effects, fulfillment and refund
  status, immutable grant summaries and item digests, entitlement state, and
  idempotency receipts.
- Operational migration records. Quarantine records contain a hashed source
  reference and validation error, not the malformed source record.
- Compliance retry records contain internal player IDs, HMAC subjects, and
  non-secret routing data; they do not contain raw Reddit account or order IDs.

## 2. How We Use Data

We use data to:

- Provide the game experience, leaderboards, and rewards.
- Prevent abuse and ensure fair play.
- Fulfill in-app purchases and update inventory.
- Monitor app health and resolve errors.
- Migrate durable game state safely and reconcile storage results.

## 3. External Services

The App uses a language model (Google Gemini) to generate daily puzzles. Generation prompts
contain configuration and content constraints and do not include player
identifiers.

Where durable storage is enabled for an installation, the App uses Supabase
hosted PostgreSQL and its HTTPS Data API. Requests are server-to-server from
Devvit. Supabase Auth, Realtime, Storage, and client-side Supabase access are
not used. The iframe never receives a Supabase secret. Exact Supabase project
hostnames must be approved in the App's Devvit HTTP permissions before this
feature is enabled.

Supabase may process database records and operational backups as a service
provider. Development and production use separate Supabase projects, each
with its own keys and data. Production durable
storage must not become authoritative until backup and restore controls have
been validated.

## 4. Data Retention

- Active Redis sessions normally expire after approximately one hour. A
  session interrupted by a storage outage may be preserved for up to 24 hours.
- Detailed daily quest and leaderboard projections are retained for 90 days.
- When PostgreSQL payment storage is enabled, provider/payment processing
  detail is retained for 30 days and then scrubbed. The HMAC order subject,
  order and refund status, operation receipts, immutable typed grant summary,
  item digest, and entitlement state are retained so fulfillment and refund
  replays remain consistent. These records remain until player deletion or App
  retirement, except where a longer minimum record is required to prevent a
  duplicate grant or refund.
- Migration audit and quarantine data is retained for 90 days after migration
  completion.
- Records that let a moderation action be retried safely expire after 7 days.
- Temporary leaderboard rebuild snapshots contain only internal player IDs and
  scores, expire after 24 hours, and drop an erased player's rows when that
  player is deleted.
- Compliance requests do not expire before successful completion. Invalid
  compliance payloads are quarantined for operator review instead of being
  treated as completed.
- Progression, aggregate results, entitlements, community history, and puzzle
  history are retained until player deletion or App retirement.
- An irreversible tombstone for an erased internal player ID and a minimal
  erasure receipt may be retained permanently to ensure that ID is never
  reassigned. They do not contain the deleted profile or gameplay history.
- If Supabase backups are enabled, a backup may retain deleted records until
  that backup rotates out under the provider's backup schedule. Backups are
  for whole-system recovery and are not used to restore an individual deleted
  player.

## 5. Data Sharing

We do not sell data or share it for advertising, profiling, or marketing.
Reddit, Devvit infrastructure, Supabase (when enabled), and the puzzle
generation provider process only the data needed to operate their respective
parts of the App.

## 6. User Rights

Open Settings and choose **Delete my data** to erase discoverable player data,
submitted challenges, votes, entitlements, and progression. Deletion is
idempotent and fences the erased internal player ID against future mutations.
The App reports `completed` only when all discoverable work succeeds. If a
required service is temporarily unavailable, it reports `queued` and retains
a compliance job until the remaining work succeeds. A later App visit creates
a new internal player ID rather than reusing the erased one. Reddit retains
data it controls, including Reddit account, post, comment, and payment records,
under Reddit's own policies.

Because Devvit Redis does not provide a global key scan, the App can guarantee
deletion for indexed and otherwise discoverable records. Legacy orphan keys
that were never indexed and are never accessed cannot be enumerated; lazy
access paths must delete or migrate them when discovered.

## 7. Changes to This Policy

We may update this policy to reflect changes in the App or platform requirements. Continued use after updates indicates acceptance.

## 8. Contact

For privacy questions, contact the moderators of the subreddit where the App
is installed or send a Reddit message to the app account.
