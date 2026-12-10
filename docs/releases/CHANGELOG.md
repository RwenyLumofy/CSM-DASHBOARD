# Signal — internal changelog

Written for internal stakeholders, not only engineers. Newest first.

Every meaningful product change records: date · feature or area · user-facing change ·
roles affected · behaviour before · behaviour after · migration or data impact · known
limitations · commit.

> **Baseline note.** This changelog begins on 2026-07-31, when product documentation was
> established. Entries below cover the last three days of the `exec-dashboard` branch,
> reconstructed from commits — the period where changes are still verifiable in detail.
> **Earlier history is not reconstructed**; 189 commits precede this and are summarised in
> [Before this changelog](#before-this-changelog) rather than invented.
>
> There are **no version tags** in this repository, so entries are grouped by date.

---

## 2026-12-10

### "Mark as churned" says why when it fails
**Area:** Client Profile → General information (*Status*). Branch `fix/churn-link-shows-errors`, off `main` (`3b635c3`).
**Roles affected:** Anyone who can edit an account. No permission changes.
**Before:** If the save behind *Mark as churned* or *Reactivate* failed, the badge flipped back with no message, so the user could not tell that nothing was saved or why. Reported on ALJAZEERH POULTRY COMPANY: the link would not stick. Production had no churn flag on the account, the user was a super admin, and the same save run against the local test database succeeded, so the failure happened between the browser and the server and was invisible. A successful churn also did not refresh the page, so the header and cards kept the old status until the next navigation.
**After:** A failed save shows a red line under the field with the reason: the server's message when it gives one, otherwise "Your session may have expired. Reload the page and try again." for a 401 or 404, or the HTTP status. A successful change in either direction refreshes the page.
**Migration / data impact:** None.
**Known limitations:** The root cause of the reported failure is not confirmed. An expired sign-in is the leading suspect because the middleware rejects it before the route runs. Production keeps no runtime logs for this project, so the next failure's on-screen message is the way to confirm it. Not clicked through in a browser: the profile needs a Clerk session, which the local environment does not have.
**Verified:** `tsc --noEmit` clean; production build passes. The save path (`updateClientDetails` with `__status_override`) was run against the local test database for the reported account, then reverted.

---

## 2026-10-28

### An account's segment now follows its headcount, and a corrected headcount fixes the band
**Area:** Client Profile → General information (*Employees*) · Clients directory (CSV export, *Edit account* drawer) · Integrations → HubSpot sync · Insights (segment filter) · Churn (segment slices) · Today (account tier) · Signal API v1 (`segment` field and filter). Not yet committed — working tree on `fix/segment-follows-headcount`, off `main` (`19511e6`).
**Roles affected:** Nobody gains or loses a permission. Setting a segment still needs only edit rights on the account (`canEditClient`). CSMs and admins get a band that tracks the headcount they correct; anyone reading churn or Insights by segment sees three accounts move between bands.
**Before:** The segment — Enterprise ≥ 250 employees, Mid-market ≥ 50, SMB below — was computed in **one place only**, an inline ternary inside the HubSpot sync, from HubSpot's `numberofemployees`. It was decided when the account was assembled and **never revisited**. A CSM correcting a wrong headcount wrote the `employees` column and pinned it so the sync would not revert it — which worked — but nothing recomputed the segment, and the sync would not either, so the account kept the band HubSpot's *original* number had implied. Three accounts in the local production clone were sitting that way: **4,400 employees tagged SMB, 250 tagged SMB, 110 tagged SMB.** None of the three carried a `segment` override, so none was a deliberate choice; each read as a plain mistake on the row.
**After:** **The stored segment is derived from the stored headcount, and kept derived.** The thresholds move into one module and every path that materialises an account recomputes the band from the headcount *on the Signal row* — which is the CSM's corrected number once they have set one.
- **Correcting *Employees* on General information moves the segment in the same save**, so a CSM does not wait for a sync. The derived segment is deliberately **not** recorded as a manual override, so a later correction keeps moving it.
- **A segment set by hand wins, permanently.** Choosing *Segment* explicitly marks it as a manual override and it is never recomputed again. This is the deliberate escape hatch for an account whose headcount does not describe it.
- **That escape hatch is the answer to the second half of what was reported:** an account reading **Enterprise on $44,520 of ARR** because its HubSpot company record carries the **global** group's headcount (100,000). HubSpot holds one headcount per company record and it is the group's; **Signal cannot know a local entity's headcount and does not guess.** A human corrects the number, or sets the band.
- **Nothing is written when nothing changes** — no no-op segment writes during a recompute.
- **An unknown headcount still reads as SMB**, unchanged and now under test.
- **The segment is compared, not just received**, so every editor behaves the same way. The *Edit account* drawer re-posts every core field on every save, changed or not, so "the caller sent a segment" is not evidence that anybody chose one. An incoming segment counts as a human's choice **only when it differs from the stored value**; when it matches and a headcount is present, the derivation runs instead. Correcting the headcount in the drawer therefore moves the band exactly as the inline field does, and **no drawer save can freeze the derivation**. Without this, saving the drawer would have exempted the account from the whole rule — permanently, and without anybody touching the Segment select.
**Migration / data impact:** **A one-off backfill is required and is not automatic.** The code keeps the two in step only when something recomputes an account, and a sales-only sync may not touch an affected account for months, so the existing rows would not heal on their own. `scripts/apply-segment-recompute.mts` corrects them — re-runnable, `--dry` to preview, and it skips any account whose segment a human set. No schema change. Simulated across all **132** accounts in the local production clone: **exactly 3 segments change** — the three named above — and nothing else moves. The real recompute was then run against the clone for one of them, which flipped SMB → Enterprise with its ARR unchanged; the backfill's `--dry` reported the remaining two.
**Known limitations:**
- **"SMB" means "small **or** unknown".** 37 accounts in the clone have no headcount at all and therefore read as SMB rather than as unknown — so the churn segment gradient, the Insights filter, Today's tier and the API filter all count them as small companies. **Deliberately left as it was, and now pinned by a test** so the next change to it is a decision. Introducing an `unknown` band would touch every consumer that groups by segment — `lib/metrics/exec.ts`, `lib/metrics/churn.ts`, `lib/today/build.ts` (where the segment *is* the account tier) — plus the published three-value `segment` enum on `/api/v1/accounts`.
- **A local entity still needs a human**, and nothing prompts one. There is no signal, no completeness field and no Action-list item for an implausible band, and the segment is **invisible on the account**: it is not a column in the Clients directory and not a field on any Client Profile tab. A CSM reads one account's band only in the *Edit account* drawer, the directory's CSV export, the weekly Notion export or the API.
- **Spurious segment overrides already in the data are not cleared.** The comparison above stops new ones; it does not remove the marks written by *Edit account* drawer saves made before it existed. Any account carrying one is still read as a deliberate human choice, and is still excluded from the derivation **and** from the backfill, with nobody having chosen its band — so a backfill reporting "nothing to correct" does not prove every band is right. How many accounts are affected is **not known**: it needs a read of `clients.properties->'__field_overrides'` across the book, which could not be run this session. The contradiction the first pass of this change opened is [RESOLVED](../known-limitations/contradictions.md#correcting-a-headcount-moves-the-segment-on-one-screen-and-pins-it-on-the-other--resolved); this residue is not.
- **The comparison was deliberately not extended to the other core fields.** `name`, `domain`, `industry`, `country`, `employees` and `startedAt` are still marked in `__field_overrides` merely because the drawer sent them, so one drawer save pins every one of them against the HubSpot sync. For those fields the mark only stops the sync overwriting the column — the direction a CSM would want — whereas for `segment` it switched a rule off, which is why only `segment` compares. The cost is that HubSpot can no longer correct a field nobody deliberately set. Pre-existing, stated in the code, unmeasured.
- **A segment can change during an unrelated save**, with no audit record and no notification, so a churn or Insights slice can move between two reads of the same page.
- **The ladder now has one definition, but not one gatekeeper.** CSV import, churn import and sample data were folded into `segmentForHeadcount`, and a search for the thresholds returns `lib/segment.ts` alone — behaviour unchanged, since the three copies already agreed, so this bought one place to change a threshold rather than a different answer. None of the three goes through `nextSegment`, so none respects a hand-set segment; the CSV import at least honours an explicit `segment` column when the file supplies one, while the churn import and the sample data cannot.
**Verified:** [`lib/segment.test.ts`](../../lib/segment.test.ts) — **5 new tests**, account segmentation's first: the thresholds including both boundaries, unknown-reads-as-SMB, a corrected headcount moving the band, a hand-set segment never being recomputed, and nothing written when the stored value already agrees. Whole suite **407/407 pass**; `tsc --noEmit` clean. Both update branches of `recomputeClientBody` were re-read, and the inline-edit path was traced from `EditableField` through `PATCH /api/clients/[id]` to `updateClientFields`. **The comparison rule has no test** — it is the thing that makes a drawer save safe, and it is verified by reading plus a manual run against the local clone with the drawer's exact payload shape, reported by the implementer (100,000 → 120 employees moved the band with no `segment` in the overrides; setting Segment explicitly then pinned it; a later correction to 40 left the pinned value alone; the account was restored). A test over `updateClientFields` with that payload shape is the highest-value addition outstanding. **Not verified:** **production was not read** — the three accounts and the 37-without-headcount count come from the local clone, which is a production clone but is dated, so both are indicative rather than production counts. No browser check; note that there is no segment chip on the Client Profile to check, because the segment is not rendered there at all. The sync has no test and the backfill has none.
**Commit:** uncommitted working tree on `fix/segment-follows-headcount`, off `19511e6`. New decision record [0028](../decisions/0028-the-segment-follows-the-headcount-unless-a-human-sets-it.md); new business rule [segmentation](../business-rules/segmentation.md), the first documentation of this rule family.

---

## 2026-10-25

### Renewals open 120 days out, and are overdue the day after the renewal date
**Area:** Account status, both the live status (`lib/status.ts`, shown on Today, Clients and the client profile) and the status from contract records (`lib/contracts/status.ts`, shown on the Contract tab and the contract check).
**Roles affected:** Everyone who sees an account's status. No permissions change.
**Before:**
- An account was **Renewal due** when its renewal date was within 90 days.
- On the Contract tab, it stayed "Renewal due" for 14 days after the date before turning **Renewal overdue**.
**After:**
- **Renewal due** starts 120 days before the renewal date, in both places. The live status now imports the window from the contract-records status, so the two can't drift apart.
- On the Contract tab, **Renewal overdue** starts the day after the renewal date. There is no grace period.
- Decided 2026-10-25 so the coming Renewals board opens a renewal at the same moment the account's status turns "Renewal due".
**Migration / data impact:** No schema change. Statuses move on the next recompute (sync, edit or import). Estimated on the local production clone with SQL, not the code:
- about **8** non-churned accounts move from Active to Renewal due (renewal date 91–120 days out);
- **1** account on the Contract tab moves from Renewal due to Renewal overdue.
**Known limitations:**
- The live status (HubSpot deals) still has no "overdue" state: a past renewal date doesn't count as due there. That is unchanged.
- The public API's `/api/v1/renewals` still defaults to `within_days=90`. It's a query parameter callers can set, and changing its default would change the API contract.
- The Clients list's **Overdue** filter (open PR #31) reads `OVERDUE_GRACE`, which is now 0, so it follows the new rule without changes.
**Verified:** The window and overdue boundaries are tested in `lib/contracts/status.test.ts` and `lib/status.test.ts`. The suite passes and `tsc --noEmit` is clean. **Not verified:** no browser check, because there's no Clerk session locally.
**Commit:** branch `feat/renewal-window-120-days`, off `main`.
**Docs:** [contract records §4 and §8.2](../specs/revenue/contract-records-specification.md#4-status) · [Clients → status](../product/clients/README.md).

---

## 2026-10-22

### The completeness badge now asks what the account knows, not what one deal row holds
**Area:** Client Profile → profile-completeness badge · Clients directory → per-row completeness indicator · Action list → "incomplete profile" items · Notifications → daily completeness sweep · Health → the `profile_complete` metric. Not yet committed — working tree on `fix/completeness-reads-the-sale`, off `main` (`f8b8d4c`).
**Supersedes the morning's entry below.** The tracked-sales rule shipped earlier today as **PR #35** is replaced; `setupDeals` is deleted. Nothing else in that entry changes — the HubSpot sync still pulls Closed Won sales only, and the already-synced CS deals are still deliberately untouched.
**Roles affected:** Nobody gains or loses a permission. CSMs and admins see fewer completeness gaps on accounts whose data sits on an untracked or superseded deal; no account gains a gap.
**Before:** This morning's rule judged the account's tracked **sales**, falling back to all of its tracked deals when it had no tracked sale. **It did not fix the account it was written for.** A read-only production query showed why: that account's original sale had been **untracked**, so its ARR would not be counted on top of the renewal replacing it — which is how renewals avoid double-counting ARR today. With no tracked sale, the fallback judged the **renewal**, which holds no kick-off, launch, global-library dates, contract start or AI course credits. The badge reported **six** gaps in data the account plainly had, sitting on the untracked sale. Re-ticking the sale would have fixed the badge and double-counted the ARR: `tracked` was doing two jobs at once — *"counts toward ARR"* and *"is the row we judge setup on"*.
**After:** **A per-deal field is missing only when no deal on the account holds a value for it** — every deal, tracked or not, sale or revenue movement. One deal holding the value answers for the account.
- The badge now says *"do we know this about the account"*, not *"is this deal filled in"*. A field **no** deal holds is still reported, so the rule relaxes **where** a value may live, not **whether** it must exist.
- Client-level fields are unchanged: CSM assignee, Implementation assignee, industry, country and employees are still read off the client record.
- For the per-deal **dates**, a date is now only asked of the deals it applies to — a global-library date only of deals that have a library — and when no deal is asked, nothing is missing.
- **Every consumer reads the same set.** The profile badge, the directory indicator, the completeness *signal*, the daily notification sweep and the health metric were all switched together; the signal engine's inputs gained a **required** `allDeals` field so the signal and the badge cannot drift apart. (Onboarding period and the use-case rollup still read tracked deals only — deliberately.)
**Two narrower fixes were tried and rejected**, each measured against all 132 accounts in the local production clone: judging the most recent sale whether or not it is tracked turned **16 complete accounts red**, because for them the curated setup lives on the **renewal**, not the sale; adding the tracked deals to it gave the same 16 accounts and the same result. So neither row is reliably "the" source of an account's setup.
**Migration / data impact:** **None.** No schema change, no backfill, no recompute. Simulated against all 132 clone accounts: **132 unchanged, 0 relaxed, 0 tightened** — no account's badge moves retroactively. The account that prompted the change comes out complete when the calculation is run against its real production rows.
**Known limitations:**
- **The trade, stated plainly: a value on an older deal now satisfies the check for a newer one.** A brand-new deal left entirely blank raises no badge and no Action-list item while an earlier deal carries the same fields. This is deliberate — the alternative reports gaps in data the team demonstrably has — and it **cannot be tightened back** within this rule. Per-deal gaps would need a second indicator.
- **Signal already has that second indicator, and the two disagree by design.** The Contract tab's **Account setup** checklist judges the **current contract record** and checks a partly different list of eight items. An account can show a green badge beside "5 of 8 filled in", or the reverse, and nothing in the product explains why. The product owner asked about the **badge**.
- **Completeness still reads deals, never contract records**, so a renewal recorded on the Contract tab neither fills nor creates a gap.
- **A CS-only account still can never read "complete":** HubSpot records an acquisition channel on the original sale, never on a renewal, so *Acquisition Channel* stays a yellow gap. Pre-existing; neither caused nor hidden by this change.
- **`legacyFallback` is dead capability.** No completeness field defines an account-wide fallback, so that branch of the date check is unreachable today. The module says so at the field; it is kept for a future `dealDate` field that needs one, and is untested.
**Verified:** The module's own comments were corrected to match the new rule the same day — the severity-tier description no longer states a scope of its own, `requiredWhen` describes narrowing the asked set, and `legacyFallback` says no field defines one — so the file no longer contradicts itself ([contradictions, now RESOLVED](../known-limitations/contradictions.md)). [`lib/profile-completeness.test.ts`](../../lib/profile-completeness.test.ts) — **7 tests** (up from 5), adding the production case (an untracked sale answers for the account) and its mirror (a renewal carrying the setup answers for a sale that does not — the 16-account case), alongside "a field no deal holds is still reported". Whole suite **402/402 pass**; `tsc --noEmit` clean. All five production call sites were re-read end to end. **Not verified:** no browser check — the local clone predates the renewal, so the badge there was already complete; production itself was read **once, read-only**, for that one account; the 132-account simulation and the 16-account counts are the implementer's and were not re-run by this documentation pass.
**Commit:** uncommitted working tree on `fix/completeness-reads-the-sale`, off `f8b8d4c`.
**Docs:** [decision 0027](../decisions/0027-a-completeness-gap-belongs-to-the-account-not-to-a-deal-row.md) · [profile completeness R2](../business-rules/profile-completeness.md#r2--scope-rule-every-deal-on-the-account-and-a-field-is-missing-only-when-none-holds-it) (R2a kept there as a superseded section) · [Client Profile → the badge, and how it differs from the Contract tab checklist](../product/client-profile/README.md#the-profile-completeness-badge-is-an-account-level-indicator) · [known limitations](../known-limitations/README.md#data-quality-and-modelling) · [contradictions](../known-limitations/contradictions.md).

---

## 2026-10-22

### HubSpot now gives Signal the sale and nothing else; renewals, expansions, downgrades and churn are Signal's
**Area:** Integrations → HubSpot sync · Client Profile → Contracts & deals card (its Renewal, Expansion, Confirmed Churn and Downgrade tabs) · profile completeness badge and the gaps it reports · Action list items for missing fields. Not yet committed — working tree on `feat/hubspot-sales-only`, off `main` (`b5d3401`).
**Roles affected:** Nobody gains or loses a permission. CSMs and admins see the completeness badge stop reacting to renewals, and will stop seeing new renewal / expansion / downgrade / churn rows appear from HubSpot. Super admins own the leftover clean-up described under *Known limitations*.
**Before:** The sync pulled Direct Sales Closed Won, Indirect Sales Closed Won **and** four CS-pipeline stages — Renewed, Expanded, Confirmed Churned, Downgraded. Two things went wrong with that, both seen on live data on 2026-10-22 on one production account:
- **An empty renewal turned a complete account red.** HubSpot holds licences, user price and contract length on a CS renewal deal and nothing else. Because a per-deal field counted as missing when *any* tracked deal lacked it, that one deal reported **ten** red gaps on an account that previously had none: Module, Use case, Global library, Global library licenses, AI course credits, Support level, Implementation level, Contract start, Launch date, Kick-off meeting. The CSM saw a fully-filled account marked incomplete, with ten Action-list items to match.
- **The renewal double-counted the account's ARR.** It arrived ticked, on top of the sale it replaced, and stayed that way until somebody unticked the superseded deal by hand.
**After:** The product owner's decision — *"we agree that we will only pull closed won deals from Hubspot, the rest will be done from Signal"* — is now what the sync does.
- **The sync surfaces Closed Won sales only** (Direct and Indirect). No new CS-pipeline deal reaches an account.
- **Renewals, expansions, downgrades and churn are recorded in Signal**: on the account's **Contract tab**, and on the **Expansion board** for expansion opportunities. Recording a renewal there pre-fills modules, global library and its licences, and support level from the contract in force, and carries the implementation level forward — which is why moving renewals into Signal fixes the empty-renewal problem at the root instead of hiding it.
- ~~**The completeness badge now judges the account's tracked sales**, falling back to all of its tracked deals when it has no tracked sale. A renewal no longer creates gaps; a real gap on the sale is still reported. The 2026-07-05 "any tracked deal" rule still applies *within* the judged set.~~ **Superseded the same day — see the entry above.** This shipped as PR #35 and did not fix the account it was written for, whose original sale had been untracked; the badge now reads **every** deal on the account and reports a field missing only when none of them holds it.
**Migration / data impact:** **None, deliberately.** No schema change, no backfill, no recompute. **CS-pipeline deals already synced are left exactly as they are** — still on their accounts, still ticked, still counted in ARR (in the local production clone: 21 tracked CS deals, 19 accounts, $371,720). Stripping them would have dropped that ARR across 19 accounts and stopped renewals raising ARR at all, because contract records do not feed live ARR until the contract-records switch is on. **No account's ARR moved on this date**, and **no completeness badge changes retroactively** — the new scope was simulated against all 132 accounts in the clone with zero severity changes.
**Known limitations:**
- **The double-count already in production is not fixed by this.** An account whose renewal synced before the change still counts both the sale and the renewal until a CSM **unticks the superseded deal by hand** on the Contracts & deals card. The account that triggered this change is expected to be in that state right now; that could not be confirmed, because the local clone predates the renewal and production reads were blocked in the session.
- **Nothing raises ARR on a renewal any more.** No renewal arrives from HubSpot, and contract records are not yet the live source, so a renewal's increase has to be entered by hand. Expansions have a deliberate path ("Add this to the account's ARR now" on the Expansion board); renewals have none.
- **Retiring the leftover CS deal rows is owed work**, tied to the contract-records switch-over.
- **A CS-only account can never read "complete":** HubSpot records an acquisition channel on the original sale, never on a renewal, so *Acquisition Channel* stays a yellow gap. Pre-existing for those accounts; neither caused nor hidden by this change.
- **A deal moved into the CS pipeline in HubSpot now simply stops appearing** — no new row, no warning.
- **Completeness still reads deals, never contract records**, so a renewal recorded in Signal neither fills nor creates a gap.
**Verified (as this entry shipped; the completeness half was replaced the same day):** [`lib/profile-completeness.test.ts`](../../lib/profile-completeness.test.ts) — **5 tests, the first this module has ever had**: a complete sale is complete; an empty CS renewal beside a complete sale does not make the account red (the regression); a CS-only account is still judged, and is yellow for *Acquisition Channel* only; a real gap on the sale is still reported when a CS deal is present; client-level gaps are unaffected. Whole suite **400/400 pass**; `tsc --noEmit` clean. The implementer also simulated the new scope against all 132 clone accounts (zero severity changes) and reproduced the ten gaps before the change and "complete" after, using the renewal deal exactly as HubSpot holds it. **Not verified:** the sync change itself has no test — it was read end to end only; no browser check of the badge; production's current state is inferred, not read.
**Commit:** uncommitted working tree on `feat/hubspot-sales-only`, off `b5d3401`.
**Docs:** [decision 0026](../decisions/0026-hubspot-owns-the-closed-won-sale-signal-owns-every-movement-after-it.md) · [Integrations → Which HubSpot deals the sync pulls](../product/integrations/README.md#which-hubspot-deals-the-sync-pulls--and-which-it-no-longer-does) · [profile completeness R2a, now a superseded section](../business-rules/profile-completeness.md#r2a--superseded-same-day-the-judged-set-was-the-accounts-tracked-sales) · [ARR R1a](../business-rules/arr-and-revenue-movement.md#r1a--the-materialised-arr-on-a-client-row-is-tracked-deals--non-hubspot-events) · [known limitations](../known-limitations/README.md#data-quality-and-modelling).

---

## 2026-10-18

### Internal tools can read Signal through a read-only API (`/api/v1`)
**Area:** Integrations → new API at `/api/v1` · Settings → Integrations → new "API keys" section.
**Roles affected:** **Super admins** can create and revoke API keys; no other role sees the section or can call the actions. Whoever holds a key — an internal tool, not a person — can read every account. Nothing changes for CSMs, admins, operators or guests in the app.
**Before:** Another tool could get Signal's account book only from the weekly Notion export or by querying the database directly.
**After:** A super admin names a key ("n8n renewals workflow") and creates it; the key is shown once to copy. A tool sends it as `Authorization: Bearer sig_…` and can read: accounts (filter by status, segment, CSM, health tier, renewal window, name/domain), one account by id, upcoming renewals soonest first (churned and overdue excluded), account tasks (by status, account, owner) and expansion opportunities (by stage, outcome, account, owner). Lists are paged (100 by default, up to 500). Nothing can be written through the API. Revoking a key stops it immediately; the key stays listed as revoked with who revoked it and when.
**Permission change:** `/api/v1/*` is exempt from the Clerk sign-in check; the API key is the only gate. A key's read access is **all accounts**, equivalent to a super admin's — which is why only super admins can issue one.
**Migration / data impact:** New table `api_keys` (key hash, display prefix, name, creator, last used, revoked). **Must be created before use:** production — paste `drizzle/api-keys.sql` into the Supabase SQL editor; test database — `node scripts/add-api-keys-table.mjs`. Additive and idempotent; no existing table changes. Until it runs, the Settings section shows no keys and key creation fails.
**Known limitations:** No rate limiting. No per-key scopes — every key reads everything the API serves. No request log beyond a last-used time. No key expiry or rename. Contacts, notes, the `properties` bag, support and usage detail are deliberately not exposed.
**Verified:** `lib/api/api.test.ts` (9 tests) — key shape and hash, bearer parsing, `days_to_renewal`, the renewal filter excluding churned and overdue accounts, filter combination, paging, parameter validation, date formatting. Manual local run against the test database: valid key 200; missing, malformed, unknown and revoked key 401; bad parameter 400; unknown account 404; last-used stamped; revoke → 401. Route handlers and the Settings section have no automated test; not yet run on Vercel or production.
**Commit:** `7cd5e72` on `feat/public-api-v1` (PR #32).
**Docs:** [Signal API (v1)](../product/integrations/api-v1.md) · [decision 0025](../decisions/0025-a-read-only-integration-api-with-hashed-keys-and-stable-shapes.md).

### Contract tab: a global-library provider can be typed in, and EdX is offered
**Area:** Client Profile → Contract tab → **Modules & global library · set by CS** → *Global library* (sale and renewal records). Not yet committed — working tree on `feat/typeable-global-library`, off `9befb8a`.
**Roles affected:** The account's CSM, admins and super admins (whoever can edit the account). Everyone else sees the result read-only.
**Before:** *Global library* offered a fixed seven chips — Go1, Opensesame, Udemy, Linkedin, Almentor, Entalaqa, Pluralsight — plus **None**. A provider that was not on the list could not be recorded at all. **EdX** was the case that surfaced this: it is signed, and it is in neither the Signal list nor HubSpot's own `global_libraries` picklist (checked live on 2026-10-18: Go1, Opensesame, Udemy, Linkedin, Almentor, Entalaqa, Pluralsight, None).
**After:** The field is a typeable chip field. The suggested chips are now Go1, Opensesame, Udemy, Linkedin, Almentor, Entalaqa, Pluralsight, **EdX** and **Other**, and an **Add provider** box takes anything else. Enter adds the typed provider, Escape abandons the draft, and moving focus away also adds it — so clicking straight onto **Save changes** does not lose what was typed. Typing a name that matches a chip already shown selects **that chip** and keeps its spelling (`edx` selects *EdX*, it does not create a lowercase duplicate), a provider already selected is not added twice whatever the casing, and values are trimmed. A typed provider gets its own **Terms per library** row — licences, start, expiry — like any suggested one. The same typeable field is in the **Record a renewal / downgrade** drawer, so a provider nobody has listed can be typed at the moment the renewal is recorded, where it usually appears. "EdX" was also added to the deal-card fallback list in `lib/deal-overrides.ts`, with a comment recording that HubSpot's picklist lacks it.
**Migration / data impact:** None. No schema change and no server change: `validateRecord` already only required a provider name to be non-empty, and a record's provider list is derived from `Object.keys(libraryTerms)`, so a typed provider needs no new field. Records already saved are untouched.
**Known limitations:** **The suggested list is still hardcoded** and does not read the synced `deal_global_libraries` options, so it and HubSpot's picklist can still drift apart silently — typing is the escape hatch, not a fix. The field is still read-only on a **saved expansion or downgrade record**. Adding EdX to `DEAL_FIELD_FALLBACK_OPTIONS` **has no effect on the deal card** in any synced workspace — the deal card uses that list only when the synced property definition has no options at all, so EdX reaches the Contract tab and not the deal card. `lib/deal-overrides.ts` now says so at the field; **its module header still claims that list is unioned with the synced options and was left as found**, so the file contradicts itself. Full detail: [contradictions — three vocabularies for a global-library provider](../known-limitations/contradictions.md#three-vocabularies-for-a-global-library-provider). The `Chips` component gained `allowCustom` and `addLabel`; nothing else uses them yet.
**Verified:** `lib/contracts/chip-input.test.ts` — 6 tests over `addTypedChip` / `sameChip` (blank adds nothing, a typed value takes a matching suggestion's spelling, no duplicate whatever the casing, values trimmed). Whole suite 386/386 pass; `tsc --noEmit` clean. Exercised by hand in a local dev server on `/clients/10455398535/contract`: the EdX chip and the **Add provider** box render, typing "Coursera" added both a chip and a Terms-per-library row, and typing "edx" selected the existing EdX chip instead of creating a duplicate; in the Record renewal drawer, typing "Skillsoft" added the chip and its licences field. No console errors; both drafts were discarded, not saved. **Not verified:** no test covers the component, the keyboard and blur handling, or the save path; the HubSpot picklist contents are reported from a live check, not reproducible from the repository; the Record drawer's typeable field is covered by the hand check above but by no test; the fallback-list finding is read in code only.
**Docs:** [Client Profile → Contract tab (preview)](../product/client-profile/README.md#contract-tab-preview) · [Contract records — specification §8.3](../specs/revenue/contract-records-specification.md#83-what-can-be-done) · [known limitations](../known-limitations/README.md#data-quality-and-modelling).

---

## 2026-10-13

### Weekly export of the client list to a Notion database
**Area:** Integrations → new scheduled job `/api/cron/notion-sync` · Settings → Integrations → new "Notion export" section.
**Roles affected:** Super admins can run the export on demand with "Sync to Notion now". Everyone who can open the Integrations tab sees when it last ran. Whoever has access to the Notion database sees the result.
**Before:** Signal wrote to no outside system. Getting the client list into Notion meant copying it by hand.
**After:** Every Sunday at 05:00 UTC (08:00 Riyadh) each client, churned included, is written to a Notion database as one row: name, status, segment, CSM, implementation owner, ARR and currency, health score and status, start and renewal dates, domain, country, industry, tags and a link back to Signal. Rows are matched on Signal ID; existing rows are updated, new clients are added, nothing is deleted. Columns the team adds in Notion are left alone.
**Migration / data impact:** No schema change. The id of the Notion database and the result of the last run are remembered in `workspace_config` (`notion_clients_database_id`, `notion_clients_last_sync`). Needs `NOTION_TOKEN` and `NOTION_PARENT_PAGE_ID` in the environment; without them the job reports "skipped" and does nothing.
**Known limitations:** One direction only: edits made in Notion to a synced column are overwritten the next Sunday. CSM and implementation owner are text, not Notion people. Health columns are the previous day's. No alert if a run fails; the "Last synced" time in Settings is the only sign.
**Verified:** `lib/integrations/notion-clients.test.ts` (7 tests) covers the row mapping. **Not yet run against a real Notion workspace**; the calls to Notion are read in code only. The Settings section has not been seen rendered in a browser.
**Docs:** [Integrations — Weekly client export to Notion](../product/integrations/README.md#weekly-client-export-to-notion).

### Contract records can become Signal's source for ARR, status and renewal date (switch, off by default)
**Area:** Insights → Contract check (the switch) · every account's ARR, status and renewal date · Contract tab · Expansion · HubSpot sync.
**Roles affected:** Super admins turn the switch on or off. Once on, everyone sees the numbers it produces.
**Before:** ARR, status and renewal date always came from HubSpot deals. Contract records were shown beside them only.
**After:** A switch at the top of the Contract check page. **Off (the default): nothing changes.** On: each account that has contract records takes its ARR, previous-quarter ARR, renewal date and status from them; a churned account is $0; a status set by hand applies; recording a churn on the contract tab also closes the account's open expansion opportunities as lost ("Account churned"). Flipping it re-materializes every account at once, and flipping it back restores the deal-based numbers exactly. The contract tab says "Live" instead of "Preview" while it is on.
Also, switch on or off: after every HubSpot deal sync, a Closed Won sale gets its contract record and existing sale records have their HubSpot-owned fields refreshed, so new sales no longer wait for an import.
**Migration / data impact:** None on merge. Turning the switch on changes the stored ARR, status and renewal date of every account with records; turning it off changes them back.
**Known limitations:** "Renewal overdue" is stored as "Renewal due" outside the contract tab. HubSpot CS-pipeline deals are still fetched by the sync; they just stop mattering for accounts with records. Edits on the old Contracts & deals card stop moving numbers for those accounts once the switch is on. If the switch or records can't be read, an account's recompute fails and keeps its last numbers.
**Verified:** `live.test.ts` (8), `compare.test.ts` (5), `import.test.ts`. By hand on the test DB on 2026-10-13: switched on (132 accounts, 0 differences), recorded a churn (account $0 and churned, open opportunity closed lost), switched off (earlier totals restored exactly). Not exercised: a real HubSpot sync adding a sale record; non-super-admin refusal; production load.
**Docs:** [Contract records — specification §10](../specs/revenue/contract-records-specification.md#10-the-switch--signal-reads-contract-records-phase-5).

### Contract records: a value CS entered on a deal now wins over HubSpot's
**Area:** Contract records (import and HubSpot sync) · Contract tab · Contract check.
**Roles affected:** Everyone reading a contract tab.
**Before:** Where CS had edited a sale's amount, users or price in Signal and HubSpot said something else, the record used HubSpot's value. Bank of Bahrain & Kuwait showed 410 users (the original sale) instead of 660 (after its expansions).
**After:** The value CS entered is used, and the difference from HubSpot is still flagged. A sale CS never edited takes HubSpot's values.
**Migration / data impact:** Existing sale records are corrected by the next HubSpot sync after deploy, or by re-running the import.
**Known limitations:** This relies on the old deal edits; going forward expansions are recorded on the Expansion page, not by editing the sale.
**Verified:** `import.test.ts` (updated case). Re-ran the import on the test DB: Bank of Bahrain & Kuwait took the CS-entered users and amount.
**Docs:** [Contract records — specification §1](../specs/revenue/contract-records-specification.md#1-the-rule).

### Client Profile: the new contract view replaces the Contracts & deals card
**Area:** Client Profile → General information.
**Roles affected:** Everyone who can open a client profile.
**Before:** The profile showed the Contracts & deals card; the new contract tab was a separate page behind a small link.
**After:** For any account with contract records, the profile shows the new contract view where the Contracts & deals card was: status from records, ARR from records beside live ARR, open work, and the contract history. **See the old Contracts & deals view** under it swaps the old card back in. The link "Open the new contract tab · preview" is gone. The account's CSM, admins and super admins can edit; everyone else sees it read-only.
**Migration / data impact:** None.
**Known limitations:** Two views exist until the switch-over and do not write to each other: the old card still drives live ARR and status; the new view writes contract records. An account with no records, or a failure reading them, shows the old card.
**Verified:** Checked by hand on the test DB on 2026-10-13 as a super admin (embedded view renders, old view toggle present, no console errors). 363 tests pass; none cover the embedding. Other roles not exercised.
**Docs:** [Client Profile → Contract tab (preview)](../product/client-profile/README.md#contract-tab-preview) · [specification §8.1](../specs/revenue/contract-records-specification.md#81-where-it-is-and-who-can-open-it).

### Contract records import: a re-run no longer overwrites what people edited
**Area:** `scripts/import-contract-records.mts` (operator script) · contract records.
**Roles affected:** Operators running the import; indirectly everyone who edits the contract tab.
**Before:** Every `--write` run deleted and re-created all imported records, so support amounts, one-time fees, dates or voids added on the contract tab since the import were lost.
**After:** A re-run keeps any imported record that a person has edited or voided, replaces only untouched ones, and prints how many it kept.
**Migration / data impact:** None. Production was imported on 2026-10-13 (322 records, 136 accounts), before anyone could edit, so nothing was lost.
**Known limitations:** A kept record no longer picks up later HubSpot changes to its deal through the import.
**Verified:** `lib/contracts/import.test.ts` (new case). Run against the test DB on 2026-10-13: 2 edited/voided records kept, the rest replaced.
**Docs:** [Contract records — specification §6](../specs/revenue/contract-records-specification.md#6-import-phase-1).

### Contract tab (preview): open to everyone who can see the account
**Area:** Client Profile → `/clients/<id>/contract`, and the link to it on the client profile.
**Roles affected:** Everyone. Before, only super admins could open or change it.
**Before:** The page was a 404 unless the user was a super admin, and every write was refused for anyone else.
**After:** Anyone who can see an account can open its contract tab from the link "Open the new contract tab · preview". The account's CSM, admins and super admins can edit records, record a renewal, downgrade or churn, void, and set the status by hand. Everyone else sees the same screen read-only. The Expansion card and links are left out for roles that can't see Expansion. The Contract check page stays super admins only.
**Migration / data impact:** None.
**Known limitations:** Still a preview: live ARR, status and renewal date come from HubSpot deals, and a churn recorded here does not close Expansion opportunities.
**Verified:** Implementation read (`page.tsx`, `actions.ts`, `ContractTab.tsx` under `app/(app)/clients/[id]/contract`). Checked by hand on the test DB as a super admin, and with the read-only view forced locally. Not exercised with a real CSM, guest or out-of-scope sign-in; those gates are read in code only.
**Docs:** [Contract records — specification §8.1](../specs/revenue/contract-records-specification.md#81-where-it-is-and-who-can-open-it) · [Client Profile → Contract tab (preview)](../product/client-profile/README.md#contract-tab-preview).

## 2026-10-12

### Contract check: every account's ARR and status today beside what its contract records give
**Area:** Insights → new page `/reports/contract-check` (phase 5 of the contract records rework, first part). Linked from the contract tab's preview banner; not in the Insights tabs.
**Roles affected:** Super admins only. Everyone else gets a 404. Read-only.
**Before:** The two ARRs could only be compared by running the import script's dry run.
**After:** A page lists each account with ARR today, ARR from records, the difference, status today and status from records. Totals at the top split live and churned accounts. It shows accounts with a difference by default, biggest ARR gap first, with a switch to all accounts. Each account opens its contract tab, where the difference is fixed.
**Migration / data impact:** None. Reads `clients` and `contract_records`.
**Known limitations:** Nothing switches yet: Today, Clients and Insights still use the numbers from HubSpot deals. "Renewal overdue" exists only on the records side, so it always shows as a status difference. A status set by hand is not applied in the comparison.
**Verified:** `lib/contracts/compare.test.ts` (4 tests). Checked by hand on the test DB on 2026-10-12. The 404 for other roles is read in code only.
**Docs:** [Contract records — specification §9](../specs/revenue/contract-records-specification.md#9-contract-check--the-side-by-side-page-phase-5-first-part).

---

## 2026-10-11

### Expansion: a Won opportunity whose ARR is added now also writes its contract record
**Area:** Expansion → closing as Won / "ARR recorded" · Contract tab (preview) history (phase 4 of the contract records rework).
**Roles affected:** Anyone who can close an opportunity or tick "ARR recorded" (unchanged). The result is visible only to super admins, in the contract tab preview.
**Before:** Adding a Won opportunity's ARR wrote the ARR ledger only. The contract history listed only expansions the one-time import had brought in.
**After:** The same action also writes the expansion contract record (`ctr-exp-<opportunity id>`): final ARR, currency, Won date, modules from the product. Removing the ARR (unticking, reopening or deleting the opportunity) voids that record with the reason; adding it again un-voids the same record and keeps what CS filled in on it. Both are logged in `contract_audit`.
**Migration / data impact:** None. Needs the phase 1 tables; where they are missing the write is skipped and logged on the server, and the Expansion page behaves exactly as before.
**Known limitations:** The Won form does not ask for licences added or a separate start date; fill them in on the record. An expansion won between the import run and this change reaching production is not listed until the import is re-run. Nothing live reads contract records yet.
**Verified:** Implementation read (`lib/contracts/expansion-sync.ts`, `lib/expansion/ledger-sync.ts`). Checked locally on the test DB on 2026-10-11: Won with ARR added → listed in the contract history, ARR from records equal to live ARR; reopened → record voided. The write and void have no automated test.
**Docs:** [Contract records — specification §3](../specs/revenue/contract-records-specification.md#3-expansions-are-recorded-on-the-expansion-page) · [Expansion](../product/expansion/README.md).

### Contract tab (preview): the status can be set by hand, with a reason
**Area:** Client Profile → `/clients/<id>/contract` (phase 3 of the contract records rework, first part).
**Roles affected:** Super admins only (the tab is still a preview). No change for any other role.
**Before:** The tab showed the status the contract records give, display only.
**After:** The status pill opens **Set status**. A super admin can set Onboarding, Active, Renewal
due or Renewal overdue with a required reason. It lasts 30 days, ends early when a renewal or
churn takes effect, and can be returned to **Automatic** at any time. Churned can't be set by
hand: choosing it opens the churn form (date and reasons). "Renewal overdue" now shows 14 days
after the renewal date, as decided. The status rules moved to `lib/contracts/status.ts`.
**Migration / data impact:** None. Uses `client_status_overrides` (phase 1). Each set and clear
is written to `contract_audit`.
**Known limitations:** The status set here is the contract tab's only; the account's live status
everywhere else still comes from HubSpot deals. The churn flow that closes open Expansion
opportunities is not built.
**Verified:** `lib/contracts/status.test.ts` (7 tests). Checked locally on the test DB on
2026-10-11: set Renewal due with a reason, saw it applied, returned to automatic. The 30-day
expiry and the early end at a renewal or churn are covered by tests only.
**Docs:** [Contract records — specification §8.3a](../specs/revenue/contract-records-specification.md#83a-setting-the-status-by-hand-phase-3-preview).

### Client Profile: a preview of the new contract tab, for super admins only
**Area:** Client Profile → new page `/clients/<id>/contract` (phase 2 of the contract records
rework). Reached from a link on the client profile, "Preview the new contract tab · super
admins only".
**Roles affected:** Super admins only. Everyone else gets a 404 on the page and never sees the
link; every write is also refused on the server unless the user is a super admin **and** may
edit that account (`denyClientWrite` on the record's own account). No change for any other
role.
**Before:** Contract records (phase 1) could only be created by the import and read by the
comparison script. There was no screen for them.
**After:** A super admin can open an account's contract history as read from contract records:
- A banner states that this is a preview, and shows the account's live ARR and status.
- The status the records would give, a summary with **ARR from records** beside live ARR, and
  **Open work** cards: Account setup checklist, Renewal, Expansion, Churn.
- Each record opens into a draft with **Save changes** / **Cancel**. On a sale from HubSpot the
  amount, currency, licences, complementary licences, user price and name are locked; CS fields
  (modules, global library, support level and amount, implementation level, AI credits,
  one-time fees, dates, milestones) are editable.
- **Counts toward ARR** tick to keep a record as history only. **Void this record…** with a
  required reason; a voided record stays in the history and stops counting. A HubSpot sale
  cannot be voided. Nothing is deleted.
- Record a **renewal** (1–5 years, optionally a different ARR each year, support level and
  annual support amount, USD / BHD / SAR, several global libraries), a **downgrade**, or a
  **churn** (effective date and reasons from Settings → Churn taxonomy).
- **One-time fees** on a sale or renewal: recorded, never counted toward ARR.
- Expansion is never recorded here; every expansion control links to the Expansion page.
- Every create, edit and void writes an audit row in the same transaction.
**Migration / data impact:** None of its own. It needs the phase 1 tables (`contract_records`,
`client_status_overrides`, `contract_audit` from `drizzle/contract-records.sql`) and the
import, which are in an open PR and **not yet in production**. Where the tables are missing the
page says so. Saves in the preview are real writes to `contract_records` and `contract_audit`.
**Known limitations:**
- Nothing else in Signal reads contract records yet. Live ARR, status and renewal date still
  come from HubSpot deals; the Contracts & deals card is unchanged.
- Recording a churn here does **not** change the account's live status or ARR and does **not**
  close its Expansion opportunities (phase 3).
- An expansion won on the Expansion page after the import does not appear in this history yet
  (phase 4).
- The HubSpot sync does not write contract records, so a sale closed after the last import run
  is not listed until the import is re-run. The screen says so.
- The status shown is display only; a status set by hand is not built.
**Verified:** Implementation read (`app/(app)/clients/[id]/contract/page.tsx`, `ContractTab.tsx`,
`actions.ts`, `lib/contracts/repo.ts`). Rules tested in `lib/contracts/validate.test.ts` and
`lib/contracts/view.test.ts` (14 tests pass). Checked locally on the test DB on 2026-10-11:
edited a HubSpot sale's support amount and one-time fee (blank fee label refused), recorded a
3-year renewal (ARR stays the annual value, not summed), voided it, recorded a churn (ARR from
records → 0), audit rows written. The page, actions and gates have no automated test.
**Docs:** [Contract records — specification §8](../specs/revenue/contract-records-specification.md#8-the-contract-tab-phase-2-preview) ·
[Client Profile → Contract tab (preview)](../product/client-profile/README.md#contract-tab-preview).

## 2026-10-08

### Contract records — phase 1: the tables, the import and the ARR comparison (no visible change)
**Area:** Data model · Revenue (ARR) · the coming contract rework
**Roles affected:** None yet — the app does not read these tables. Operators run the import.
**Before:** An account's contract history lived in HubSpot deals (`client_deals`, including the
HubSpot CS pipeline) plus CS overrides in JSON; ARR was the sum of ticked deals plus the ARR
ledger, which double-counts a renewal's earlier expansion and keeps churned accounts' ARR.
**After:** Three new tables — `contract_records` (every sale, renewal, expansion, downgrade and
churn, with modules, per-provider global library terms, support, one-time fees, currency,
per-year ARR, milestones and dates), `client_status_overrides` and `contract_audit`. A tested
import (`lib/contracts/import.ts`) maps today's deals into them; ARR is read with the tested
ledger (`lib/contracts/ledger.ts`). `scripts/import-contract-records.mts` dry-runs by default
and prints per-account ARR differences and flags for review.
**Migration or data impact:** Additive only. Production: paste `drizzle/contract-records.sql`
into the Supabase SQL editor. Test database: `node scripts/add-contract-tables.mjs`. On the
test database (prod clone) the import wrote 307 records for 132 accounts; live ARR
$1,263,018 → $1,258,507 from records, churned $54,454 → $0.
**Known limitations:** Not used by any page yet (phases 2–5). Four sales where a CS-edited
amount disagrees with HubSpot need a person to confirm which is right.
**Commit:** this change. **Spec:** [Contract records](../specs/revenue/contract-records-specification.md)

---

### Client Profile: Won Expansion-page opportunities now appear under Contracts & deals → Expansion
**Area:** Client Profile → General information → Contracts & deals card, Expansion tab.
**Roles affected:** Everyone who can see Expansion (`canSeeExpansion`). Guests see no
Expansion-page rows. No permission change.
**Before:** The Expansion tab listed only HubSpot CS-pipeline deals in the Expansion stage. A
Won opportunity on the Expansion page did not appear there, and the empty state said "Deals in
the CS pipeline's Expansion stage appear here."
**After:** The tab first lists the account's Won Expansion-page opportunities: name, "Won on
the Expansion page", Won date, "Counted in ARR" or "Not added to ARR yet", final ARR and
**Open on Expansion →**. They have no tracked checkbox, because their ARR reaches the account
through the ARR ledger when "ARR recorded" is ticked. They count in the tab's number, and the
card now shows when an account has only these. HubSpot CS-pipeline expansion deals still list
below while that sync runs. The empty state reads "Expansions are recorded on the Expansion
page. Once one is won, it appears here." This follows the product decision that only Closed
Won sales come from HubSpot.
**Migration / data impact:** None. Read-only; built from the existing Expansion read.
**Verified:** Implementation read (`app/(app)/clients/[id]/page.tsx`,
`components/clients/ClientProfileTabs.tsx`). Checked locally on the test DB: a Won opportunity
with ARR recorded showed as "Won on the Expansion page · Counted in ARR · $51,976".
**Commit:** this change.
**Docs:** [Client Profile → Contracts & deals card](../product/client-profile/README.md#contracts--deals-card).

---

### Expansion: "ARR recorded" now adds a Won opportunity's ARR to the account's ARR
**Area:** Expansion (`/expansion`) — close dialog and the Won record; the account's ARR as
read by the Clients directory, Client Profile and Insights.
**Roles affected:** Everyone who can write to Expansion for that account. No permission
change — still `guardOpportunity` → `canEditExpansion` + `denyClientWrite`, the same gate as
recording ARR on the client profile.
**Before:** "ARR recorded" was a check-off only. Closing an opportunity as Won, or ticking the
flag, wrote nothing to the ARR ledger. A Won $20,000 expansion was marked "ARR recorded" but
never reached the account's ARR.
**After:**
- The close dialog's checkbox reads **Add this to the account's ARR now** (unticked by
  default). The Won record shows **Add $X to ARR** / **Remove from ARR**.
- Ticking adds the final ARR to the account's ARR ledger as an expansion, effective on the
  Won date, and recomputes the account's ARR. Ticking twice never counts it twice.
- Unticking, reopening the opportunity, or deleting it removes that entry and recomputes ARR.
- **Refused** when the account has a ticked HubSpot CS-pipeline expansion deal closed within
  60 days of the Won date — the same expansion would be counted twice. The reason is shown;
  from the close dialog the opportunity still closes as Won, unticked: *Closed as Won, but its
  ARR was not added.*
**Migration or data impact:** No schema change. New `arr_events` rows (type `expansion`,
source `manual`, id `exp-won-<opportunityId>`) are created only when someone ticks the flag
from now on. Opportunities already marked "ARR recorded" before this change were **not**
backfilled — they have no ledger entry until unticked and ticked again.
**Known limitations:** The ledger has no currency column; the amount is added as-is (all
accounts are USD today).
**Decision:** Reverses spec §7.1 ("the ARR ledger remains the source of truth; this flag
records whether the two have been reconciled"); approved by the product owner 2026-10-08.
Dated note added to [the spec](../specs/revenue/expansion-opportunities-specification.md).
**Evidence:** `lib/expansion/ledger-sync.ts`, `lib/expansion/same-expansion.ts`,
`app/(app)/expansion/actions.ts`; `lib/expansion/same-expansion.test.ts` (4 tests). Verified
by hand against the local test database (ARR 17,608 → 69,584 on Won; back to 17,608 on
reopen, row removed). Documented in [product/expansion](../product/expansion/README.md) →
Business rules.
**Commit:** this change.

### Account status: a renewal no longer sends a launched account back to Onboarding
**Area:** Account lifecycle status — Clients directory, Client Profile, and everything that
reads `clients.status` (retention, at-risk and concentration analysis).
**Roles affected:** Everyone who sees account status. No permission change.
**Before:** An account was **Active** only when a **tracked** deal had a launch date. When a
HubSpot CS-pipeline renewal deal arrived and CS unticked the original sale — the deal that
carries the launch date — the account fell back to **Onboarding** on every renewal. Observed
in production for an account whose renewal arrived.
**After:** An account is **Active** when **any** of its deals, tracked or unticked, has a
launch date. Unchanged: a manual **Churned** mark wins over everything; **Renewal** (a
tracked deal's contract start or close date + 1 year falling within the next 90 days) beats
Active; an account with no tracked deals is Active when its ARR is above zero.
**Migration or data impact:** None. Status is recomputed by `recomputeClient` on every sync
and edit, so affected accounts correct themselves on the next sync. A read-only production
check found one account currently affected.
**Known limitations:** An account whose launch date was never entered on any deal still
shows Onboarding — intentionally, so the label prompts the CSM to record it.
**Evidence:** `lib/status.ts` (`computeClientStatus`); `lib/status.test.ts` — 6 tests, the
first status tests in the repository. Documented in
[product/clients](../product/clients/README.md) → "How account status is derived".
**Commit:** this change.

---

### Expansion: links can open one opportunity, one account, or a pre-filled search
**Area:** Expansion (`/expansion`) · Client Profile → Expansion card
**Roles affected:** Everyone with Expansion access (all roles except Guest) — no change to
what they can see. Writers — the card's **Add opportunity →** link now opens a pre-filled
form. Guests are unaffected: still a 404.
**Before:** `/expansion` ignored URL parameters. The client profile's Expansion card linked
to `/expansion?account=<clientId>`, but the page did not read it, so the link opened the full
board with nothing filtered or open. The card's opportunity rows linked to plain
`/expansion`, so clicking one did not open it.
**After:**
- `/expansion?opportunity=<opportunity id>` opens that opportunity's record on load. The
  client profile card's opportunity rows now use it, so clicking a row opens that record.
- `/expansion?account=<clientId>` narrows the board's search to that account's name and,
  for a viewer whose role can write to Expansion, opens the **New opportunity** form with
  the account already chosen. A read-only viewer gets the filtered board only.
- `/expansion?q=<text>` pre-fills the search box, which matches account name, opportunity
  name and product.

All three are applied only after the board has been scoped to the viewer's accounts: an
opportunity or account the viewer cannot see opens nothing. Creating an opportunity is still
checked server-side per account; the pre-filled form grants nothing.
**Migration or data impact:** None.
**Known limitations:**
- Starting values only — closing the record or form, or changing the search, does not
  update the URL.
- The account filter is a name match, not an id filter; similarly named accounts both match.
- No test covers this; verified by hand against the local test database.

**Commit:** this change (`app/(app)/expansion/page.tsx`, `app/(app)/expansion/Expansion.tsx`,
`app/(app)/expansion/dialogs.tsx`, `components/expansion/ClientExpansionCard.tsx`). Resolves the
"Expansion account link is ignored" entry in
[contradictions](../known-limitations/contradictions.md).
[Details](../product/expansion/README.md#linking-to-the-board)

---

## 2026-10-04

### Owner assignment: a Super Admin can now be — and assign themselves as — an account owner
**Area:** Client Profile (owner card) · Clients directory (inline owner picker, CSM and
Implementation owner filters) · Users & permissions
**Roles affected:** **Super Admin** — can now be named as a CSM owner or Implementation
owner, including by themselves · **Admin / Operator** — no change, already eligible ·
**Guest** — no change, still cannot be an owner · Everyone reading the clients list — a
super-admin owner now appears in the CSM and Implementation owner filters instead of being
missing from them
**Before:** The eligible-owner roster admitted only the `operator` and `admin` permission
tiers. Switching someone to `super_admin` silently removed them from the roster, which is
simultaneously the owner pickers' option list, the clients-list owner filters, and the list
`assignCsmOwner` / `assignImplementationOwner` validate a submitted email against. The
consequence, reported by the product owner on 2026-10-04: after a promotion, **nobody could
assign that person as a client's CSM owner or Implementation owner and they could not assign
themselves**, and the attempt failed with `CSM not found: <email>` — which reads like a
missing user rather than a role rule. The exclusion was justified in the code as
"super-admins belong to no team".
**After:** A named predicate, `canOwnAccounts(role)`, decides eligibility: **everyone except
a `guest`**. Super Admins and Admins are in the roster — team leads and founders own
accounts too — and because they belong to no fixed team they are offered for **whichever**
slot is being filled, CSM or Implementation, exactly like a flat operator. A Guest stays out
because a Guest edits nothing: a guest owner could not act on their own account, and work
that follows an owner (tasks, action-list rows) would land with someone unable to action it.
Owner pickers, the clients-list owner filters and the assignment validators all change
together, because all three read the one roster.
**Unchanged:** Who may **perform** an assignment — still Super Admin only, on every path
(`owner-actions.ts`). This change is about who may **be** an owner. Scoping and the write
gate are untouched: a Super Admin already saw and could edit every account, so eligibility
grants no new access. Expansion is unaffected — its opportunity owners already excluded only
guests, for their own reason (a guest has no access to Expansion at all).
**Migration or data impact:** None. No schema change, no backfill. Existing owner records
are untouched; a previously blocked assignment simply succeeds now.
**Known limitations:**
- Nothing tests `getTeamMembers`, the owner pickers, the clients-list filters or the two
  assignment validators. The predicate itself has 5 unit tests (`lib/roles.test.ts`), one of
  which asserts `guest` is the **only** excluded role, so no future role can be dropped from
  ownership by accident.
- Still no audit trail of role changes, so the promotion that triggered this bug leaves no
  record of itself.
- Eligibility is role-based only. There is no way to mark an individual person as "not
  taking accounts" short of changing their role.

**Note on how this landed.** Three steps in one day: super-admins added to the roster; then
briefly **every** role including guests; then reverted to everyone-except-a-guest on the
product owner's follow-up. Only the end state above is in the tree, and its tests assert it.

**Commit:** Uncommitted at time of writing (`lib/roles.ts`, `lib/data.ts`, new
`lib/roles.test.ts`, on top of `d0d2362`).
[Details](../business-rules/permissions-and-scoping.md#r6b--who-may-be-an-owner-everyone-except-a-guest)

---

## 2026-09-21

### HubSpot sync: accounts whose deal was won before the company qualified now appear
**Area:** Integrations and sync (recurring HubSpot sync, `/api/cron/sync`) · Clients
directory
**Roles affected:** Everyone who reads the account book — missing accounts now arrive on
their own · Super Admin / operators — fewer manual `/api/add-account` backfills · Super Admin
— may see new unowned accounts appear that previously never arrived, needing an owner
**Before:** The 4-hourly sync discovered new accounts only through Closed Won deals
(Direct/Indirect) modified since the last run. A company qualifies only when its
`customer_type` contains "arr" and its lifecycle stage is Customer. If the deal was marked
Closed Won *before* the company's fields were set, the company was skipped once and never
looked at again — correcting the company in HubSpot does not modify the deal. The account
stayed missing from Signal until someone ran `POST /api/add-account` by hand.
**After:** On every incremental run the sync also looks for companies whose **company
record** changed in the window and now qualify. Any that are not already in Signal and
have at least one Closed Won Direct/Indirect deal are added through the same path as
`/api/add-account` — same qualification rules and the same handling as any new logo: ARR
events are written and the account arrives unowned, counted in the sync's "need a CSM and
an Implementation owner" warning. The sync result also carries a warning line with the
count picked up this way. If this extra lookup fails, it is reported as a sync warning and the rest of the sync
completes.
**Migration or data impact:** None — no schema change. Newly caught accounts get their
`new_business` ARR events on the run that finds them, and need an owner set by hand.
**Known limitations:**
- Adds **new accounts only**. An existing account that was reactivated still needs
  `/api/add-account` or an edit to its deal.
- The company record must be modified **after this change deploys**, inside a sync
  window. A company corrected earlier and untouched since needs one `/api/add-account`.
- Does not run on the first sync, which only initialises the checkpoint.
- No test covers this path.

**Commit:** Uncommitted at time of writing (`lib/integrations/hubspot.ts`,
`lib/integrations/sync.ts`, on top of `580e0b7`).
[Details](../product/integrations/README.md#how-the-recurring-sync-discovers-new-accounts)

---

## 2026-09-13

### Task history: date moves, completion and hand-offs are recorded in the task's thread
**Area:** Client Profile → Tasks sidebar · Today board (task drawer, completion checkboxes)
· Notifications · Permissions
**Roles affected:** CSM (operator) — their date moves, completions and reopenings are now
visible to everyone who can read the thread; can reopen from the sidebar; loses the ability
to change tasks on accounts no longer in their scope · Admin / Super Admin — same, plus
reassignments are recorded and both owners are told; cannot remove history · Guest — no
change (still sees no thread)
**Before:** Pushing a task's due date overwrote the old date, so a task that slipped three
times looked exactly like one that was always due on its current date — the Today board
reported it on time and nobody could see it had moved. Completion and reassignment left no
trace either. A completed task could be reopened only from the Today board. When a task was
handed to someone else, the person it was taken from was not told. A notification for a
newly created task opened the account, not the task. And the server checked only that you
owned a task before letting you complete, push, edit or delete it — not that you could
still write the account it was on — so someone moved off an account could keep changing
their old tasks there.
**After:**
- **The thread records history.** Every change to a task's **due date**, **owner** or
  **status** adds a one-line entry among the comments — *"{name} moved the due date from
  4 Sep to 20 Sep"*, *"marked this done"*, *"reopened this"*, *"handed this from {name} to
  {name}"*. Written by the server in the same transaction as the change, so a change cannot
  land without its entry. Applies wherever the change is made: the account sidebar and the
  Today board.
- **Only real changes count.** Re-saving the same day, the same owner or the same status
  writes nothing.
- **History cannot be removed** — it has no remove control, and the server refuses for
  everyone, admins included. Comments are removable as before.
- **Not recorded:** title, notes, priority and focus-area edits (deliberately — they
  describe the work, not whether it is on track), task creation and task deletion.
- **Reopen** on completed tasks in the account sidebar, for tasks you may change.
- **Both owners are told about a hand-off.** The new owner still gets *"Task handed to
  you by …"*; the previous owner now gets *"… handed your task to …"*. Nobody is notified
  about their own action.
- **A "New task from …" notification opens the task**, not just the account.

**Permission changes:** **Tightened.** Completing, reopening, pushing, editing or deleting an
existing task now requires write access to the account the task is on, checked on the
server before the owner check — on the Today board as well as the profile. A user whose
scope no longer covers an account gets *"You don't have permission to edit this account."*
(or the not-found message) for their tasks there. Tasks with no account are unaffected.
Separately, **no one can remove a history entry**, although an unrestricted admin can still
remove anyone's comment.
**Migration/data:** No schema change or migration — the three history kinds were reserved in
`task_updates.kind` when the table was created. History starts accumulating on deploy;
earlier changes cannot be reconstructed.
**Known limitations:** Title, notes, priority and focus-area edits still leave no trace.
Deleting a task is not recorded and leaves its history rows orphaned and unreachable. Guests
cannot see the thread, so cannot see history. The previous-owner notification for a task
with no account links to the Today board, which will usually not open a task the recipient
no longer owns. Notifications name people by email. Tests cover which changes produce
history and how it reads (`lib/task-activity.test.ts`, 9 tests); the repository writers were
checked by hand against the test database; the server actions, gates and UI were not run
with a signed-in session.
**Docs:** [Account Tasks](../product/client-profile/account-tasks.md) ·
[permissions R6a](../business-rules/permissions-and-scoping.md#r6a--assigning-a-task-to-someone-else-is-admin-only-and-refused-rather-than-downgraded)
· [known limitations](../known-limitations/README.md#auditability)
**Commit:** the change that carries this entry (working tree at `4621fc8`, branch
`feat/task-edit-history`).

### Account tasks can be edited, pushed a week, and the overdue count says what it means
**Area:** Client Profile → Tasks sidebar · Today board → task drawer (reassignment only) ·
Notifications
**Roles affected:** CSM (operator) — edits and pushes their own tasks · Admin / Super Admin
— with an unrestricted scope, edit anyone's task; reassignment now notifies · Guest — no
change (read-only)
**Before:** Once a task existed on an account, the sidebar offered only *Mark done* and
*Show updates*. A task that slipped could either sit there overdue, or be marked done when
it was not — both misreport the Today board — and closing it and creating a new one threw
away its update thread. The done checkbox appeared on every task, including teammates'
tasks the server would refuse. The closed Tasks button showed the open count beside a bare
word "overdue", so an account with 17 open tasks and 3 missed read "17 overdue". Separately,
in both the sidebar and the Today task drawer: an admin reassigning a teammate's task to
themselves got a success and the owner never changed; and reassigning a task to someone
else told them nothing, although creating a task for them did.
**After:**
- **Edit in place.** A pencil on each task opens the same fields as Add task — title, focus
  area, due date, priority, notes, and assignee for Admin / Super Admin. Only changed fields
  are sent, so renaming an overdue task is not refused for its past date.
- **Push a week** (**Due in a week** on an undated task) moves the due date a week from the
  later of the current due date and today. A task already missed lands a week from
  *today*, not a week from the missed date; the tooltip names the new date.
- **Controls only where they work.** Done, edit and push appear on your own tasks, or on
  every task for an Admin / Super Admin with unrestricted scope — the same rule the server
  applies. Everyone still sees every task on the account and its thread.
- **The closed button reads "N open" and, separately, "M overdue".**
- **Reassigning to yourself is saved**, and **reassigning to someone else sends them a
  "Task handed to you" notification** that opens the task. Not sent when the owner did
  not actually change. The previous owner is not notified.
- Calendar dates more than a week out are formatted in UTC, so viewers west of UTC no longer
  see the day before.

**Permission changes:** none to the server gates. Reassigning to yourself still cannot take
someone else's task without admin role and unrestricted scope — the owner-scoped write only
matches your own task otherwise.
**Migration/data:** None. No schema change.
**Known limitations:** **Edits leave no history** — a pushed or changed due date overwrites
the old one and nothing is written to the task's update thread, so a slip leaves no trace.
*(Superseded in part by the task history entry above: due-date, owner and status changes,
reopening from the sidebar, the previous-owner notification and the creation notification
target were addressed the same day.)*
A completed task cannot be reopened or edited from the sidebar. The reassignment
notification is best-effort. A *creation* notification still links only to the account,
not to the task. "Today" for overdue is the server's UTC date. Only the due-date arithmetic
is tested (`lib/task-due.test.ts`, 6 tests); the server actions, gates and component are not.
**Docs:** [Account Tasks](../product/client-profile/account-tasks.md) (new) ·
[permissions R6a](../business-rules/permissions-and-scoping.md#r6a--assigning-a-task-to-someone-else-is-admin-only-and-refused-rather-than-downgraded)
**Commit:** `12b7ce7` (merged in `4621fc8`).

---

## 2026-09-10

### A workspace defines its own Tech stack categories
**Area:** Settings → Properties → Tech stack categories · Client Profile → General
information → Tech stack
**Roles affected:** Super Admin (new editor) · everyone who reads or writes a client
profile (the boxes they see) · Admin (can write the list through the API, but is not shown
the editor)
**Before:** The eight Tech stack boxes were hard-coded — HRIS, LMS, performance, ATS, SSO,
collaboration, BI, plus *Other tools* — and so were the tools each suggested while typing.
A workspace that files by Payroll or Ticketing had to push those into *Other tools*, and
adding a category, or a single suggested tool, was a code change and a deploy.
**After:** A Super Admin defines the categories in Settings → Properties → **Tech stack
categories**: rename, reorder, add, remove, and edit each category's suggested tools as one
name per line. Every client profile rendered after the save shows the new boxes, in the new
order. *Other tools* and Integration notes stay fixed, and the catch-all now suggests the
union of whatever the configured categories suggest. The shipped seven categories remain
the default, and are what a workspace sees until someone edits them.

**The rule that matters:** a category's **storage key is generated once and never changes
when its label is edited**. The key is the `clients.properties` key holding every account's
recorded tools, so renaming "BI / analytics" to "Reporting" keeps every tool already filed
under it. **Removing a category deletes nothing** — the tools stay in the database but stop
being displayed anywhere until a category with that key exists again. The removal confirm
says exactly that.

**Migration/data:** None. No schema change and no backfill; the configuration is a new
`workspace_config` key, `tech_stack_categories`, absent until an admin saves. Absent, empty
or unreadable all mean "use the shipped defaults" — including after an admin removes the
last category, who gets the seven defaults back rather than a blank section.
**Known limitations:** Nothing surfaces tools left behind by a removed category — they are
hidden, not listed, not exportable, not movable into *Other tools*. Configuration changes
are not audited or versioned, like every other `workspace_config` value. A suggestion
cannot contain a comma (the one-per-line text is parsed with the comma-splitting
`normalizeTools`). The editor is Super Admin only but the route behind it accepts any
Admin — the same mismatch Stakeholder types and Attachment categories already have. **No
test covers any of this**; the 287-test suite passes and none of it touches this code.
**Commit:** the change that carries this entry (working tree at `22d85a8`).

### Tech stack tells a reader they are a reader, and says why a save failed
**Area:** Client Profile → General information → Tech stack
**Roles affected:** Guest and any operator on an account they do not own (read) · CSM,
Admin, Super Admin (write, unchanged)
**Before:** The section rendered live inputs for everyone. Someone without write access
could type a tool, watch the chip appear, and watch it disappear a moment later with no
explanation — their 403 arrived after the chip had been drawn. The same silence hid a
network failure from a legitimate editor, so a CSM could leave the page believing they had
recorded a stack that was never written.
**After:** The section now reads the same server-resolved `canEditClient` the profile page
already had. A viewer without write access sees the recorded tools as plain chips — no
text input, no remove buttons, no click-to-edit on the notes, an em dash where a category
is empty — rather than an editor that would refuse them. For someone who *can* write, a
failed save still rolls the chip back, but now says why underneath the box: the route's own
refusal wording, an HTTP status, or "Couldn't reach the server — nothing was saved." when
the request never left the browser.

**Migration/data:** None. No schema, key or stored value changed.
**Known limitations:** Only the Tech stack section honours the flag. The admin-defined
property groups and the Account grid above it still render click-to-edit controls for a
reader and still roll back silently — the server gate has always been the real permission
and is unchanged, but the interface is now inconsistent within one tab. No test covers any
of this.
**Commit:** the change that carries this entry.

### Tech stack accepts any tool, and says so
**Area:** Client Profile → General information → Tech stack
**Roles affected:** everyone who can write a stack
**Before:** Any text was already accepted, but two things hid it. The suggestion list read
like a menu of permitted tools, and — the real trap — **hovering** a suggestion armed
Enter. With the pointer resting where the list pops open, typing an in-house tool and
pressing Enter filed whatever sat under the cursor instead.
**After:** Only arrowing onto a suggestion arms Enter; hovering still lights a row for
clicking but no longer overrides what was typed. The list is headed *Suggestions — or type
any tool and press Enter*, and the *Press Enter to add "…"* hint now appears whenever Enter
would file the typed text.

**Migration/data:** None.
**Known limitations:** The categories themselves are still fixed in code — a system that
fits none of the eight goes in *Other tools*. No test covers the input.
**Commit:** the change that carries this entry.

---

## 2026-09-09

### Client Profile records the systems an account already runs
**Area:** Client Profile → General information
**Roles affected:** CSM (operator) on owned accounts · Admin and Super Admin on any account
(write) · everyone who can open a profile (read)
**Before:** There was nowhere in Signal to write down what an account already runs — the
HRIS the org chart has to come out of, the LMS Lumofy sits beside, the identity provider
that gates every login. That answer lived in call notes and left with whoever took them.
**After:** A **Tech stack** section at the bottom of the General information tab, collapsed
by default, with a badge showing how many tools are recorded. Eight lists — HRIS / HRMS,
LMS / LXP, Performance management, ATS / recruiting, SSO / identity, Collaboration,
BI / analytics, and a catch-all *Other tools* — plus an **Integration notes** free-text box
for who owns a system, how it can be connected and what blocks a migration.

Each list is a chip box rather than a text field, because recording a stack is
list-building: known tools are offered as you type, pasting `Workday, BambooHR, Personio`
files three chips, and a name nobody has heard of (the in-house portal) is accepted exactly
like a known one. There is **no Save button** — every add and removal is written
immediately. (A failed write silently removed the chip again; corrected the next day —
see the 2026-09-10 entry below.)

**Migration/data:** **None.** Each category is its own key in `clients.properties`
(`tech_stack_hris`, `_lms`, `_performance`, `_ats`, `_sso`, `_collaboration`, `_bi`,
`_other`, plus `tech_stack_notes`) — no schema change and no backfill. Because the sync
merges properties rather than replacing them, a HubSpot sync or a re-import cannot clear a
recorded stack. **Nothing populates these fields automatically**: they are CSM-entered
only, and every account starts empty.

**Permissions:** unchanged. Writes go through the existing `PATCH /api/clients/[id]` and its
`canSeeClient` / `canEditClient` gates — an operator can record a stack only on an account
they own or have been granted.

**Known limitations:**
- The section is shown with live inputs to people who cannot save (Guests, non-owning
  operators). Their chip is drawn, the server refuses it, and it vanishes **with no error
  message**. The same silent rollback covers a genuine network failure.
- The recorded stack **feeds nothing**: no profile-completeness contribution, no health
  input, no action item, no notification, no Insights panel, no Clients-directory column,
  no export. It is readable one account at a time.
- Tool names are free text with no spelling reconciliation, so aggregating them across the
  book would need normalisation first.
- The suggestion lists are code constants, not admin-curated property options.
- No tests cover any of it.

**Documentation:** [client-profile → tech-stack](../product/client-profile/tech-stack.md)
**Commit:** `d45a6cd` ([`lib/tech-stack.ts`](../../lib/tech-stack.ts),
[`components/clients/ToolChipInput.tsx`](../../components/clients/ToolChipInput.tsx))

> **Gap in this changelog.** Entries between 2026-08-01 and 2026-09-08 are missing —
> notes, notifications and expansion work landed in that window with specifications under
> `docs/specs/` but no release entry. This entry covers `d45a6cd` only.

---

## 2026-07-31

### Use-case names and categories restored to the Definition Library
**Roles affected:** All (read) · Admin (curation)
**Before:** Eight use cases carried their old pre-document names and four sat in the wrong
category. "Employee Engagement & Feedback Measurement" read "Culture & Engagement";
"Building In-House Assessment Centers" read "Building Internal Assessment Hub"; Training
Needs Analysis and Competency Framework & Job Architecture Design sat under Performance &
Talent instead of Enablement; Hiring & Role-Based Assessments under Readiness instead of
Assessment; Certification Preparation was still cross-listed into Capability Building. 25
summaries showed the old shipped wording rather than the document's one-liner.
**After:** All 29 use cases and 6 categories match the Lumofy Use Case Definition Library
(July 2026). Enablement now holds 5 entries, Assessment & Workforce Intelligence 3.
**Cause — worth recording, because nothing failed.** The taxonomy used to be a delta on the
code-shipped list, and `overlay.renamed[id]` was how the document's renames, category moves
and summaries were stored. `7f731b7` rewrote the overlay as a flat database and removed
`renamed` from the model, so `normalizeOverlay` began discarding it. The catalogue was
dropped on the next write and the app fell back to the original shipped labels — no error,
no failing test, just quietly the wrong names.
**Migration/data:** [`scripts/reconcile-taxonomy-with-definition-library.mjs`](../../scripts/reconcile-taxonomy-with-definition-library.mjs)
re-applies the catalogue to the new model, parsing it out of
`scripts/load-use-case-definition-library.mjs` so the document remains the single source.
Dry-run by default, idempotent, touches only `use_case_taxonomy` — definitions are not
modified. **Production still needs this run**, after `restore-orphaned-use-cases.mjs`.
**Known limitations:** 15 entries the document's catalogue does not mention are left
untouched rather than retired — the same call the original loader made for 360° Feedback,
and for the same reason: dropping a use case an account may reference is worse than a count
that does not match a table.
**Commit:** `dd8d9bd`+

### Use Case Universe rebuilt as a directory
**Roles affected:** All (read) · Admin, Super Admin (curation) · CSM (account linking)
**Before:** `/use-cases` was a two-pane workbench — a filtered list on the left, the
definition on the right. It answered "what does this use case mean" but not "who is
running it": adoption was not on the list at all.
**After:** A directory. A compact header, a persistent left rail of checkbox filters
(Category, Product, Adoption) and a card grid ordered by **most adopted** rather than
alphabetically. Each card shows the accounts running that use case — initials, count and
the ARR behind them. Opening a card gives the full definition in a drawer, still edited
section by section. A use case can now be linked to an account from the directory as well
as from the client profile; both write the same record through the same permission check.
**Migration/data:** None for the schema. See the backfill entry below.
**Known limitations:** Adoption reflects only confirmed `use_case_implementations`. A
concentration read-out ("3 of 4 are Financial Institutions") renders only at two or more
accounts and has not been exercised against real data.
**Commit:** `7f731b7` ([`UseCaseDirectory.tsx`](../../components/reports/UseCaseDirectory.tsx))

### Destructive taxonomy paths no longer orphan account links
**Roles affected:** Super Admin
**Before:** The use-case database stopped being a delta layered on the code-shipped list in
this same commit, and three paths did not survive the change intact.
[`resolveTaxonomy`](../../lib/use-case-overlay.ts) now reads **only** from `overlay.added`,
so a retirement marker written without its `added` row resolves to nothing — the account
carrying that id renders blank on its profile and 404s on `/use-cases/[id]`.
A `replace` import wrote exactly that. Previously it was safe for entries the code list
still supplied, and *deliberately* destructive for team-added ones (`4214349` disclosed
that in the UI three times); with the seed gone, it became blanket orphaning.
`resetTaxonomyAction` was a plain wipe of both keys — that one orphaned live account
records from the day it shipped. And retiring A into B never moved A's accounts onto B,
despite the merge UI saying it would, because links were bucketed by their raw stored id and
`resolveThroughMerges` had no production caller.
**After:** All three preserve resolution. Replace and reset keep a *retired* taxonomy row
for anything an account still references — gone from every picker, still resolvable —
and adoption is bucketed through merge pointers, giving `resolveThroughMerges()` its first
production caller.
**Migration/data:** None going forward.
[`scripts/restore-orphaned-use-cases.mjs`](../../scripts/restore-orphaned-use-cases.mjs)
repairs the *other* orphaning case — definitions left in `use_case_library` with no
taxonomy row when the overlay stopped being a delta on the shipped list — by promoting each
into a real row under its original id. **It cannot recover a use case removed by the old
`replace` or reset paths**, because those wiped the definition as well; there is nothing
left to promote. Such an id has to be re-created by hand or re-imported.
**Known limitations:** Verified by unit test and code reading only — see below.
**Commit:** `7f731b7` · **Decisions:**
[0008](../decisions/0008-a-retirement-marker-is-not-enough-keep-the-taxonomy-row.md)

### Import hardened
**Roles affected:** Admin, Super Admin
**Before:** `sourceUrl` was scheme-checked only on the section-edit path, so an imported
`javascript:` value became a live link for every viewer of the detail page. Import wrote
its two `workspace_config` keys as separate statements, so a failure on the second left the
taxonomy rewritten against a stale library while reporting failure. Apply re-planned against
a fresh read, so a use case added between preview and apply could be retired beyond what the
typed confirmation covered.
**After:** `safeHttpUrl()` validates on read, on import and at render. Both keys are written
in one transaction. Apply re-validates the previewed removals and refuses on mismatch,
naming what would additionally be retired. Duplicates the file drops are reported instead of
being silently skipped.
**No permission change.** `7f731b7` briefly moved apply-import and reset to `isSuperAdmin`
on the reading that `lib/auth.ts` reserves destructive actions for the crown. That was
reverted in `498db1f` by product decision: **Admins keep both rights.** Curating the
taxonomy is the Admin's job, and importing or resetting it is part of curating it — the
safety on those paths is procedural (preview, typed confirmation, automatic backup before a
replace, removal re-validation) and reinforced by the orphan-preserving behaviour above.
Net effect across the branch: every Universe gate is `isAdminOrSuper`, exactly as before.
**Known limitations:** Not exercised in a browser — verified by unit tests over the pure
functions and by reading the server actions.
**Commit:** `7f731b7`, permission revert in `498db1f` · **Decisions:**
[0009](../decisions/0009-validate-outbound-urls-on-read-not-only-on-write.md)

### Client profile: rejected actions are now visible
**Roles affected:** CSM, Admin
**Before:** The account Tasks sheet lists tasks across all owners, but completing a
teammate's task failed silently — the server correctly refused, and the checkbox just
bounced back. Separately, a non-admin could pick an assignee; the server quietly reassigned
the task to them and returned success, so they believed a teammate had been tasked.
**After:** The rejection message renders in both states — the error element moved out of the
add-task block, which is the only place it had ever been rendered. `createTaskAction`
refuses a non-admin reassignment with the same wording `updateTaskAction` already used, and
the picker is gated on the predicate the server enforces (`editsAllClients(role)`).
**Also in this commit:** editing a use-case implementation no longer nulls `missionId`. The
edit form never sends the field, so every save silently wiped whatever was linked. Latent
today — nothing writes `missionId` yet — but a data-loss bug the moment something does.
**Commit:** `7f731b7` ([`AccountTasks.tsx`](../../components/clients/AccountTasks.tsx))

### Existing adoption backfilled into the new store
**Roles affected:** All (read)
**Before:** Adoption read from `clients.properties.use_case_implementations`, a new key. The
workspace already knew which accounts had which use cases — from `client_deals.use_cases`
(what Sales recorded) and the old account picker — but none of it reached the Universe, so
nearly every use case showed "No clients yet".
**After:** [`scripts/backfill-use-case-implementations.mjs`](../../scripts/backfill-use-case-implementations.mjs)
resolves both sources through the existing alias table in
[`lib/use-cases.ts`](../../lib/use-cases.ts), checks each result against the live taxonomy,
and creates one record per (account, use case) at status **exploring** with a note naming
the source. Deliberately not "live" — nobody has confirmed delivery.
**Migration/data:** Dry-run by default; `--yes` to write. Idempotent, and never modifies an
existing record. Applied to the **clone database**: 85 associations across 38 accounts,
covering 19 of 29 use cases. **Not yet run against production** — until it is, the Universe
there still reads "No clients yet" for most of the library. *(The run figures are reported
from that execution; they cannot be reproduced from this repository.)*

**19 of 29 is the ceiling from existing data, not a shortfall.** The ten with no links have
no source to draw on: HubSpot's `use_cases` picklist cannot express them. `lib/use-cases.ts`
records the same fact — *"11 of the 23 cannot be selected in HubSpot at all (nobody can
record AI Readiness or Digital Transformation on a deal)"*. Those ten — GDP, IDPs, PIPs, AI
Readiness, 360° Feedback, Career Coaching, Career Transition Readiness, Culture &
Engagement, Digital Transformation, Hiring & Role-Based Assessments — can only be populated
by a CSM recording them on an account.

**A first pass filtered deals to `tracked = true` and under-counted.** `tracked` marks a
deal dead for ARR purposes; it says nothing about whether the client is still a customer.
Excluding those deals dropped two live accounts — one `active`, one in `renewal`, roughly
$84k between them — whose use-case declarations happen to sit on a dead deal, and with them
the only evidence for Training Needs Analysis and Internal Knowledge Base Development, both
of which then read "No clients yet". The filter was removed; what a client said they wanted
is the record, and the commercial state of the deal it was attached to is a separate
question. **Open:** four churned accounts now carry links from this backfill. Their ARR is
$0 so no revenue figure is affected, but they do count toward the client counts on a card.
**Known limitations:** The script depends on the taxonomy being keyed by the same canonical
slugs `lib/use-cases.ts` uses — true of this workspace for historical reasons, not
guaranteed by the code
([use-case-universe §2](../product/use-case-universe/README.md)). One alias was added for a
stored slug variant (`compliance_regulatory`) that previously resolved to nothing on the
accounts carrying it. Other stale slugs may exist elsewhere; the script reports every value
it could not confidently match rather than guessing.
**Commit:** `7f731b7`

### Documentation set, repo instructions, and a no-database notice
**Roles affected:** Everyone (the notice); Engineering and anyone maintaining Signal (the
rest)
**Before:** There was no product documentation in the repository, and an app booted without
`DATABASE_URL` rendered the full shell with empty tables — indistinguishable from a
workspace that genuinely has no data, now that `lib/data.ts` no longer falls back to a
sample seed.
**After:** `/docs` lands with 48 documents (product map, per-area features, business rules,
data model, architecture, decision records, known limitations, this changelog), plus
`CLAUDE.md`, the `signal-product-documenter` agent definition, and
[`scripts/docs-check.mjs`](../../scripts/docs-check.mjs), which validates every internal
link, every cited repository path, and required verification metadata. An unconfigured
deployment now renders a plain notice naming `DATABASE_URL` instead of empty tables, and
does no data work at all — the check runs before the layout's reads.
**Migration/data:** None. Also newly *tracked* (not newly written, and not wired to
anything): the health-engine schema `lib/db/health-schema.ts` and `drizzle/health-*.sql`,
`lib/metrics/team.ts`, and several maintenance scripts.
**Known limitations:** The health-engine schema has **no writer** and is not referenced by
shipped code. Do not read its presence as the engine being live — see
[health-engine.md](../health-engine.md).
**Commit:** `15329e3`

---

## 2026-07-29

### Use Case Universe: export and import between environments
**Roles affected:** Admin, Super Admin
**Before:** A use-case library authored in one environment had to be re-typed in another.
**After:** The Universe can be exported as JSON and imported elsewhere, **matched by name**
— because ids are generated per environment and matching on them would make every entry
arrive as a duplicate. Two modes: `merge` (default — anything the file omits is left alone)
and `replace` (rebuild from the file; omitted entries are **retired, never hard-deleted**,
so no account's recorded implementation is orphaned). The preview states how many accounts
each retirement affects **before** anything is written, and a destructive replace takes a
typed confirmation.
**Data impact:** Writes `workspace_config.use_case_taxonomy` and the definition library.
**Limitations at the time:** under the delta model then in force, `replace` **genuinely
deleted a team-added entry** the file omitted — no retirement, no trace, no restore — and
the UI said so in three places, including per-entry account counts. Only entries shipped in
`lib/use-cases.ts` were retired instead, because the code list kept them resolving.
`resetTaxonomyAction` was a plain `save({})` wipe, gated at Admin. Both behaviours were
changed by `7f731b7` when the shipped seed was removed — see 2026-07-31 above.
**Commits:** `c831c6f`, `4214349` · **Decision:**
[0010](../decisions/0010-transfer-the-universe-by-name-never-by-id.md)

### Security: closed a middleware bypass, an IDOR, and fail-open secret checks
**Roles affected:** Everyone — this one matters
**Before:** The middleware matcher excluded any path containing a dot **anywhere**. Because
Next dispatches a server action as a POST to a page URL, `POST /clients/x.y` matched the
`[id]` route, **skipped Clerk entirely, and executed server actions with no session**.
`getClientForProfile` compounded it by returning the unfiltered client record when the role
was null. Separately, an unset `CRON_SECRET` skipped the cron auth check entirely, leaving
every scheduled route open.
**After:** Clerk's canonical matcher is used verbatim — an explicit static-extension list,
so a dotted *dynamic segment* stays inside the middleware while real assets skip it. A null
role now denies. A missing `CRON_SECRET` is a **503 refusal in production**, not a free pass.
**Data impact:** None.
**Commits:** `33d27d1`, `5e836b5`, `9ab8851`

### Removed `/scratch-wf`: it served the staff directory to anonymous users
**Roles affected:** Everyone
**Before:** `/scratch-wf` was in the public route list on the assumption that `getClients()`
is role-scoped. It is — but `buildTodaySnapshot()` also calls `getAppUsers()`, which has
**no role, session or scope check**, and `TodayWorkspace` is a client component, so the
whole staff directory (emails, names, permission tiers, departments, bootstrap super-admin
addresses) was serialized into the RSC payload of an unauthenticated page.
**After:** The route is deleted. `/today` serves the same thing behind auth.
**Known limitation:** **`getAppUsers()` is still unscoped.** Behind auth this exposes the
internal directory to every signed-in user, including Guests.
**Commit:** `8f00fed`

### Use Case Universe: definitions loaded, "Draft" removed, library page redesigned
**Roles affected:** Product, CS leadership, CSMs
**Before:** The library shipped empty and every entry showed "Draft · Needs review" — two
labels for one fact, on every card, which trains people to ignore both. The dense list
truncated each definition to one line, so 28 use cases looked identical.
**After:** 28 definitions loaded from the Lumofy Use Case Definition Library — each with a
customer problem, desired outcome, two client phrases, buyer/owner/population, four
capabilities and four success indicators. Lifecycle is now `Active`/`Archived`; review
state is **derived** from `lastReviewedAt` and cannot drift. **An active, freshly reviewed
entry shows no chip at all.** The library is cards grouped by category, showing the category
blurb that existed all along and was never displayed.
**Data impact:** Content written to `workspace_config`.
**Commits:** `7a1e654`, `508a7e5`, `076faeb`, `1342876`, `15e719c`, `41b1a88`, `f2abdc5`

### Client Profile: canonical use-case definitions separated from account implementations
**Roles affected:** CSMs, Implementation, Product
**Before:** The use-case detail page read as a formatted document, opening with four quotes
and reading as a feature list. A CSM had nowhere to record what *their* account was doing
with a use case.
**After:** `customerProblem` and `desiredOutcome` are new and required, so the page answers
the basics. **`UseCaseImplementation` is new** — status, account-specific objective, scope,
CSM, client owner, target date, next step and notes — **stored on the client**, so it
inherits account permissions and survives a use case being retired. **Editing one never
touches the other.**
**Data impact:** `clients.properties.use_case_implementations`.
**Commit:** `8e85ced` · **Decision:** [0001](../decisions/0001-separate-use-case-definition-from-client-application.md)

### Taxonomy: "Other" and "Not yet established" removed
**Roles affected:** CSMs, Sales-facing reporting
**Before:** Both were selectable use cases.
**After:** Neither names something a client is trying to achieve — they record that nobody
wrote one down. They now resolve to nothing and surface as **unrecognised**.
**Commit:** `f49ae12`

---

## 2026-07-28

### Use cases become an account-level decision
**Roles affected:** CSMs, Revenue, Product
**Before:** Use cases existed only on the deal, fed from HubSpot's picklist. The
account-level view was **derived and read-only**, so a CSM who learned in month four what
the account was really doing had nowhere to record it — and the sync rewrote the only
writable copy every four hours.
**After:** Sales-declared and CS-confirmed use cases are kept **apart and compared**,
because the gap is the point: sold-but-never-confirmed is a promise nobody validated;
confirmed-but-never-sold is expansion signal.
**Commit:** `8d295cb`

### Taxonomy rebuilt on the published 23
**Roles affected:** Product, Revenue, CSMs
**Before:** The model was built on HubSpot's picklist, which predates the published taxonomy
and had drifted: 11 of the published 23 **cannot be selected in HubSpot at all**; two
HubSpot options collapse into one published use case; five live values have no home in the
23, led by Qiwa Disclosure at 8 deal-uses.
**After:** A use case may belong to **several** categories (26 slots over 23 use cases).
HubSpot values are **aliased onto canonical ids on read** — no migration, and every
historical value stays resolvable. A value with real usage and no canonical home is carried
as **unresolved**, not folded into a near-match.
**Data impact:** None — read-time aliasing.
**Commits:** `5e15643`, `f6b6030`, `e13d8a8`, `084778c`
**Decision:** [0002](../decisions/0002-rebuild-the-taxonomy-on-the-published-23-and-alias-hubspot-on-read.md)

### Stakeholders: the account relationship workspace
**Roles affected:** CSMs, Implementation
**Before:** Contacts were 8 HubSpot-synced fields, and stakeholder mapping was a role →
contact matrix. Neither could express influence, sentiment, decision authority, reporting
lines, or which critical role was missing before a renewal.
**After:** A **stakeholder profile** is a record *about a person in the context of one
account*. When backed by a synced contact it keeps HubSpot as the source of truth for
identity and layers only the relationship intelligence on top; a profile with no contact is
a person the CSM knows who was never in HubSpot — equally valid.
**Data impact:** `clients.properties.stakeholder_profiles` / `stakeholder_links`, written
through the atomic JSONB merge.
**Commits:** `bf61b36`, `93d58a0`

### Owner reassignment is Super Admin only, on every path
**Roles affected:** Admin, Operator
**Before:** The restriction was enforced in the UI only.
**After:** Enforced server-side on every path. "Unassigned" is itself the assign target on
the owner cells.
**Commits:** `13d0772`, `858dcd1`

### HubSpot sync stops silently discarding malformed numbers
**Roles affected:** Everyone reading account data
**Before:** A malformed number from HubSpot was silently dropped.
**After:** Handled explicitly.
**Commit:** `86e5e4f`

### Today: triage made durable, and signals reach the focus boxes
**Roles affected:** CSMs, Admins
**Before:** "Mark reviewed" and "Snooze" were `useState` sets — they looked exactly like
logging and evaporated on the next page load. Detected signals did not reach the focus
areas, and user-created focus areas were invisible.
**After:** A priority is derived per render and has no row, so **the decision itself is
stored**, keyed by the person who made it, in `workspace_config` under
`today_triage:{email}`. **Snooze is dated and expires**; "reviewed" clears when the
underlying priority changes shape — deliberately unlike the Action list's dismissal, which
is sticky forever. Signals now reach the focus boxes and convert to tasks in one click, and
a task made from a focus-area row points at its signal.
**Data impact:** `workspace_config`, per user.
**Commits:** `b3669dc`, `b85e810`, `2b44232`, `5242ac0`, `2b0c1aa`, `c7dadbb`

---

## 2026-07-26 / 27

- **Today never renders the demo snapshot when a database is configured** (`f33542f`).
- **Fixed a lost-update race on `clients.properties` JSONB** — the atomic `properties ||
  patch` merge that all account-scoped product state now relies on (`8827cc0`).
- **Fixed drawers stealing focus on every keystroke** — "Add Task" could not be typed into
  (`8309d56`).
- **Add Client:** pick the owner, suggest known values, warn on duplicates (`855375e`).
- **Clients:** removed the command-bar tiles (`cc78103`).

---

## Before this changelog

189 commits precede 2026-07-26, covering the original build: the account book and sync,
Client Profile tabs, the ARR ledger and retention reporting, health scoring, CS Pulse,
projects, notifications, the Action list, the import tool, and the health engine.

They are **not reconstructed here.** Reconstructing user-facing release notes from commits
alone, months after the fact, would produce plausible text that nobody verified — the exact
failure this documentation exists to prevent. The relevant behaviour is documented as
*current state* under [`docs/product/`](../product/) instead.

`git log --format='%ad|%h|%s' --date=short` is the record.

---

## How to add an entry

Run the `signal-product-documenter` agent in **Change mode** (after a feature) or **Release
mode** (before a release). Never write "Updated component." Write what changed for a person
using Signal.
