# Sprint 2 — Deployment Readiness Prompts

> Continues numbering from `Team_Prompt_Playbook.md` (T1-P8, T2-P8, T3-P9 were the last tasks there). Same six-block structure, same rule: **don't run a prompt before its spec exists** — every spec referenced below already exists in `specs/`.

## Why this document exists

The Architect review this week found `main` in a broken state (server couldn't boot — since fixed) and roughly **60% of the 17 planned stories done**. Four are not started, five are partial. One partial item — the notification outbox has no delivery worker — undercuts one of the seven non-negotiable guarantees in `AGENTS.md`: notifications are written correctly but **never sent**. That's the highest-priority fix in this document.

**Goal: deployment-ready by next week.** "Deployment-ready" means: every guarantee in `AGENTS.md` actually holds end-to-end (not just partially), an Admin can operate the system without touching the database directly, the seeded data is real (not placeholder), and the full test suite + CI is green on `main` with both team branches merged in.

---

## Priority order and dependencies

```
1. T3-P10 Outbox delivery worker         (Team 3, no blockers — start immediately)
2. T1-P9  Finish venue-registry.md       (Team 1 Analysts, human task — no blockers, do NOT wait)
3. T2-P9  Fix Fast Refresh warning       (Team 2, trivial, no blockers)
4. T1-P10 Sync team1 branch with main    (Team 1, do this BEFORE more branch work — see note)
5. T1-P11 Admin venue & block management (Team 1, needs #4 done first)
6. T3-P11 Chain config + real reseed     (Team 3, needs #2 done first — reseed needs real venue types)
7. T1-P12 Verify utilization dashboard   (Team 1, no hard blocker, do after #5)
8. T3-P12 Escalation & delegation        (Team 3, needs #6 done first — reads approval_chains)
9. T2-P10 Real Google OAuth (OPTIONAL)   (Team 2 — Architect decision needed, see note)
10. INT-P3 Final integration + deploy    (Everyone, needs everything above)
```

**Team 1 branch note:** `team1-data-core-admin` was cut before Team 2's PR merged into `main` and hasn't synced since. A test merge shows real conflicts (not data loss — a proper merge is safe) in `specs/approval-chains.md`, `bookingController.js`, and `CHANGE_MANAGEMENT.md`. Merge `main` into your branch **before** starting T1-P11, not after — resolving three files' worth of conflicts now is far cheaper than resolving a week's more drift later.

**T2-P10 note:** Dev-mode email login (already built, works, institutional-domain-checked server-side) may be acceptable for an internal launch. Real Google OAuth is a judgment call, not a correctness gap — Architect should confirm before Team 2 spends time on it. Everything else in this document is not optional.

---

# T3-P10 · Notification outbox delivery worker

```
INSTRUCTIONS
Implement the transactional outbox delivery worker (US-C4) — the ONLY
component in this system permitted to send email. Work in server/src/lib/
only: create server/src/lib/mailer.js (the SDK wrapper) and
server/src/lib/outboxWorker.js (the worker itself). Do not modify any
controller — they already write notification_outbox rows correctly.

KNOWLEDGE
Read AGENTS.md rule 2 and specs/US-C4-notification-outbox-templates.md in
full. Read server/src/lib/templates/index.js and the six existing template
files — they already render subject/body from a payload; the worker's job is
to call them, not reimplement them. Read shared/enums.js for
NotificationStatus (PENDING | SENT | FAILED). Note that neither mailer.js nor
outboxWorker.js currently exist — you are building both from nothing, not
extending something.

EXAMPLES
Follow the existing scheduler comment in server/src/index.js
("TODO(Team 3): start the cron scheduler ... auto-expiry, escalation, and
outbox-send jobs") — that's where this worker gets started from, on an
interval (e.g. every 30s), once built. mailer.js should read SMTP_HOST/PORT/
USER/PASS from server/.env (already in .env.example) using a standard SMTP
library (nodemailer is the common choice — state why in your PR if you add
it as a dependency, per AGENTS.md hard rules).

TOOLS
You may create files in server/src/lib/ only, add one new dependency (with
justification), and run the worker locally against the local dev database
and a local/sandbox SMTP target (e.g. Mailhog, or log-only mode if no
sandbox is configured — never send to a real address in development).

GUARDRAILS
- This is the SOLE SENDER. No other file may import the mailer client —
  CI already enforces this (.github/scripts/check-mailer-imports.sh); if it
  fails, the fix is in your code, not the guardrail.
- The worker reads PENDING rows and sends only AFTER the producing
  transaction has already committed. It must never run inside another
  transaction.
- Delivery must be idempotent: running the worker twice over the same row
  sends exactly one email. Mark the row SENT (or increment attempts on
  failure) in the same operation that determines the send succeeded —
  don't leave a window where a crash between "sent" and "marked" causes a
  duplicate on the next run.
- Failed sends stay retryable with backoff. Never delete a row on failure.
- Never log a full email body (personal data).

VERIFICATION
Prove, and show me the output:
(1) a booking transaction that rolls back (e.g. hits the exclusion
    constraint) leaves ZERO outbox rows and the worker has nothing to send;
(2) a simulated provider failure leaves the row pending/retrying with no
    duplicate on eventual success;
(3) running the worker twice over the same already-sent row sends exactly
    one email;
(4) every template in server/src/lib/templates/ gets exercised at least
    once with real sample data.
Add server/tests/notification-outbox.test.js covering these. All existing
tests (npm test) must still pass.
```

---

# T1-P9 · Finish the venue registry (resume, no agent)

```
This was assigned in Team_Prompt_Playbook.md (T1-P1) and specs/venue-registry.md
still has every row marked TODO. It is now the single biggest blocker to
seeding the system with real data — Team 3's chain-config reseed (T3-P11)
depends on it. Analyst 1 + Analyst 2: finish the interviews with PGP Office /
Estate Office and fill in specs/venue-registry.md completely — every venue's
name, type, location, capacity, attributes, and which approval-chain venue
type it maps to (must match a row in specs/approval-chains.md exactly, which
IS done — Cultural Secretary, Infrastructure Secretary, and Dance Club
stakeholders already interviewed, see that file for the three real venue
types: "Estate-managed", "Hostel common rooms / common spaces", "Academic
classrooms"). Every venue in your catalogue must map to one of those three
types, or a new type + a corresponding new row in approval-chains.md agreed
with the Architect first.

Done when: no TODO remains in specs/venue-registry.md, and it's been
reviewed against the physical campus.
```

---

# T2-P9 · Fix the Fast Refresh export warning

```
INSTRUCTIONS
client/src/context/AuthContext.jsx exports both the AuthProvider component
and the useAuth hook from one file, which triggers an eslint
react-refresh/only-export-components warning (not a CI failure, but it
defeats Fast Refresh during dev — every auth-context edit force-reloads the
whole app instead of hot-swapping). Split it into the 3-file pattern README.md
already documents for context/: a provider file, a context-instance file, and
a consumer-hook file.

KNOWLEDGE
Read README.md's client/src/context/ description. Read the current
AuthContext.jsx in full before splitting it — behavior must not change, only
file layout.

TOOLS
Work only in client/src/context/. Update the one import site
(client/src/main.jsx) and anywhere useAuth is imported from the old path.

GUARDRAILS
No behavior change. Don't touch apiClient.js or any page.

VERIFICATION
npm run lint shows zero warnings on this file. npm run dev — log in, confirm
the app still works exactly as before.
```

---

# T1-P10 · Sync team1-data-core-admin with main

```
Not a coding prompt — a git task, do this yourself, don't delegate it to an
agent blindly given the conflicts involved.

1. git fetch origin
2. git checkout team1-data-core-admin && git merge origin/main
3. Resolve conflicts in: specs/approval-chains.md (keep main's version — it
   has the real stakeholder data; your branch has an earlier draft),
   CHANGE_MANAGEMENT.md (keep both entries, append yours after Team 2's),
   server/src/controllers/bookingController.js (main's version already has
   Team 3's approver-notification addition AND this week's Architect fixes
   — the state-machine and access-control fixes in particular are not
   optional, keep main's logic and reapply only your genuinely new changes
   on top).
4. Run npm run lint && npm test locally before pushing. Push the merge.

Done when: your branch has zero commits main doesn't have missing, and
lint+test are green on the merged result.
```

---

# T1-P11 · Admin venue & date-block management

```
INSTRUCTIONS
Implement US-A4: venue create/edit and venue_blocks create/delete, Admin-only.
Server work in server/src/controllers/ (extend venue.js with write handlers,
or add a new file if that reads cleaner — match whichever pattern is already
established by the time you start) and server/src/routes/api.js. Client work
in client/src/pages/ (an admin venue-management screen) and
client/src/components/.

KNOWLEDGE
Read specs/US-A4-venue-admin-blocks.md in full — it already flags a contract
gap (no CreateVenueRequest/CreateVenueBlockRequest shape in
shared/contracts.js). Raise that with the Architect before inventing the
shape yourself; don't add it to shared/ unilaterally (AGENTS.md hard rules).
Read the now-restored server/src/controllers/venue.js for the read-side
pattern to match, and server/src/middleware/auth.js's requireRole for the
Admin gate — it's already used in routes/api.js for the /admin/users routes,
follow the same pattern for these new routes.

EXAMPLES
Match bookingController.js's transaction + audit_log pattern for every
write (venue create/edit, block create/delete each get exactly one
audit_log row, same transaction).

TOOLS
Read any file; write in the folders named above. Run tests and local dev.

GUARDRAILS
- Only Admin may write venues or venue_blocks — enforced via requireRole in
  routes/api.js, never by hiding the button in the UI.
- A venue must reference a valid, existing approval_chains row for its type
  — reject creation otherwise, don't silently allow an unrouteable venue.
- A blocked date range must make the venue genuinely unbookable for that
  window, proven by a booking attempt inside it actually failing — not just
  the UI declining to show it as available.
- Blocking a window with existing active bookings does NOT cancel them —
  future requests only.

VERIFICATION
Write server/tests/venue-admin.test.js covering: a non-admin refused 403 on
every write endpoint (called directly, not through the UI); a blocked date
range rejects a booking attempt inside it; every write produces exactly one
audit_log row. Show me the passing output, plus the admin screen working
against the live local API.
```

---

# T3-P11 · Configurable approval chains + real reseed

```
INSTRUCTIONS
Implement US-C1: an Admin-only endpoint + admin screen to configure approval
chains as data. Then, once T1-P9 (venue-registry.md) is done, rewrite
server/prisma/seed.js to seed from the REAL data in specs/venue-registry.md
and specs/approval-chains.md — not the current invented "classroom"/
"auditorium" 2-tier placeholder structure. Server work in
server/src/controllers/ and routes/api.js; client work in
client/src/pages/. Seed rewrite: server/prisma/seed.js.

KNOWLEDGE
Read specs/US-C1-configurable-approval-chains.md in full — the single most
important test it describes (edit a chain, prove an in-flight booking keeps
following its ORIGINAL snapshot while a new booking follows the edited one)
is the one to get right first. Read specs/approval-chains.md for the three
real venue types and their real tier structure (Estate-managed is 4 tiers:
Student Affairs Office -> Student Affairs Chair -> Dean (Infrastructure) ->
Director; Hostel common spaces and Academic classrooms are both single-tier).
Read specs/venue-registry.md (once T1-P9 lands) for the real venue list to
seed.

EXAMPLES
Match US-C2's existing approvalController.js for how a chain's `steps` shape
is read at runtime — don't change that shape, only how it gets written.

TOOLS
Read any file; write in the folders named above plus server/prisma/seed.js.
Run migrations and seed only against your LOCAL dev database.

GUARDRAILS
- Chains are DATA. Editing a chain writes a new version to the existing
  approval_chains row; it must NEVER touch bookings or approvals.
- Chain configuration is Admin-only, server-side enforced.
- A new chain config with zero steps is rejected — every venue type must
  resolve to at least one tier.
- The reseed must use the exact office names and tier counts from
  specs/approval-chains.md — do not simplify or invent a shorter chain for
  convenience. Estate-managed venues genuinely have 4 tiers; seed all 4.
- specs/approval-chains.md notes overlapping-request conflicts are resolved
  FCFS-with-override, not a separate coordination workflow, and that EAD
  submission (15 days ahead, Estate-managed venues) isn't built in this
  iteration — don't build it now either, that's explicitly out of scope
  for this pass; just don't seed data that implies it exists.

VERIFICATION
Create a booking under chain v1, edit the chain, show me the in-flight
booking still following the ORIGINAL sequence while a new booking follows
the edited one. Then run the reseed and show me: every venue from
venue-registry.md present, every chain matching approval-chains.md's tier
structure exactly, and the full booking->approval flow working end-to-end
against the real seeded data (not the old placeholder venues).
```

---

# T1-P12 · Verify and complete the utilization dashboard

```
INSTRUCTIONS
client/src/pages/AdminOverviewPage.jsx already exists (209 lines) but the
Architect review could not confirm it's backed by a real server-side
aggregation endpoint — verify first, then complete whatever's missing.

KNOWLEDGE
Read specs/US-A5-utilization-dashboard.md in full, including its Contract
note (the four metric formulas are an Architect draft, not yet
stakeholder-confirmed — flag any that seem wrong rather than silently
"fixing" them). Read the current AdminOverviewPage.jsx to see what it
currently calls and whether that endpoint exists in server/src/routes/api.js.

TOOLS
Read any file; write in server/src/controllers/, server/src/routes/api.js,
and client/src/pages/AdminOverviewPage.jsx. Run tests and local dev.

GUARDRAILS
- Aggregate in the database (SQL), never by pulling all bookings into memory.
- Dashboard data is Admin-only, server-side enforced.
- Only Approved/Completed bookings count toward utilization/volume; Pending
  counts toward peak-demand only, per the spec.

VERIFICATION
Seed a small dataset where you can compute every metric by hand. Show me the
dashboard output next to the hand-computed values — they must match exactly.
```

---

# T3-P12 · Escalation & delegation

```
INSTRUCTIONS
Implement US-C3: the escalation sweep for stalled approvals and delegation
for unavailable approvers. Work in server/src/lib/scheduler.js (new file,
started from server/src/index.js's existing TODO comment) and
server/src/controllers/. Needs T3-P11 done first — reads real
escalationWindowHours values from the real seeded chains.

KNOWLEDGE
Read specs/US-C3-escalation-delegation.md in full, including its Contract
note: shared/entities.js has no field tracking whether a step has already
escalated. Raise this with the Architect for a schema change (a small
addition to the snapshot step shape, via a reviewed migration) before
building the sweep — don't work around the gap by inferring escalation state
some other way.

EXAMPLES
Follow the outbox-write pattern already established in approvalController.js
and bookingController.js for how escalation notifications get queued.

TOOLS
Read any file; write in the folders named above. Run locally with a
shortened sweep interval for testing.

GUARDRAILS
- Escalation NEVER changes booking status and NEVER auto-approves — flag and
  notify only, the booking stays Pending until a human decides.
- Delegation resolves the EFFECTIVE approver at DECISION TIME, not at
  booking or delegation creation.
- All notifications go through notification_outbox only — never call the
  mailer directly from here (CI enforces this).
- Escalation and delegation must compose: define and test what happens when
  a step's approver has delegated AND the step has also escalated.

VERIFICATION
Show me: a stalled step gets flagged and produces outbox rows for the next
tier; escalation does not change booking status; a delegated step is
actionable by the substitute and refused for the original; the combined
delegation-plus-escalation case behaves as specified. Add
server/tests/escalation-delegation.test.js covering all four.
```

---

# T2-P10 · Real Google OAuth (OPTIONAL — confirm with Architect first)

```
Only start this after the Architect confirms dev-mode login isn't
acceptable for launch. If confirmed: implement the real Google OAuth
callback flow per specs/US-B1-sso-session.md, replacing (or sitting
alongside, dev-mode kept for local testing) the current email-based
/auth/login. The institutional-domain check must move from the current
string-split-on-@ check to reading the verified hosted-domain claim on the
Google ID token server-side — never trust a client-side domain hint. Reuse
the existing lib/jwt.js token issuance unchanged; only the identity
verification step changes.
```

---

# INT-P3 · Final integration + deploy

```
INSTRUCTIONS
Once T3-P10, T1-P9 through T1-P12, and T3-P11/T3-P12 are all merged to main:
run the complete regression suite, reseed with real data, and deploy to a
staging environment.

KNOWLEDGE
Read README.md's Deployment section. Read CHANGE_MANAGEMENT.md and correct
its Team 2 entry if it's inaccurate against what's actually shipped by then
(it currently claims 25/25 tests passing across 6 suites — verify that
number for real before the next entry, don't just copy it forward).

TOOLS
Full repo access. Do NOT deploy to a real production host without the
Architect's explicit go-ahead — staging only, and confirm the target
(Render/a VM/other — nothing is configured yet) before starting.

GUARDRAILS
- No new features in this pass. Fix only what verification finds.
- Commit a pg_dump snapshot to db_backups/ before the reseed migration, per
  README.md's mandatory pre-migration step.
- Never weaken or skip a failing test to make the suite green.

VERIFICATION
Run npm run lint && npm test clean on main. Confirm both team branches are
fully merged (git log --all --graph shows no unmerged team commits). Walk
the full demo path live: institutional sign-in -> search -> real venue ->
submit -> routed through the REAL chain for that venue type -> approved at
every tier -> email actually arrives (not just queued) -> public board shows
it busy with no identity leak -> audit trail is complete and gapless. Show
me the full trace plus the staging URL.
```
