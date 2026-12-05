# Log

## [2026-08-03] ingest | r/ClaudeCode — "How are you actually using Claude Code as a team?"

Source supplied by Neal as a print-to-PDF; reddit.com is not agent-fetchable and no workaround was
attempted. Extracted with `pdfplumber`, both artifacts stored in `raw/clippings/` with hashes.

Pages created: 15 (schema, overview, index, review-queue, log, 6 patterns, 2 anti-patterns,
3 concepts, 3 open questions). Pages updated: 0 — first ingest.

**Key additions.** Six independent handles point at a private plugin marketplace as the distribution
mechanism, which partially answers a question I had marked blocking. Two independent corroborations
of my own design arrived unprompted: the deterministic-versus-advisory distinction
(`Such_Independent_234`, phrased better than mine) and the personal-layer-with-promotion structure
(`HaagNDaazer`).

**Two things got worse, not better.** `mbcoalson` reports hooks not working in Cowork — single
source, four months old, and exactly the failure I had flagged as the largest risk. And
`Substantial_Doubt139` names a gap I had not considered: knowledge layers record current truth but
not supersession or dependency, reportedly biting around month three.

**Notable absence.** Nobody in the thread reports a *completed* non-developer rollout. Several want
one. Two people asked how to handle non-code files and neither got an answer.

Five items routed to `review-queue.md`. None applied.

## [2026-08-03] note | web search attempted, not ingested

Searched for enterprise rollout guidance alongside the Reddit source. Results were dominated by
SEO/content-marketing pages making specific unattributed claims (line-count caps for CLAUDE.md,
30/60/90-day plans, adoption statistics). No page was snapshotted, so under rule 1 none of it is
citable and none of it entered the wiki. Recorded here so the gap is deliberate rather than an
oversight — and so I don't re-run the same search expecting better.

## [2026-08-03] ingest | Claude Help Center — plugins, and org plugin marketplaces

Two first-party articles fetched and snapshotted after Neal asked whether Claude Code would be needed
for non-developers, given the Reddit claim that Cowork lacks hooks.

**The premise was false, and the wiki caught it.** Documentation dated 2026-05-29 states hooks and
sub-agents run *only* in Cowork and are greyed out in chat. The practitioner comment was roughly four
months old and inverted. `hooks-in-cowork` rewritten; the superseded claim moved to `## History` per
rule 3 rather than deleted, because a single dated comment nearly redirected an architecture.

**Second question answered better than hoped.** `team-plan-mechanics` was `unverified` and is now
fully documented — promoted from open-question to pattern. Org marketplaces sync from a private
GitHub repo on PR merge, `Required` plugins cannot be uninstalled, and members cannot edit
org-managed plugins. Three things I had designed by hand are platform behaviour.

Pages created: 2 sources. Pages updated: 4 (hooks-in-cowork, team-plan-mechanics, index, overview).
Review queue: 1 item downgraded, 2 added.

**Standing caveat carried forward.** Hooks existing is not hooks *blocking*. The offering may not
describe compliance as guaranteed until a blocking hook is demonstrated end to end.

## [2026-08-03] define | harness

Added [[wiki/concepts/harness]] after Neal asked whether "harness" meant Claude Code or Codex — a
sign the term was doing work in my writing without being pinned down anywhere.

