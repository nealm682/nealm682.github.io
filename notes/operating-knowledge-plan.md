# Operating Knowledge Layer — Plan

*Working plan, 2026-08-03. Written to be handed to another agent for review.*

---

## What we're building

A governed knowledge layer for a 20–100 person professional services firm — first case a 60-agent
real estate brokerage. The firm's operating knowledge (rules, standards, procedures, required forms)
becomes maintained markdown that every employee's AI reads automatically, a small recruited team
maintains, and management approves before anything becomes true.

**Capture may be automated. Acceptance stays governed.**

---

## Who does what

Two groups, not three.

| | Size | What they do | GitHub |
|---|---|---|---|
| **Knowledge team** | 5–8 | Author and approve. Recruited by the firm for this role. | yes |
| **Everyone else** | ~60 | Read. Report problems. | no |

The knowledge team is the transaction coordinator, office manager, marketing lead, designated broker
— **people whose knowledge is operational overhead rather than competitive advantage.** They want it
written down because it removes work from their own desk.

### Why producers don't author

A 1099 agent's judgment is why they out-earn the desk next to them. Asking them to pool it is asking
them to fund a competitor. Practitioners report this directly — it is an incentive problem, not a
friction problem, and making contribution effortless does not touch it.

**They will still report.** "That fee is wrong" costs them nothing and fixes their own output. So:

> **Staff author. Everyone reports.**

Design for reporting from 60 people and authoring from 8.

---

## The repository

One private repo on github.com, in the **client's** org. **Markdown and code only.**

```
firm-knowledge/
├── knowledge/
│   ├── policies/
│   ├── procedures/
│   ├── checklists/
│   ├── standards/
│   └── retired/          superseded pages, kept not deleted
├── plugins/
│   └── operations/       the Required plugin, built from knowledge/
├── .github/workflows/    validate + build
├── CODEOWNERS
└── marketplace.json
```

Binaries — PDFs, forms, decks — stay in the firm's existing file store (SharePoint, Drive). Each has
a knowledge page describing it, with `source_url` in frontmatter. **The agent reads the page; the
human clicks the link.**

### Page frontmatter

```yaml
id: AZ-TRANSACTION-007       # stable. never changes when titles or paths do.
title: Earnest Money Handling
type: policy
status: active
authority: broker-policy
effective_date: 2026-07-01
supersedes: []
source_url: https://firm.sharepoint.com/...
```

Skills reference the **ID**, not the path. Rename or move a file and nothing breaks.

### Authority precedence

When two pages conflict, higher wins:

> law / regulation → licensing or association rule → broker policy → operating procedure →
> checklist or template → informational guidance

---

## Distribution

Claude **Team or Enterprise** org plugin marketplace, synced from the private repo, auto-syncing on
PR merge to main. The operations plugin is set **Required** — auto-installed, cannot be uninstalled,
members cannot edit it.

Merge → build → sync → every employee has it next session. No install, no announcement.

---

## The four flows

**1 · Read.** An employee asks for work. Skills name the exact page IDs they need. Consequential
answers cite the page ID, authority level and effective date.

**2 · Report.** An employee hits something wrong. A `report-problem` skill drafts a clean,
scrubbed note and they send it — form, email, or a word to the coordinator. **No GitHub, no
account, no PR.**

**3 · Author.** A curator turns reports and their own knowledge into markdown, on a branch, in a
PR. They have a GitHub account because they're staff, not contractors.

**4 · Approve.** CODEOWNERS routes review by path — broker owns compliance, coordinator owns
process. Branch protection makes approval a mechanism rather than a promise.

---

## What we are explicitly not building

- **An orchestration service.** It existed to let 60 people propose without GitHub accounts. Only 8
  people author, and they can have accounts. Revisit only if report volume from the 60 makes manual
  transcription genuinely painful.
- **Search.** At 20–40 pages an agent reads them. Revisit when people report they can't find things.
- **A vector database.** Not before retrieval measurably fails.
- **Employee-authored executable skills.** A bad page gives bad advice; a bad skill *acts*. Deferred.
- **Auto-merge / triage.** Everything reviewed until a curator complains about typo PRs.
- **Identity provider integration.** Curators log into GitHub. That's it.

---

## Verified platform constraints

*Checked against first-party documentation, 2026-08-03. Please don't propose designs that contradict
these.*

- **Hooks run in Cowork, not in chat.** ("Hooks and sub-agents run only in Cowork, so they appear
  grayed out in chat.")
- **The GitHub connector is read-only.** "Only files (names and contents) in a repo on a specific
  branch are synced. We do not retrieve commit history, PRs, or other metadata." Its sync is manual
  and per-user authenticated. It cannot be a write path.
- **Org marketplaces require Team or Enterprise**, with Cowork *and* Skills both enabled. Plugins
  themselves work on all paid plans.
- Marketplace source repos must be **private/internal, on github.com**. No GitHub Enterprise Server.
- A sync **replaces all plugins** with the repo's current state; a failed sync can temporarily remove
  plugins and reset installation preferences.
- **Group-level plugin access is Enterprise only.** Team gets one setting for everyone.
- Plugin ZIP cap **50 MB**.
- Cowork connectors reach services **through Anthropic's cloud**, not the local network.

---

## Open questions

1. **Can a hook *block* an action, or only observe it?** Until proven, nothing is described as
   guaranteed compliance.
2. **Will the knowledge team actually be resourced?** 3–5 hrs/week, named primary *and* backup. If
   the firm won't name them, decline the engagement.
3. **How does a reporter learn their report landed?** Nothing currently tells them. People stop
   reporting into silence.
4. **What is the report channel?** Form, email, or verbal. Pick the dumbest one that works.

---

## Sequencing

1. **Interviews with the knowledge team.** 5–8 people. This is the expensive part and the real IP.
2. **Knowledge pages + operations plugin + skills.** Manual install to test. Proves the value.
3. **Marketplace distribution.** Team plan, Required install.
4. **Branch protection, CODEOWNERS, link checker.** Before anyone else has write access.
5. **Report channel** for the 60.
6. Everything in "not building" — only on evidence.

**Do not build 6 before 1–5 have run with real people.**
