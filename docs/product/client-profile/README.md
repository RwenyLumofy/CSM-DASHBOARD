# Client Profile

**Status:** Partially verified

## Summary

Everything Signal knows about one account, in ten tabs, plus the header card and the CS
Pulse panel. It is the product's main write surface — most records in Signal are created
here.

## Purpose

Replaces the three-system hunt (HubSpot / Intercom / Metabase) with one page, and holds
the records that none of those systems have: the qualitative read, stakeholder
intelligence, delivery projects, notes, and the account's use-case implementations.

## Intended users

Operators who own the account (full write), Admin and Super Admin (write on any account),
Guest (read-only), and Support / Implementation / Revenue as readers.

## Entry points

- **Route:** `/clients/[id]`
- **Navigation path:** Sidebar → Clients → account row
- **Links in from:** Today priorities and lanes, the Action list, Insights panels, the
  Use Case Universe's associated-accounts list, notifications.

## Information architecture

1. **Back link** to the directory.
2. **`ClientHeaderCard`** — name, ARR, health score and tier, owners, renewal.
3. **`ChurnReasonBanner`** — shown when the account is churned and tagged.
4. **`CsPulsePanel`** — the CSM's qualitative read, with a capture drawer.
5. **`AccountTasks`** — `today_tasks` filtered to this account. The *same rows* the Today
   board reads: one dataset, two views. A **Tasks** button ("N open", plus "M overdue"
   when any are missed) opens a sidebar where tasks are added, completed, edited in place
   and pushed a week. See [Account Tasks](account-tasks.md).
6. **Ten tabs** ([`ClientProfileTabs.tsx:212-223`](../../../components/clients/ClientProfileTabs.tsx)):

| Tab | Contents |
|---|---|
| General information | Property-definition fields grouped by Contract / Package & product, plus deal fields, deal dates, and the [Tech stack](tech-stack.md) section |
| Stakeholders | Stakeholder profiles, roles, relationship map |
| Communication | Synced emails and meetings |
| Attachments | Uploaded files (Supabase Storage), categorised |
| Usage | Metabase adoption metrics and history |
| Support | Intercom tickets, first-response, SLA |
| Satisfaction indicator | CSAT / Platform CSAT / NPS |
| Project Management | Projects → milestones → tasks |
| Notes | Rich-text notes (TipTap, sanitised) |
| Action list | This account's generated `client_actions` |

## Primary workflows

### Open a profile
1. **Trigger** — click an account.
2. **System behaviour** — `getClientForProfile(id)` first applies the read gate. If that
   returns null **and** a database is configured, it re-reads the raw row to *disambiguate*
   "doesn't exist" from "you can't see it", so a genuinely missing account gets a real 404
   and an out-of-scope one does not become a confusing empty page.
3. **Result** — the page renders with `mayEditClient` resolved server-side, which decides
   what is editable.
4. **Failure** — `notFound()` for a missing account; DB unreachable also returns null.

### Edit account data
1. **Trigger** — any field editor or drawer.
2. **Preconditions** — `canEditClient(client)`.
3. **System behaviour** — the server action calls `denyClientWrite(clientId)` **again**.
   The UI gate only decides what renders; the action gate is the real permission.
4. **Result** — write persisted, page revalidated.
5. **Failure** — the action returns `{ ok: false, error }`; the message is deliberately
   identical for "absent" and "not visible" so an id-guesser cannot enumerate accounts.

### Record an ARR event
1. **Trigger** — ARR actions on the header card.
2. **System behaviour** — appends to the ARR ledger; the running balance is re-stamped
   across all events (`withRunningBalance`).
3. **Result** — account ARR, portfolio ARR, NRR/GRR and the churn analysis all change.
4. See [ARR business rules](../../business-rules/arr-and-revenue-movement.md).

