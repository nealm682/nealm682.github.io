---
type: source
title: "Ask HN: Is every company's internal wiki just broken by default?"
venue: Hacker News (news.ycombinator.com/item?id=44507780)
url: https://news.ycombinator.com/item?id=44507780
posted: 2025-07-09
retrieved: 2026-08-03
retrieved_by: agent web fetch
participants: ~25 handles, 47 comments
---

# Snapshot — key passages

Emphasis is never added inside quoted material in this file.

## The question

> "I feel like I spend hours each week sifting through Confluence, I know there's valuable stuff in
> there, but the search is impressively useless, and the people who actually know how anything works
> are either impossible to reach or long-gone contractors."

## Ownership

`toast0`:

> "What is everyone's responsibility is no one's responsibility."

> "The places with good documentation have someone (or maybe a team) with responsibility for
> documenation. It could be a developer, it's better IMHO if it's a technical writer. They don't need
> to write all the docs, but they're in charge of editing and organization, and checking to make sure
> docs are current and assigning people to update them"

> "If your org lacks a documentarian, you'll get chaos documentation, which tends towards poor
> documentation; this is a choice."

`koliber` disagrees in part:

> "On teams that I run there are many things that are everyone's responsibility."

## The incentive problem

`al_borland`:

> "The big issue, regardless of the platform, has been getting people to care about documentation.
> Those who are most qualified to write it, are usually the ones least likely to care about, because
> they don't need it."

> "I tried putting something together to formalize the process of reviews and got nothing but lazy
> rubber stamps, even from people who typically did excellent work."

On mandates:

> "I was told by management they'd bake it into reviews to help drive adoption, but I don't think they
> actually did."

`Rastonbury`, on why writing tribal knowledge down is resisted:

> "forcing tribal knowledge to be written documented is the issue. LLMs won't help here because a
> contractor or first line employee has conflicted incentives whether to document their tribal
> knowledge which loses them value"

## Decay

`freedomben`:

> "documentation getting out of date is also a huge problem. Out-of-date documentation can be worse
> than no documentation at all when it is actively wrong."

## Retrieval is the bottleneck people actually report

`NanaAmun`:

> "If I can't find 90% of the docs, chances are most other people can't either, therefore no ones
> maintaining them."

`koliber`:

> "The main problem is not a lack of documentation, but being able to find it. Search is woeful in all
> the documentation systems I've used."

> "By default, people tend to throw documentation into a hierarchy. While that works for many things,
> it creates a structure that ultimately makes it hard to find things. Most documentation is related
> to a few different areas or domains, and with a hierarchy, you can only put it into a single
> \"folder.\""

> "Any time you add a piece of documentation, you should link to it from at least two different places."

## Docs beside the work

`perrygeo`:

> "I always recommend moving the docs as close to the development work as possible - ie docs get
> checked into git alongside the code and make sure tests fail if anything changes."

`dhussoe`:

> "I find wikis to always rot. In-code class/function/library documentation and --help for CLI tools
> are more likely to be updated when anything changes."

## The one that worked

`red-iron-pine`, on the only non-broken wiki they'd seen:

> "literally every manager had \"documentation accuracy\" as a metric for their domain and they were
> generally good about things like \"did you check the wiki?\" when asked questions -- which usually led
> to a \"okay, once you find it, add it\""

## A warning about this exact category of project

`nlpnerd`:

> "This is why knowledge management is such a popular use for POCs involving LLMs, and ironically also
> why POCs don't progress into something more permanent"
