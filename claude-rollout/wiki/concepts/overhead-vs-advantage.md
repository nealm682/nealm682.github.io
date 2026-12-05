---
type: concept
strength: moderate
sources: [2026-08-03-hn-internal-wikis-broken, 2026-08-03-reddit-claudecode-team-usage]
created: 2026-08-03
updated: 2026-08-03
tags: [incentives, roles, design-principle]
---

# Overhead knowledge and advantage knowledge

The rule that decides who contributes, and therefore who the whole system is designed around.

> **People whose knowledge is operational overhead want it written down.
> People whose knowledge is competitive advantage do not.**

## Why the split holds

A transaction coordinator answers the same question forty times a week. Writing it down **removes
work from their own desk** — their incentive is perfectly aligned with the firm's. Same for the
office manager's vendor list, the marketing lead's templates, the broker's policy.

A producer's judgment about how to win a listing is the reason they out-earn the desk next to them.
Pooling it funds a competitor who sits ten feet away. Making the writing effortless does not touch
that, because effort was never the obstacle.

## Evidence

`Rastonbury`, in [[raw/clippings/2026-08-03-hn-internal-wikis-broken]]:

> "forcing tribal knowledge to be written documented is the issue. LLMs won't help here because a
> contractor or first line employee has conflicted incentives whether to document their tribal
> knowledge which loses them value"

`al_borland`, from the other direction:

> "Those who are most qualified to write it, are usually the ones least likely to care about, because
> they don't need it."

`toast0`, on why a named role beats a general expectation:

> "The places with good documentation have someone (or maybe a team) with responsibility for
> documenation."

## The distinction that saves the deposit loop

Producers still give you one thing freely, and it's the most valuable input in the system:

| | Will they? | Why |
|---|---|---|
| **Report** — "that fee is wrong" | yes | costs nothing, fixes their own output |
| **Author** — "here's how I do this well" | no | that's the edge |

**Staff author. Everyone reports.**

## Implications for my design

**It collapses three groups into two.** Producers stop being proposers. The knowledge team authors;
everyone else reads and reports. That removed the orchestration service from the plan entirely — it
existed so sixty people could propose without GitHub accounts, and only eight people author.

**It narrows the sales claim, honestly.** The layer captures what the firm needs to run consistently.
It does not capture the top producer's edge, and I should stop implying it does — that claim collapses
in month four when the best agent has contributed nothing and the principal notices.

**And it gives a diagnostic.** If reports arrive only from admin and newer agents while top producers
stay silent, that is not an adoption problem to be fixed with better tooling. It is this, and no
amount of friction removal will move it.

Related: [[wiki/anti-patterns/tribal-knowledge-is-leverage]], [[wiki/patterns/local-overlay-with-promotion]].