### Capture CS Pulse
1. **Trigger** — the Pulse panel or drawer, or the Today pulse-due nudge.
2. **System behaviour** — writes `clients.properties.cs_pulse` through the atomic
   `properties || patch` merge, so two concurrent writers cannot clobber each other's keys.
3. **Result** — the pulse's freshness resets; the account leaves the pulse-due queue.
4. See [health](../health/README.md).

### Associate a use case and record an implementation
1. **Trigger** — the use-case section on the profile.
2. **System behaviour** — associates a **definition id** and stores an **implementation**
   on the client (`clients.properties.use_case_implementations`).
3. **Rule** — editing the account's objective, owner, status or dates **never touches the
   canonical definition**, and editing the definition never overwrites account data.
4. See [use-case-universe](../use-case-universe/README.md).

### Reassign an owner
Super Admin only, on every path — not just in the UI (commit `13d0772`).

## Fields and data

Client fields are **admin-defined** (`property_definitions`), grouped `contract` and
`product`, so this documentation cannot enumerate them — they change per workspace.
Deal fields and deal dates are fixed and listed in
[`ClientProfileTabs.tsx:321-352`](../../../components/clients/ClientProfileTabs.tsx):

- **Deal dates:** invoice sent · kick-off meeting · launch · platform start · platform end ·
  global library start · global library expiry.
- **Deal fields:** deal name · amount · acquisition channel · Account Executive · licences ·
  complementary licences · user price · contract length (years) · module · use case ·
  global library · global library licences.

**Deal fields are synced from HubSpot and never written back.** In-app edits are stored as
*overrides* and applied on read (`lib/deal-overrides.ts`). The stored HubSpot value is
preserved.

#### *Employees* on General information — and the segment that follows it

**Status:** `Partially verified` (2026-10-28) — the derivation is tested
([`lib/segment.test.ts`](../../../lib/segment.test.ts), 5 tests); the write path is read-only
verified and has not been exercised in a browser.

*Employees* is a **client-level column**, not a deal field, and it is edited inline on this tab
(`components/clients/ClientProfileTabs.tsx` → `EditableField`, `target={{ core: "employees" }}`).
Unlike a deal field it writes the `clients.employees` column directly and pins it in
`__field_overrides`, so the HubSpot sync never reverts it
([`lib/client-overrides.ts`](../../../lib/client-overrides.ts)).

**Since 2026-10-28, correcting it also moves the account's segment.** The inline editor sends
that one field, which is the condition `updateClientFields` requires, so the derived segment
(Enterprise ≥ 250 · Mid-market ≥ 50 · SMB below) is recomputed and written in the **same save**
rather than waiting for the next sync. The derived segment is deliberately *not* marked as an
override, so a later correction keeps moving it. A segment someone set **by hand** is never
recomputed — that is the escape hatch for an account whose HubSpot record carries a global
company's headcount rather than the local entity's. Full rule:
[segmentation](../../business-rules/segmentation.md) ·
[decision 0028](../../decisions/0028-the-segment-follows-the-headcount-unless-a-human-sets-it.md).

**Two cautions, both verified by reading:**

- **The segment is not displayed on this page.** There is no Segment field on any Client
  Profile tab, so a CSM correcting the headcount cannot see the band move. It is visible in the
  **Edit account** drawer, the directory's CSV export, the Notion export and the API.
