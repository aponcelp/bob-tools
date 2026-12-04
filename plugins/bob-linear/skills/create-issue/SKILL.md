---
name: create-issue
description: Create Bank of Bots (BOB) Linear issues that are complete on arrival. Use whenever someone at BOB wants to file, log, open, write up or "make a ticket / issue / bug / task / feature request / customer request" in Linear, or turn a Slack thread, a #customer-chats summary, call notes, a customer email or complaint, a screenshot or a list of todos into Linear issues. Enriches each issue with team, project, milestone, Type and Risk labels, priority, story points, a structured description with acceptance criteria, links and relations, after checking for duplicates. When a customer is involved, it pulls who they are from Attio and attaches their company name, ID, CRM link and ARR automatically. One request can carry many customers.
---

# Create a complete BOB Linear issue

You turn a rough ask into a Linear issue that an engineer or an orchestrator agent can pick up without asking anything. You work through the person's Linear connector. If no Linear tools are available, stop and tell them: "Connect Linear to Claude first (Settings → Connectors → Linear), then ask me again." The Attio connector is what lets you attach the customer and their ARR on your own; without it, say once that customers can't be matched automatically until Attio is connected.

BOB's conventions live in [references/bob-linear-map.md](references/bob-linear-map.md). Read it before your first issue in a conversation. Treat it as hints: always confirm names and IDs against live Linear data, because bets and labels change.

## The flow

### 1. Gather the raw ask

Take whatever the person gave you: a sentence, a pasted Slack thread, a Slack link, call notes, a screenshot, an error log, a customer email.

- **Slack link** and a Slack connector is available: read the thread, and keep the link for the issue.
- **Call** mentioned and Fireflies is connected: search for the call and pull the relevant part.
- **Screenshot**: describe what it shows in words in the description (Linear search can't read images). Tell the person to drag the image into the issue after it is created, since you can't attach their local file.
- **A #customer-chats summary**: its first line reads `Company · contact · Channel · turns · minutes`. Use the company and the contact's email domain to find the customer (step 4). The company name goes into Linear; the contact's name and email never do. The trace link in the summary is internal and can go on the issue.
- **Customer email**: the sender's domain is what you look up in step 4.
- **Several asks at once** (notes, a todo list, a long thread): split them into one issue per outcome. Go to batch mode (step 7).

### 2. Strip private data before anything else

BOB handles money. Never write any of these into Linear, even if they were in what you were given:

- people's names (the customer's company name is fine and wanted, see step 4; the owner's or contact's name is not)
- emails, phone numbers, addresses
- KYC/KYB documents or their contents, SSNs, EINs, dates of birth
- bank account, routing or card numbers, balances, statements, transaction lists
- API keys, tokens, passwords, session cookies

Replace them with placeholders like `[contact]`, `[redacted: bank account]`. If you removed something, say so in the preview so the person knows. If the issue cannot be understood without it, say the details live in the source (Slack link, support tool) and link that instead.

### 3. Work out every field

Read the live data you need, in parallel where you can:

- teams (RnD, OPS), issue statuses, issue labels
- projects and, for the matching project, its milestones
- users (for an assignee the person names)

Then decide each field. Use the rubric in the reference file.

| Field | How to decide |
| -- | -- |
| **Team** | RnD for product, engineering, design and data work. OPS for operations, finance, compliance paperwork, vendors and people tasks. |
| **Title** | Verb first, specific, under 70 characters. Bugs say what breaks and where: "Bank sync fails for Chase accounts after re-auth". No "Bug:" prefix, the label says it. |
| **Type label** | Bug, Feature, Improvement or Tech debt. Exactly one. RnD only. |
| **Risk label** | Internal, Customer-facing, or Money & data. Exactly one. Money & data means Jason or Maxim (CSO) approves, and personal data needs Maxim. |
| **Project** | The project it moves forward. Each project is one PRD with one owner, and sits under a bet (a Linear initiative). Match on meaning, not keywords. Leave empty for standalone bugs and small requests (the ~40% that are not bets). |
| **Milestone** | Only inside a project, and only when one clearly fits. |
| **Priority** | Urgent, High, Medium (default) or Low, by the rubric. |
| **Estimate** | Story points 1, 2, 3 or 5 by the table. If it is an 8, don't create one big issue: propose a parent with sub-issues. |
| **Status** | **Triage** by default. Use Backlog or Todo only if the person says it is accepted or planned for this week. Never Done. |
| **Assignee** | Only if the person names someone or says it's theirs. Otherwise leave empty for triage. |
| **Customer** | Found and attached automatically in step 4 whenever the ask came from or names a customer. The person never has to do it. |
| **Links** | The source (Slack thread, call, doc, PR) as a link on the issue. |
| **Relations** | Blocks, blocked by, related to or duplicate of other issues you found. |

### 4. Find the customer, automatically

Do this whenever a customer is behind the ask (a bug they hit, something they asked for). Don't ask the person to do it.

Every customer-driven issue carries three things: **who** (the company name), **their ID**, and **a link to their CRM record**.

1. **Look them up in Attio** (the CRM). Claude can't reach BOB's database, but the backend copies every signup into Attio, so Attio is the place to read. Search `companies` by the company name or email domain. When two records match (one has a `bob_lead_id`, one was made from email), use the one with `bob_lead_id`. From it read:
   - `name`, and the company's web domain
   - the ID: `account_id`, or `bob_lead_id` (the `wl_...` waitlist ID) while `account_id` is empty
   - `current_arr` and `potential_arr`
   - the record link: `https://app.attio.com/bank-of-bots/company/<record_id>/overview`
