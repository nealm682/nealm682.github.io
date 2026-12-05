---
type: anti-pattern
strength: moderate
sources: [2026-08-03-hn-internal-wikis-broken]
corroboration: 1 handle stating it directly, 2 describing the same behaviour
created: 2026-08-03
updated: 2026-08-03
tags: [incentives, adoption, contractors, open-problem]
---

# Assuming people want to share what they know

The sharpest challenge to the whole thesis, and it arrived from someone who had no idea they were
attacking it.

## Evidence

`Rastonbury`, in [[raw/clippings/2026-08-03-hn-internal-wikis-broken]]:

> "forcing tribal knowledge to be written documented is the issue. LLMs won't help here because a
> contractor or first line employee has conflicted incentives whether to document their tribal
> knowledge which loses them value"

`al_borland` describes the same behaviour from the other side:

> "Those who are most qualified to write it, are usually the ones least likely to care about, because
> they don't need it."

And the failure of the obvious fix:

> "I was told by management they'd bake it into reviews to help drive adoption, but I don't think they
> actually did."

## Why this bites harder in my case than in theirs

My whole design assumes the friction is *effort*. Remove the cost of writing it down — make the
deposit a byproduct — and capture follows. That's the argument the business page makes.

`Rastonbury`'s point is that for some people the friction isn't effort at all. **It's that their
knowledge is their leverage.** A salaried engineer who documents a system loses nothing. A 1099
producer whose judgment is the reason they out-earn the desk next to them is being asked to pool
their advantage with people who compete for the same listings.

Making it effortless does not touch that. It may make it worse, because the excuse of "no time"
disappears and the real reason becomes visible.

## What this does and doesn't invalidate

**Doesn't:** compliance rules, process, forms, vendor knowledge, house standards. Nobody's edge is the
disclosure deadline. That's the majority of the firm layer and it's uncontested.

**Does:** the assumption that a top producer will contribute what actually makes them a top producer.
The deposit loop will capture procedural knowledge readily and competitive judgment reluctantly, and
I have been describing both as if they were the same thing.

## Implications for my design

**Stop implying the layer captures the top producer's edge.** It captures what the firm needs to run
consistently. That's still worth paying for, and it's an honest claim rather than one that collapses
in month four when the best agent has contributed nothing.

**The personal layer becomes a feature, not just a privacy control.** If a producer's own overlay
makes *them* better and stays theirs, contributing to the firm layer stops being a pure donation.
Worth saying out loud when selling to producers rather than to principals.

**And watch who contributes.** If proposals come only from admin and newer agents while the top
producers stay silent, that isn't an adoption problem to be fixed with better tooling — it's this,
and no amount of friction removal will touch it.

Related: [[wiki/concepts/deterministic-vs-advisory]], [[wiki/patterns/local-overlay-with-promotion]].