**The finding worth keeping:** the word appears **zero times** across all three snapshots — 25
practitioners and two documentation pages. The concept is everywhere; the label is mine. Others reach
for "scaffolding", or describe it functionally (`Such_Independent_234`: "Constrain agents through
tools, environment, and code organization"), or just name the product. Distinctive vocabulary I own,
and vocabulary that buys no recognition — both are true and the page says so.

Also resolved, retroactively: **"Cowork or Claude Code?" was the wrong question.** Both are harnesses
and both score high on every capability row. The real variable is who is sitting there. Chat is the
surface that actually fails, because it cannot enforce anything.

Schema updated: added a `definitional` strength grade for pages that define a term rather than report
a finding. Factual claims inside such a page still carry their own citations.

Pages created: 1. Pages updated: 2 (CLAUDE.md, index.md).

## [2026-08-03] ingest | Claude Help Center — the GitHub integration

Snapshotted after Neal supplied the article in full. **Recording a lapse of my own:** I had quoted
this article in conversation earlier without snapshotting it, which under rule 1 makes it uncitable.
Fixed. Worth noticing that the discipline slipped exactly when the answer was convenient.

New page: [[wiki/concepts/github-connector-limits]]. The connector is read-only, per-user
authenticated and manually synced. Each property independently rules it out of the distribution
architecture, and together they settle a question I spent real time on — it cannot be the producer
write path, because the capability does not exist.

**One door it does open:** curators. They already have GitHub accounts, and connecting the repo to a
Project gives their agent full context while drafting. Free capability for the three to five people
who benefit.

**Two details new to the wiki**, both discovery items rather than surprises: SSO organisations require
each user to separately authorize the Claude app — and reconnecting does not fix it — and GitHub
Enterprise Managed Users need enterprise-level approval.

Pages created: 1 source, 1 concept. Pages updated: 2 (index, log).

## [2026-08-03] ingest | Ask HN — "Is every company's internal wiki just broken by default?"

47 comments, ~25 practitioners, fetched and snapshotted. Same character as the Reddit source but about
wikis rather than agents, which makes it a check on the *premise* rather than the mechanism.

**Confirms, from people with no exposure to my framing:** the incentive inversion (`al_borland` —
"those who are most qualified to write it are usually the ones least likely to care, because they
don't need it"), that mandates don't work, that stale docs are worse than none, and that ownership
decides everything (`toast0` — "what is everyone's responsibility is no one's responsibility").

**One finding that challenges the thesis**, and it's the most valuable thing in the source.
`Rastonbury`: contractors and front-line staff have *conflicted incentives* about documenting tribal
knowledge, because it loses them value. My design assumes the friction is effort. For a 1099 producer
whose judgment is their edge, removing the effort doesn't touch the real reason — and may expose it.
Written up as [[wiki/anti-patterns/tribal-knowledge-is-leverage]].

**One I'm deliberately not acting on yet:** several report *retrieval*, not writing, as the actual
bottleneck. That's real at 10,000 engineers and tens of thousands of pages. At 40 pages it isn't —
and an agent reading the whole layer is itself the answer to the search problem that killed their
Confluence. Revisit when the corpus grows.

**And a warning worth carrying:** `nlpnerd` — knowledge management is a popular LLM proof-of-concept
"and ironically also why POCs don't progress into something more permanent."

Pages created: 1 source, 1 anti-pattern. Pages updated: 2.

## [2026-08-03] decide | simplified to two groups

Neal's call, and it follows directly from [[wiki/anti-patterns/tribal-knowledge-is-leverage]]:
**only a recruited handful curate.** Written up as [[wiki/concepts/overhead-vs-advantage]].

The consequence is the largest simplification in the whole design so far. **The orchestration service
is out of the plan.** It existed so sixty people could propose without GitHub accounts — but only
five to eight people author, they are staff rather than contractors, and they can simply have
accounts. Everything downstream of that went with it: per-user identity, OAuth, the hosted deployment,
the template-per-client question, section-scoped proposals.

What remains: a repo a small team maintains, published as a Required plugin everyone reads, plus a
dumb report channel for the sixty.

Also folded in from an external spec review: stable page IDs that survive renames, an explicit
authority precedence order, and a `retired/` folder for superseded pages. Rejected from the same
review: a search tool, identity-provider integration, thirteen frontmatter fields, twelve validation
checks, nine success measures, and moving the knowledge out of the plugin into gateway-only retrieval.

Plan doc rewritten and got shorter.