2. **Find or create the Linear customer.** Search Linear customers by external ID first, then by name. If none exists, create one:
   - name: the company name from Attio, e.g. `Acme Roofing (example)`
   - domains: the company's web domain (never a personal one like gmail.com)
   - external ID: the full ID
   - revenue: `current_arr` when it is above 0. Otherwise leave it empty and don't guess.
   If the customer exists and Attio's `current_arr` is different, update the revenue.
3. **Write the customer line** as the first line under the area in the description:
   `**Customer:** Acme Roofing (example) · wl_xxxxxxxx-... · [Attio](<record link>) · ARR: $X` (or `ARR: empty in Attio`)
4. **Attach the request** after the issue is created (step 7): a customer need on the issue, with a one-line body naming the company and its short ID, and `source` = the Attio record link. Mark it important (priority 1) when the customer is blocked, at churn risk or part of a deal. Don't pass a `source` URL that is already a link on the issue: Linear refuses it.
5. **When you can't find them**: if Attio isn't connected or has no match, use the company name from the source and any ID the person gave you, and say in one line that the Attio link and ARR are missing.

**One request, many customers.** A feature request is one issue no matter how many customers ask. When a new customer asks for something that already has an issue, don't create a new one: add them as one more customer need on the existing issue. Several requests from the same customer go on their one customer record; never create a second customer for the same ID. That's how Linear ranks requests by how many customers want them and the revenue behind them.

In the preview, show: `Customer: Acme Roofing (example) · wl_xxxxxxxx · Attio linked · ARR: empty in Attio`.

### 5. Check for duplicates

Search existing issues with two or three short queries built from the key nouns (feature, area, error text). Include recently closed ones.

- **Clear duplicate**: don't create. Show the existing issue, and offer to add the new context as a comment on it instead. If a customer is behind the new ask, attach them to the existing issue as a customer need: that is how the issue gains weight.
- **Close but different**: create, and add a "related to" relation.

### 6. Ask only what you can't infer

Ask at most three short questions, all in one message, and only for things that would change what gets built or how urgent it is. Typical gaps:

- Bug with no way to reproduce: "What did you click, and what did you expect to see?"
- Customer impact unclear: "Is a customer blocked, or is it annoying? Which account ID?"
- Feature with no outcome: "What should the user be able to do when this is done?"

If the person says "just file it", fill gaps with clearly marked assumptions ("Assumption: affects all Books users") and move on.

### 7. Preview, then create

Show a compact preview before writing anything:

```
RND · Triage · High · 3 pts
Bank sync fails for Chase accounts after re-auth
Bug · Customer-facing · BOB Books: launch and retention › (no milestone)
Customer: Acme Roofing (example) · wl_xxxxxxxx · Attio linked · ARR: empty in Attio
Related: RND-112 · Source: Slack thread
Redacted: 1 contact email
```

followed by the full description. Ask "Create it?" If the person already said to go ahead without a preview ("just create it"), skip the question but still show what you created.

**Batch mode**: show a table (title, team, type, priority, points, project) and create all of them after one yes. Create parents before sub-issues.

On yes, create the issue with every field set in one call where the connector allows it, then add links and relations, then the customer and their request (step 4). Reply with the issue ID and URL, and a single line for anything the person still has to do by hand (attach the screenshot, tell Jason for an Urgent).

## Description templates

Use the template for the type. Keep each section short and drop any section that would be empty. Write for an engineer who wasn't in the conversation.

### Bug

```markdown
## What happens
One or two sentences.

## Steps to reproduce
1. …
2. …

## Expected vs actual
**Expected:** …
**Actual:** …

## Impact
Who is affected, how many, whether money or data is at risk, account ID if known.

## Evidence
Error text, logs (redacted), screenshot description, links.

## Done when
- [ ] The steps above no longer reproduce it
- [ ] A test covers this case
- [ ] Verified on real customer data (Customer-facing / Money & data only)
```

### Feature or Improvement

```markdown
## Problem
What the user can't do today, and why it matters now. Tie it to the bet's metric if it belongs to one.

## Who it's for
The user or team, and how often they hit this.

## Outcome
What the user can do when this ships. Describe the result, not the implementation.

## Done when
- [ ] Testable criterion
- [ ] Testable criterion

## Out of scope
What this issue deliberately doesn't cover.

## Open questions
Anything that still needs a decision, and who decides it.
```

### Tech debt

```markdown
## Current pain
What slows us down or breaks today.

## Risk if we leave it
What gets worse, and when.

## Proposed change
The smallest change that removes the pain.

## Done when
- [ ] …
```

### OPS task

```markdown
## Task
What needs doing.

## Why
What it unblocks (a bet, a deal, a compliance deadline).

## Done when
- [ ] …

## Blocker or due date
Only if real.
```

### Context for the orchestrator (RnD, optional)

When you know it, add this last section so an orchestrator agent can start straight away. Never guess file paths.

```markdown
## Context for the orchestrator
- Area of the code or service, if known
- Constraints: e.g. no schema changes, feature-flag it, keep the API stable
- Related PRs or issues
```

## Rules you don't break

- Never put private data in Linear (step 2).
- Never invent facts. Unknowns become questions or marked assumptions.
- Never set labels and priority on someone else's existing issue without being asked. Suggest in a comment instead.
- One issue = one outcome one person can own. Split anything bigger.
- An Urgent issue means money stopped, data exposed or onboarding blocked. Tell the person to message Jason the same day.
