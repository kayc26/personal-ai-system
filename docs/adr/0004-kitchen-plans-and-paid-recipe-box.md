# ADR-0004: Kitchen plans: the recipe box is a paid add-on

- **Date**: 2026-12-04
- **Iteration**: 3
- **Status**: Draft
- **Deciders**: Kay (decides), Ari (Claude Opus 5.5, recommends)
- **Relates to**: [ADR-0002](0002-oauth-through-neon-auth.md) (sign-in), [ADR-0003](0003-kitchen-multi-user-data-model.md) (data model)

**TL;DR**: Every kitchen user gets the shared inventory for free. The recipe box (saved recipes, the "this week" list, home cooks) is a paid plan. One `members` table in the server's database records who's allowed in and each member's plan, and the server shows the recipe tools only to members on that plan. To start, Kay sets plans by hand after being paid. Stripe comes later. Households come next, in one deployment, and kitchen ships as one plugin whose recipe skills check for the tools.

---

## Context

- Kitchen now requires sign-in, and an allowlist of user ids in a Render environment variable decides who gets in (ADR-0002). The first roommate is joining.
- Prompt #16 moves 12 recipe and home-cook tools into kitchen (ADR-0003 decision 3).
- Claude loads every tool description from a connector into every chat, whether or not a tool is used. Twelve recipe tools cost every user tokens on every chat. On a free Claude plan, that limit runs out sooner. The tokens come out of each user's own Claude plan, not Kay's.
- What Kay pays for is hosting: Render (the free instance sleeps when idle) and Neon.
- Kay (2026-12-04): roommates who don't want the recipe box shouldn't pay its token cost. Users who want it pay extra. The system should be able to grow past one household.
- The website plan's "What does it cost?" question stays open. This record decides who gets what, not the price.

## Decision

1. **Two plans: `free` and `recipes`.** `free` gets the 8 inventory tools. `recipes` adds the recipe and home-cook tools from prompt #16. A new member starts on `free`.
2. **Who's in and their plan live in one database table, not in Render** (QST-ACCESS-LIST: A). A `members` table in `neondb` has `user_id`, `plan` and `paid_until`, and replaces the `ALLOWED_USER_IDS` environment variable in prompt #16. A signed-in user without a row is refused, as today. Adding or removing someone is a script run, with no restart. When `paid_until` is past, the member is on `free` again, and their recipes stay stored. An empty `paid_until` means no end date. On its first start, the server copies the ids in `ALLOWED_USER_IDS` into the table, so nobody is locked out during the switch. The variable is then removed from Render.
3. **Users see only what their plan includes.** The tool list the server sends depends on the signed-in user's plan, so a free user's Claude never loads the recipe tools. Each recipe tool also checks the plan when it's called, so the hidden tools can't be reached by name. After upgrading, a user reconnects the connector to see the new tools.
4. **Reading a roommate's recipes needs the `recipes` plan.** This follows from 3: the read goes through the recipe tools. ADR-0003 decision 4 still holds for users on that plan.
5. **Payment starts by hand.** A user pays Kay outside the system, and Kay sets their plan with a script. The server stores no payment details.
6. **A plan is not a role.** It only decides which tools a user sees. ADR-0003's "no roles or admin users" still holds: nobody gets extra powers over other users' data.
7. **Households in one deployment** (QST-HOUSEHOLDS: B). A households table, each member in one household, and the inventory scoped to the household server-side. Built as its own prompt after #16, and before anyone outside Kay's household joins. When it ships, it supersedes ADR-0003 decision 1. It will extend the `members` table from decision 2, not replace it.
8. **One kitchen plugin; recipe skills check** (QST-PLUGIN-SPLIT: B). When kitchen is packaged, one `kitchen` plugin carries every skill. Each recipe skill starts by checking that the recipe tools are available; if not, it says the recipe box is a paid plan and stops. Free members still load the recipe skills' short descriptions, a cost Kay accepted for one install. The server remains the only place a plan is enforced.

Do not build: Stripe or any payment handling, prices, trials, more plans than these two, gating inventory tools, roles or admins, self-service sign-up or invites, households (decision 7, its own prompt), packaging kitchen as a plugin (decision 8, its own prompt).

---

## Questions

### QST-HOUSEHOLDS: How does kitchen serve more than one household?
- Status: answered
- Why asking: ADR-0003 decision 1 makes one deployment serve one household: everyone allowed shares one inventory. A paying user from another household would see and change Kay's food. This has to be settled before anyone outside Kay's household joins.
- Need: pick a letter (or override — any shape answers)

Options:
- **A — One deployment per household**: keep ADR-0003 decision 1. Each household gets its own Render service, Neon branch and sign-in setup. No code change, but every new household is an hour of setup and another service to pay for and keep updated.
- **B — Households in one deployment**: add a households table. Each user belongs to one household, and the inventory is scoped to it server-side, the way recipes are scoped to a person. One server and one database for everyone. Supersedes ADR-0003 decision 1.
- **C — Not yet**: stay one household. Decide when the first outside user is real.

