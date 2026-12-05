---
type: concept
strength: strong
sources: [2026-08-03-support-github-integration]
created: 2026-08-03
updated: 2026-08-03
tags: [github, connectors, capability-boundary]
---

# What the GitHub connector can and cannot do

A first-party connector exists. It is **read-only**, **per-user authenticated**, and **manually
synced** — three properties that between them rule it out as either half of the distribution
architecture, and make it genuinely useful for one specific person.

## Evidence

The decisive line, from [[raw/clippings/2026-08-03-support-github-integration]]:

> "Only files (names and contents) in a repo on a specific branch are synced. We do not retrieve
> commit history, PRs, or other metadata."

Authentication:

> "Note: If you're currently unauthenticated with GitHub, you'll be redirected to GitHub to
> authenticate before you can use this integration."

Sync:

> "You can click 'Sync now' to fetch the latest changes from your repository."

## Three closed doors

**It cannot be the write path.** No commits, no PRs, no issues. A producer proposing a change through
this connector is not possible — the capability isn't there. This settles a question I spent real time
on.

**It cannot be the read path at scale.** Every producer would need a GitHub account, would have to
authenticate, and private repos additionally need the Claude GitHub App granted access by an admin.
Sixty realtors through that flow is the exact onboarding the architecture exists to avoid.

**And manual sync kills the best property.** "Merge is the release" only holds if publication is
automatic. A connector where somebody must press *Sync now* on each machine is not a distribution
mechanism, it's a manual refresh.

## One door genuinely open

**Curators.** A curator working on proposals wants their agent to have the whole repo as context while
they draft. Connecting it to a Project does exactly that, and curators are the small group who already
have GitHub accounts. Free capability for the three to five people who benefit.

The same applies to me during a build — it's the fastest way to give an agent the repo without cloning.

## Two operational details worth carrying into a proposal

**SSO organisations need per-user authorization**, separately from connecting GitHub at all, and
reconnecting does not fix it:

> "Important: Disconnecting and reconnecting GitHub in your Claude settings won't fix this."

**Enterprise Managed Users need enterprise-level approval** of the Claude app. Unlikely at a
brokerage; plausible at a larger professional-services firm, and a discovery item rather than a
surprise.

## Implications for my design

Confirms the split we landed on rather than changing it:

| Path | Mechanism | Why not this connector |
|---|---|---|
| Distribution | Org plugin marketplace | Manual sync, per-user auth |
| Producer submissions | Form, or the orchestration service | No write capability at all |
| Curator context | **This connector** | Nothing better, and they already have accounts |

Related: [[wiki/open-questions/team-plan-mechanics]], [[wiki/patterns/internal-plugin-marketplace]].
