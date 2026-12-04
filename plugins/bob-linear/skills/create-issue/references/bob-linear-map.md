# BOB in Linear: the map

Snapshot of December 3, 2026. Workspace: `bankofbots`. Full team guide: the Linear doc **How RnD uses Linear**. Live Linear data wins over this file.

## Teams

| Team | Key | Takes |
| -- | -- | -- |
| RnD | RND | Product, engineering, design, data |
| OPS | OPS | Operations, finance, compliance paperwork, vendors, people |

## Statuses (both teams)

Triage → Backlog → Todo → In Progress → In Review → (RnD only: Testing) → Done. Plus Canceled and Duplicate.
New issues go to **Triage**. Done means live for customers.

## Issue labels (one per group)

- **Type** (RnD): Bug, Feature, Improvement, Tech debt
- **Risk**: Internal (no customer data, no money), Customer-facing (customers see or use it), Money & data (payments, ledger, personal data, KYC: Jason or Maxim (CSO) approves; personal data needs Maxim)

Product area is a **project** label, not an issue label. An issue gets its area from its project. For an issue with no project, name the area in the first line of the description: Books, Invoicing, Payments & processing, Banking, Onboarding & KYB, Channels & mobile, Platform & API.

If the team later adds issue labels such as CXP-1 to CXP-4, Blocks deal or Churn risk, use them when they exist and fit. Check the live label list.

## Initiatives, projects, milestones

The structure (adopted Dec 3, being rolled out bet by bet):

- **Initiative = a bet.** Example: `Bet 1 · BOB Books`. The MCP can't create initiatives; a person does it in the Linear UI.
- **Project = one Notion PRD, with one owner** (the project lead = the PRD owner). Lives under its bet's initiative.
- **Milestones**: `0 · PRD and design approved` comes first, then numbered build gates.
- **Issues**: gate issues are parents, with one sub-issue per bob-coordination PLAN row titled `[BR-Tx] ...`. People's work (PRD, design, reviews, release) is normal issues.

Always list initiatives, projects and milestones live: they change.

## Bets

Bets are Linear initiatives. List them live and match the ask to one by meaning.

Not every issue needs a project. Standalone bugs and small requests (about 40% of the work) have none.

## Priority rubric

| Priority | When |
| -- | -- |
| Urgent | Money stopped, data exposed, or onboarding blocked. Tell the person to message Jason the same day. |
| High | Blocks a bet milestone, blocks a deal, a churn risk, or a bug many customers hit |
| Medium | Default. Real value, nothing on fire. |
| Low | Nice to have, cosmetic, rare edge case |

## Story points (Estimate field)

| Points | Means |
| -- | -- |
| 1 | Under half a day |
| 2 | About a day |
| 3 | 2–3 days |
| 5 | About a week |
| 8 | Too big: split into sub-issues |

## People

Adam, Jason (Bet 3 lead; Urgent issues go to him), Kody, Alfredo (Head of Ops), Maxim (CSO; security and personal-data reviews), Corver, TJ, AK and Mitchell. Match an assignee the person names against the live user list. Some people may not have accepted their Linear invite yet; if a name isn't in the list, leave the issue unassigned and say who to assign once they join.

## ARR and customers

Customers in Linear carry the **company name**, its web domain, the full ID as external ID, and ARR as revenue. Each customer request links to the company's Attio record. Never people's names, emails, phone numbers, KYC, account numbers or statements. Every customer-driven issue gets a customer need, and one issue can carry many customers, so Linear can sort issues by how many customers ask and the revenue behind them.

Claude reads customers from **Attio** (`companies`, workspace `bank-of-bots`). The backend copies signups there from BOB's database, which Claude can't reach. Record link: `https://app.attio.com/bank-of-bots/company/<record_id>/overview`.

| Attio attribute | Use |
| -- | -- |
| `name` | The Linear customer's name |
| `account_id` | The customer's ID. Empty for most accounts as of Dec 3 |
| `bob_lead_id` | The `wl_...` waitlist ID. Use it while `account_id` is empty |
| `current_arr` | What the customer pays today. Goes into the Linear customer's revenue |
| `potential_arr` | What BOB could earn. Mention it in the need's body only, never as revenue |

As of Dec 3, `current_arr` and `potential_arr` are empty for every company, so revenue stays blank until they are filled.