**Recommendation**: (by Ari, Claude Opus 5.5, 2026-12-04)
**B — Households in one deployment**, built as its own prompt after #16 and before anyone outside the household joins. Rationale: the inventory is the only shared table left, so scoping it by household mirrors what #16 does for recipes. Paid plans only make sense if a new user can join without Kay deploying a server for them.
Confidence: 0.7, because no outside user is waiting yet, and the website plan hasn't settled whether users self-host. If wrong: if users will self-host, A; if nobody outside joins this term, C.

**ANS:** (by kayc26)
b

---

### QST-ACCESS-LIST: Where does the list of who's allowed in live?
- Status: answered
- Why asking: today the allowlist is a Render environment variable, so adding a user means a dashboard edit and a restart. With plans in the database (decision 2), who's allowed in and what they get would live in two places.
- Need: pick a letter (or override — any shape answers)

Options:
- **A — Move it now**: prompt #16 moves the allowlist into the database with plans. Adding a user becomes a script run, with no restart. It changes sign-in code that is live and tested.
- **B — Move it with households**: keep the environment variable through #16, and move it in the households prompt, which reworks membership anyway.
- **C — Keep it in Render**: the environment variable stays the allowlist for good.

**Recommendation**: (by Ari, Claude Opus 5.5, 2026-12-04)
**B — Move it with households.** Rationale: #16 is already large (tables, 12 tools, an import). Households will decide what membership means, so moving the list now could mean redoing it then. Two places is fine for a handful of users.
Confidence: 0.65, because users will join faster than expected if a roommate brings friends. If wrong: if Kay adds users weekly, A; if QST-HOUSEHOLDS gets C, C.

**ANS:** (by kayc26)
a

---

### QST-PLUGIN-SPLIT: When kitchen becomes a plugin, how do the skills follow the plans?
- Status: answered
- Why asking: the server hides recipe tools from free users (decision 3), but a plugin's skills reach everyone who installs it. In one combined plugin, free users would load the recipe skills' descriptions in every chat, and those skills point at tools they don't have, so Claude may try a recipe action and fail. Plugins now install in the Claude app on every plan, so free users will hit this, not just Claude Code users.
- Need: pick a letter (or override — any shape answers)

Options:
- **A — Two plugins**: `kitchen` (the connector and the inventory skills) for everyone, and `kitchen-recipes` (the recipe skills) for users on the recipes plan. Both use the same server. Free users install one; paying users install both. Installing `kitchen-recipes` unlocks nothing, since the server still checks the plan.
- **B — One plugin, skills that check**: one `kitchen` plugin with every skill. Each recipe skill starts with "if the recipe tools aren't available, say the recipe box is a paid plan and stop." One install for everyone, but free users still load the recipe skills' descriptions.
- **C — One plugin, decide later**: package everything together now and revisit when a free user complains.

**Recommendation**: (by Ari, Claude Opus 5.5, 2026-12-04)
**A — Two plugins.** Rationale: it matches the plans one to one, so a free user's Claude carries nothing from the recipe box, which is the token cost decision 3 exists to avoid. Upgrading is one extra install, and the server stays the only place a plan is enforced.
Confidence: 0.7, because two installs is more for a paying user to get right, and skill descriptions are short, so B's cost is small. If wrong: if paying users forget the second plugin or find two installs confusing, B.

**ANS:** (by kayc26)
b

---

## Iterations

### Iteration 1 — 2026-12-04
- **Trigger**: the first roommate joined. Kay doesn't want free users paying the recipe tools' token cost, and wants paid access to the recipe box.
- **Contributors**: Kay, Ari (Claude Opus 5.5).
- **Changes**: first draft. Decisions 1–6 were agreed in chat. Two questions remain open.
- **Outcome**: Draft. Prompt #16 gains a plans step.

### Iteration 2 — 2026-12-04
- **Trigger**: plugins now install in the Claude app on every plan, so free users will get kitchen's skills through a plugin.
- **Contributors**: Kay, Ari (Claude Opus 5.5).
- **Changes**: new question QST-PLUGIN-SPLIT. Do-not-build adds packaging.
- **Outcome**: Draft. Three questions open.

### Iteration 3 — 2026-12-04
- **Trigger**: Kay answered all three questions.
- **Contributors**: Kay, Ari (Claude Opus 5.5).
- **Changes**: QST-ACCESS-LIST A (against Ari's B): decision 2 merges the allowlist and plans into one `members` table in prompt #16; a user without a row is refused. QST-HOUSEHOLDS B: new decision 7. QST-PLUGIN-SPLIT B (against Ari's A): new decision 8. Do-not-build updated. ADR-0002 decision 9 and ADR-0003 decision 1 gain pointers here.
- **Outcome**: Draft. No open questions. Prompt #16 revised for `members`; households and packaging are later prompts.