- **The Edit account drawer now behaves the same way**, though by a different route: it
  re-posts every core field on save, so the repository marks the segment as a human's choice
  only when the incoming value **differs** from the stored one, and otherwise derives it from the
  headcount in that save
  ([segmentation R3a](../../business-rules/segmentation.md#r3a--the-segment-is-compared-not-just-received)).
  The two screens agreed only from later on 2026-10-28; see
  [contradictions — RESOLVED](../../known-limitations/contradictions.md#correcting-a-headcount-moves-the-segment-on-one-screen-and-pins-it-on-the-other--resolved).
- The inline editor is optimistic and does **not** revalidate the route on success, so even a
  field that *is* rendered elsewhere on the page will not refresh until the next navigation.

### Contracts & deals card

**Status:** Verified (implementation read; Expansion tab also checked locally on the test DB,
2026-10-08)

The General information tab's **Contracts & deals** card (`DealsTabs` in
[`ClientProfileTabs.tsx`](../../../components/clients/ClientProfileTabs.tsx)) splits the
account's deals into five tabs: **Sales** (any non-CS pipeline), **Renewal**, **Expansion**,
**Confirmed Churn** and **Downgrade** (CS-pipeline deals by category). Each tab's count is its
row count. The card is shown when the account has at least one HubSpot deal **or** at least
one Won Expansion-page opportunity.

**The four CS-pipeline tabs are history only, as of 2026-10-22.** The HubSpot sync no longer
pulls CS-pipeline deals, so these tabs keep the rows already synced and gain no new ones; what
happens after a sale is recorded on the [Contract tab](#contract-tab-preview) and the
[Expansion page](../expansion/README.md)
([decision 0026](../../decisions/0026-hubspot-owns-the-closed-won-sale-signal-owns-every-movement-after-it.md)).
The rows that are there are unchanged and **still counted in the account's ARR**, and the
**tracked checkbox is still how a superseded deal is taken out of it** — an account whose
renewal synced before the change counts both the sale and the renewal until a CSM unticks one.
The tabs, their grouping and the checkbox are untouched by the change; only the supply of new
rows stopped.

**Expansion tab.** Since 2026-10-08 it lists two kinds of row:

1. **Won opportunities from the [Expansion page](../expansion/README.md)**, listed first.
   Built on the server in
   [`app/(app)/clients/[id]/page.tsx`](../../../app/(app)/clients/[id]/page.tsx) from the
   same scoped read as the profile's Expansion card (`getExpansionForClient`), filtered to
   `outcome = "won"`, and passed only when `canSeeExpansion(role)` — a guest gets an empty
   list. Each row shows the opportunity name, a **Won on the Expansion page** badge, the Won
   date, **Counted in ARR** or **Not added to ARR yet** (from `arrRecorded`), the final ARR,
   and **Open on Expansion →** (`/expansion?opportunity=<id>`). These rows have **no tracked
   checkbox**: their ARR reaches the account through the ARR ledger when "ARR recorded" is
   ticked on the Expansion page (see [Expansion](../expansion/README.md)). They count in the
   tab's number.
2. **HubSpot CS-pipeline expansion deals**, listed below. **No new ones arrive** — that sync
   stopped on 2026-10-22 — so this is whatever was synced before then.

With neither, the empty state reads "Expansions are recorded on the Expansion page. Once one
is won, it appears here." This follows the 2026-10-04/08 product decision that only Closed
Won sales come from HubSpot; renewals, expansions and churn are recorded in Signal, and
expansions are recorded on the Expansion page.

"Account Executive" is a **deal-level field only** (HubSpot's `account_executive`). There
is no account-executive user role — that scaffolding was removed because nothing wrote to
it (`lib/roles.ts` header).

**Tech stack** is a set of fields at the bottom of the same tab — one list of tools per
category, plus a catch-all and an integration-notes box, CSM-entered and never synced. The
categories are **workspace configuration** (Settings → Properties → Tech stack categories),
not `property_definitions` rows, and none of it counts towards profile completeness. A
category's storage key is generated once and never follows a rename. See
[tech-stack](tech-stack.md).

### Contract tab (preview)

**Status:** Partially verified (validation and draft-to-patch rules tested in
`lib/contracts/validate.test.ts` and `lib/contracts/view.test.ts`; page, actions and gates
read, untested; checked by hand on the test DB, 2026-10-11). In production since 2026-10-13.

Since 2026-10-13 this is what the General information tab shows **in place of the Contracts
& deals card**, for any account that has contract records. **See the old Contracts & deals
view**, under it, swaps the old card back in. The old card is unchanged and is still what
the account's live ARR and status are read from; the two do not write to each other. An
account with no contract records (or a database without the contract tables) shows the old
card as before.

- **Route:** `/clients/[id]/contract` (`app/(app)/clients/[id]/contract/page.tsx`, screen
  in `ContractTab.tsx` beside it). Outside the app's
  navigation. The same tab is embedded on the client profile (above); the full page is
  reached from the Contract check page.
- **Who can open it:** everyone who can see the account *(since 2026-10-13; super admins
  only before)*. An account the user can't see is a 404.
- **Who can change things:** the account's CSM, admins and super admins. Everyone else
  sees it read-only. Every write is checked again on the server with `denyClientWrite` on
  the record's own account (`app/(app)/clients/[id]/contract/actions.ts`). The Expansion
  card and links are left out for roles that can't see Expansion.
- **What it reads:** the account's **contract records** (`contract_records`), not HubSpot
  deals. If the tables are not in the database, the page says so and stops.
- **What it shows:** a preview banner; the status the records give, which someone who can edit the account can also set by hand with a reason for 30 days (it changes this tab only);
  a summary with **ARR from records** beside the account's live ARR; **Open work** cards
  (Account setup checklist, Renewal, Expansion, Churn); and the contract history, newest
  first. The **Account setup** card counts eight items on the **current** record and is a
  *record-level* check — not the same indicator as the profile-completeness badge, which is
  account-level and reads deals rather than contract records
  ([the two compared](#the-profile-completeness-badge-is-an-account-level-indicator)). It is
  hidden once the account is churned.
- **What can be done:** edit a record in a draft and **Save changes** or **Cancel**; tick
  or untick **Counts toward ARR**; **Void this record…** with a required reason (voided,
  never deleted); record a **renewal** (1–5 years, optionally a different ARR per year,
  support level and annual support amount, USD / BHD / SAR, several global libraries), a
  **downgrade**, or a **churn** (effective date and reasons from Settings → Churn
  taxonomy); add **one-time fees** to a sale or renewal (recorded, never ARR). On a sale
  that came from HubSpot, the amount, currency, licences, complementary licences, user
  price and name are locked, and it cannot be voided. Every change writes an audit row.
- **Expansion is not recorded here.** Every expansion control links to the
  [Expansion page](../expansion/README.md).

**Global library accepts a provider that is not on the list** *(since 2026-10-18)*. On a
**sale or renewal record**, the **Modules & global library · set by CS** group's *Global
library* field is a chip field with an **Add provider** box: the suggested chips are Go1,
Opensesame, Udemy, Linkedin, Almentor, Entalaqa, Pluralsight, **EdX** and **Other**, and
anything else can be typed. Enter adds the typed provider, Escape abandons the draft, and
moving focus away also adds it, so clicking straight onto **Save changes** does not lose
what was typed. A typed value that matches a chip already shown selects **that chip**,
keeping its spelling — typing `edx` selects *EdX* rather than adding a second, lowercase
provider — and a provider already selected is not added twice whatever the casing. Values
are trimmed. A typed provider gets its own **Terms per library** row (licences, start,
expiry) like any other, because the providers on a record are derived from the terms map
rather than from the suggested list. The rule is
[`lib/contracts/chip-input.ts`](../../../lib/contracts/chip-input.ts) (`addTypedChip`,
`sameChip`), tested in
[`lib/contracts/chip-input.test.ts`](../../../lib/contracts/chip-input.test.ts) (6 tests).

**The same field is in the Record drawer.** Recording a **renewal** or a **downgrade** uses
the same typeable chip field (`RecordDrawer` renders the shared `Chips` with `allowCustom`),
so a provider nobody has listed can be typed at the moment the renewal is recorded — which
is when it usually appears. Its first button is **None** on a renewal and **No change** on a
downgrade, and a typed provider immediately gets its own *«provider» licences* box; the
record's per-provider dates are then set on the saved record ("Each library runs for the
contract's term. Change a library's own dates on the record after saving").

The one place the field is not typeable is a **saved expansion or downgrade record**, where
*Global library* is a read-only `Cell` showing the providers or "No change" — there is
nothing to type into. Verified by reading
[`ContractTab.tsx`](../../../app/%28app%29/clients/[id]/contract/ContractTab.tsx).

**The limit that remains: the suggested list is hardcoded and is not HubSpot's.** It does
not read the synced `deal_global_libraries` options, so the two can drift apart silently.
Typing is the escape hatch, not a fix. See
[contradictions — three vocabularies for a global-library provider](../../known-limitations/contradictions.md#three-vocabularies-for-a-global-library-provider).

**What it does not do.** Nothing else in Signal reads contract records yet. The account's
ARR, status and renewal date in the header, Today, Clients and Insights still come from
HubSpot deals, so a renewal, downgrade or churn recorded here changes this tab only. A
churn recorded here does **not** mark the account churned, does not change its live ARR
and does not close its Expansion opportunities. An expansion won on the Expansion page is
listed in this history once its ARR is added there, and voided if that ARR is removed. New HubSpot sales reach the history
only when the import script is run; the HubSpot sync does not write contract records.

Full behaviour, validation rules and phases:
[Contract records — specification §8](../../specs/revenue/contract-records-specification.md#8-the-contract-tab-phase-2-preview).

"Account Executive" is a **deal-level field only** (HubSpot's `account_executive`). There
is no account-executive user role — that scaffolding was removed because nothing wrote to
it (`lib/roles.ts` header).

**Tech stack** is a set of fields at the bottom of the same tab — one list of tools per
category, plus a catch-all and an integration-notes box, CSM-entered and never synced. The
categories are **workspace configuration** (Settings → Properties → Tech stack categories),
not `property_definitions` rows, and none of it counts towards profile completeness. A
category's storage key is generated once and never follows a rename. See
[tech-stack](tech-stack.md).

## States and statuses

Account status · health tier (admin-named) · churn reason (from the taxonomy) ·
profile-completeness severity (red / yellow / none) · project and task statuses
(config-driven) · use-case implementation status (exploring / planning / live / paused /
completed).

### Marking an account churned by hand

**Status:** Partially verified (implementation read; the save was run against the local
test database; not clicked through in a browser) · 2026-12-10

The *Status* field on General information shows the derived status and one link: **Mark as
churned**, or **Reactivate** on an account already marked. The link writes
`properties.__status_override` through `PATCH /api/clients/[id]`, and a churned override
always wins over the derived status (`lib/status.ts`).

- **On success** the badge changes and the page refreshes, so the header and cards show the
  new status too. Before 2026-12-10 only *Reactivate* refreshed the page.
- **On failure** the badge goes back to what it was and a red line under the field says
  why: the server's own message when it sends one, otherwise that the session may have
  expired (a 401 or 404 without a message) or the HTTP status. Before 2026-12-10 a failed
  save reverted the badge with no message at all.

### The profile-completeness badge is an account-level indicator

**Status:** Verified (implementation read end to end; the rule has 7 tests) · 2026-10-22,
`f8b8d4c` + working-tree change on `fix/completeness-reads-the-sale`

The badge beside the account name reports **red** (must-have data missing), **yellow**
(nice-to-have missing, shown only once red is clear) or nothing. Since **2026-10-22** a
per-deal field counts as missing **only when no deal on the account holds a value for it** —
every deal, tracked or not, sale or revenue movement. One deal holding the value answers for
the account, which means the badge says *"do we know this about the account"*, **not** *"is
this deal filled in"*. A new deal left blank is not flagged while an earlier deal carries the
same field. Client-level fields (CSM assignee, Implementation assignee, industry, country,
employees) are read off the client record as they always were. Full rule, the trade it accepts
and the alternatives rejected:
[profile completeness R2](../../business-rules/profile-completeness.md#r2--scope-rule-every-deal-on-the-account-and-a-field-is-missing-only-when-none-holds-it)
· [decision 0027](../../decisions/0027-a-completeness-gap-belongs-to-the-account-not-to-a-deal-row.md).

**This badge and the Contract tab's "Account setup" checklist are different indicators, and
they will disagree.** That is by design, and nothing in the product explains it to the person
looking at both:

| | Profile-completeness badge | Contract tab → *Account setup* |
|---|---|---|
| **Question** | Does the account know this, anywhere? | Is **this contract record** filled in? |
| **Reads** | Every HubSpot **deal** on the account, plus client fields | The **current contract record** (the sale, or the renewal once one exists) |
| **Field list** | 16 red + 9 yellow, including licences, user price, use case, AI credits, contract start, and the five client fields | 8 items, including *Modules you start with* and *Support amount*, which the badge does not check |
| **Output** | red / yellow / none, plus one Action-list item per gap | "*n* of 8 filled in", with a **Complete setup** link into the record |
| **Code** | [`lib/profile-completeness.ts`](../../../lib/profile-completeness.ts) | `setupChecklist` in [`ContractTab.tsx`](../../../app/%28app%29/clients/%5Bid%5D/contract/ContractTab.tsx) |

Two of the checklist's eight items — *Kick-off date* and *Launch date* — are satisfied by the
**first** contract record that holds them, so the checklist is not strictly per-record either.
An account can show a green badge beside an incomplete checklist, or the reverse.

## Business rules

- **The read gate and the write gate are different.** Guest passes `canSeeClient` and fails
  `canEditClient`. Every mutation must gate on the write gate — this was a real bug:
  actions guarded with `getClientById()` (a read gate) admitted Guests to contacts, notes,
  ARR events and health recalculation ([`lib/auth.ts:197-218`](../../../lib/auth.ts)).
- **Ownership is either slot.** An operator named as CSM owner *or* Implementation owner
  owns the account.
- **Atomic JSONB merge.** Product state in `clients.properties` is written with
  `properties || patch`, never a whole-object replace.
- **Not-found and not-permitted are indistinguishable** by design.
- **A corrected headcount moves the account's segment** in the same save, unless a human set
  the segment by hand. See [segmentation](../../business-rules/segmentation.md).

## Permissions

- **View:** Super Admin / Admin / Guest (all accounts); Operator (owned or granted).
- **Create / edit records:** everyone except Guest, within scope.
- **Delete / archive:** within the same write gate; use-case definitions are *retired*, not
  deleted.
- **Owner reassignment:** Super Admin only.
- **Server-side enforcement:** `canEditClient` / `denyClientWrite`
  ([`lib/auth.ts`](../../../lib/auth.ts)), re-checked inside each server action.

## Automations and side effects

- Health is recomputed daily by `/api/cron/client-health` and on demand after a formula
  change; a manual override changes the *applied* status without destroying the calculated
  score.
- The Action list for this account is regenerated daily by `/api/cron/client-actions`.
- Profile-completeness gaps become notifications/action items daily.
- Project deadlines emit aggregated notifications to owners.

## Empty, loading and error states

`app/(app)/clients/[id]/loading.tsx` covers route loading. Tabs render empty states from
their own components. Attachments require Supabase Storage; without it, uploads fail.

## Data model

`clients` (+ `properties` JSONB) · `client_deals` · `client_contacts` · `client_notes` ·
`client_attachments` · `client_emails` · `client_meetings` · `client_actions` ·
`client_usage_snapshots` / `client_usage_monthly` · `arr_events` / `arr_snapshots` ·
`client_projects` / `project_milestones` / `project_tasks` · `survey_responses` ·
`today_tasks` (scoped to the account).

JSONB-resident product state on `clients.properties`: `cs_pulse` · `cs_health` ·
`stakeholder_profiles` · `stakeholder_links` · `stakeholder_mappings` ·
`use_case_implementations` · deal overrides · `deal_dates` · one `tech_stack_*` tool list
per configured category (seven by default) plus `tech_stack_other` and
`tech_stack_notes`.

See [data-model](../../data-model/README.md).

## Technical implementation

| Concern | File |
|---|---|
| Page | [`app/(app)/clients/[id]/page.tsx`](../../../app/%28app%29/clients/[id]/page.tsx) (276 lines) |
| Tabs | `components/clients/ClientProfileTabs.tsx` |
| Header / pulse | `components/clients/ClientHeaderCard.tsx`, `CsPulsePanel.tsx`, `PulseDrawer.tsx` |
| Server actions | `app/(app)/clients/[id]/*-actions.ts` (12 files) |
| Write gate | `lib/auth.ts` → `canEditClient`, `denyClientWrite` |
| Deal overrides | `lib/deal-overrides.ts` |
| Stakeholders | `lib/stakeholders/profile.ts`, `lib/stakeholders/coverage.ts` (**tested**) |
| Projects | `lib/projects/*`, `lib/repo/projects.ts` |
| Notes | `lib/notes/*` (sanitised HTML) |

## Analytics and observability

No product analytics. No per-tab instrumentation. Errors are logged to the server console.

## Dependencies

HubSpot / Intercom / Metabase sync · Supabase Storage · health · CS Pulse · use-case
definitions · project config · property definitions · churn taxonomy.

## Known limitations

- The page is a large server component with many parallel reads; a slow integration
  degrades sections independently rather than failing the page, but there is no visible
  per-section staleness indicator except on Usage.
- Deal edits never reach HubSpot. A CSM correcting a value in Signal is correcting it
  *only* in Signal.
- `clients.properties` is untyped JSONB; a malformed patch is only caught by each module's
  own normaliser.
- There is no audit trail on most profile edits. `health_audit_logs` exists in the health
  schema but the live health path does not write to it. **A segment change is one of these** —
  since 2026-10-28 a recompute can change an account's band during an unrelated save, with no
  record of what it was or why it moved.
- **The segment appears on no Client Profile tab**, so the band this page's *Employees* field
  now determines cannot be read from the account it belongs to.

## Open questions

- Which profile edits are expected to be auditable? Only health has audit tables, and they
  are unused by the live path.
- Should deal-override divergence from HubSpot be surfaced to the user? Today it is silent.

## Source references

`app/(app)/clients/[id]/page.tsx` · `components/clients/ClientProfileTabs.tsx` ·
`lib/auth.ts` · `lib/deal-overrides.ts` · `lib/stakeholders/profile.ts` ·
`lib/use-case-implementation.ts` · `lib/db/schema.ts`

## Sub-features documented separately

| Feature | Document | Status |
|---|---|---|
| Tech stack (General information) | [tech-stack.md](tech-stack.md) | Partially verified · `22d85a8` + working-tree change |
| Account Tasks (sidebar above the tabs) | [account-tasks.md](account-tasks.md) | Partially verified · `7c2e39f` + working-tree change |

---

**Documentation status:** Partially verified
**Last verified:** 2026-07-31 · **Commit:** `4214349` · **Owner:** Unassigned

**Tech stack section added 2026-09-09, verified against `d45a6cd`.** The rest of this
document was not re-read in that pass and keeps its earlier verification date.

**Information architecture item 5 (`AccountTasks`) revised 2026-09-13 against `7c2e39f` plus
the working-tree change that makes tasks editable.** Nothing else in this document was
re-read in that pass.

**The Contracts & deals card's CS-pipeline paragraph and its Expansion-tab item 2 were
revised 2026-10-22 against `b5d3401` plus the working-tree change on `feat/hubspot-sales-only`
that stops the sync pulling CS-pipeline deals.** The card's own code was not changed and was
not re-read; nothing else in this document was re-read in that pass.
