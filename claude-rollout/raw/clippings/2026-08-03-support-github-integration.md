---
type: source
title: "Use the GitHub integration"
venue: Claude Help Center (support.claude.com)
url: https://support.claude.com/en/articles/10167454-use-the-github-integration
article_dated: "updated over 3 weeks ago (as at 2026-08-03)"
retrieved: 2026-08-03
retrieved_by: agent web fetch, then supplied in full by Neal
authority: first-party product documentation
---

# Snapshot — key passages

**Emphasis inside quoted material below is the source's own.** Nothing has been emphasised by me.

## What it is for

> "Connect your GitHub repositories directly to Claude to provide comprehensive context for your
> software development tasks."

Filed by Anthropic under **Connectors → Pre-Built Connectors**.

## The decisive limit

From the FAQ, "What information is retrieved from GitHub?":

> "Only files (names and contents) in a repo on a specific branch are synced. We do not retrieve
> commit history, PRs, or other metadata."

## Authentication is per user

> "Note: If you're currently unauthenticated with GitHub, you'll be redirected to GitHub to
> authenticate before you can use this integration."

For private repositories:

> "If Claude cannot access a repository after you enter a valid URL, it most likely means you're
> attempting to connect Claude to a private repository: Follow the link to our GitHub App, where you
> can grant access to repos if you're a GitHub administrator, or send a request to your GitHub
> organization's administrators."

## Sync is manual

> "You can click 'Sync now' to fetch the latest changes from your repository. This will update all
> previously selected files and folders."

And under best practices:

> "Regular updates: Remember to refresh your project's GitHub sync periodically to ensure Claude is
> working with the most up-to-date version of your codebase"

## Where it appears

Two flows are documented — **Chats** ("+" → "Add from GitHub") and **Projects** ("+" in the project
knowledge section → "GitHub"). Cowork is not mentioned in this article.

## SSO and Enterprise Managed Users

> "If your GitHub connection shows as connected but private repositories from a specific organization
> don't appear, that organization may require single sign-on (SSO). When SSO is required, each user
> must separately authorize the Claude app for that organization."

> "Important: Disconnecting and reconnecting GitHub in your Claude settings won't fix this."

> "If your organization uses GitHub Enterprise Cloud with Enterprise Managed Users (EMU), the Claude
> app must also be approved at the enterprise level."

## Loss of access

> "If you lose access to a repository, you won't be able to view its contents in projects where it was
> previously added. The repository preview will be removed, though the conversation history will be
> maintained."
