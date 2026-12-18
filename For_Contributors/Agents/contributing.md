---
order: 10
icon: git-pull-request
label: Contribute to SillyTavern
templating: false
route: /for-contributors/agents/contributing/
---

# Contribute to SillyTavern with an Agent

You may use AI tools for your contribution. What counts is the result, and that **you** understand it. You are responsible for the code, no matter who wrote it.

The rules for all contributions are in [CONTRIBUTING.md](https://github.com/SillyTavern/SillyTavern/blob/release/CONTRIBUTING.md). Agents get theirs from [AGENTS.md](https://github.com/SillyTavern/SillyTavern/blob/release/AGENTS.md). This page is about your part.

## Is it a good idea for a pull request?

Agents write code quickly, for ideas that nobody will merge too. Check this first:

- **Bug fixes** are always welcome. So are updates for what SillyTavern already supports.
- **Small additions for extensions** are very welcome too: a missing event, a hook, a function in the context, or a translation.
- **A new API provider** almost never becomes part of SillyTavern. Use **Custom (OpenAI-compatible)**, or write a [provider extension](../Provider-Integrations.md).
- **Big features, changes to macros, and new dependencies** need an issue first, so that we can agree on the idea.
- **A feature that only some people want** is often better as an [extension](extensions.md).

[Stop and talk first](https://github.com/SillyTavern/SillyTavern/blob/release/AGENTS.md#stop-and-talk-first) has the whole list. A good issue is worth more than a pull request that has to be closed.

## Work on it

1. Fork SillyTavern, clone your fork into a [separate folder](index.md#use-a-separate-copy), and start a new branch from `staging`.
2. Let the agent find the cause before it fixes anything:

   ```text
   Read AGENTS.md and the guides it links for this area.

   The bug: <what you did, what you expected, what happened instead>

   Find the cause and show me the place in the code. Do not change anything yet.
   Then tell me where else the same problem can happen.
   ```

3. Agree on the smallest change that solves it.
4. Try it in a running SillyTavern. Passing tests do not show that a button works.

## Keep it small

One pull request does one thing. The soft limit is **200 changed lines of code**. Only code that runs in SillyTavern and has to be maintained counts. Tests, documentation, translations, and npm or build files do not.

Agents like to clean up other code on the way, or to add options nobody asked for. Have that removed. If the change is still too big, ask for a plan to split it, where every part works on its own.

## Before you open it

**You open the pull request, not the agent on its own.** It can prepare everything, and it can open the pull request for you after you have read the result and said yes. It should never do that in the background.

Read the whole diff yourself. For each part, ask: do I know why this is here? If not, ask the agent, or take it out.

- [ ] The pull request goes to `staging`.
- [ ] There are no changes that do not belong to it.
- [ ] I have tried it myself.
- [ ] The description is short and in my own words: why, what changed, how to test it.
- [ ] It says honestly what I did not test.

Long texts written by an AI make a review slower. Three honest sentences are better than three pages.

## When you get a review

Read the comments yourself, and answer them yourself. An agent can help you to understand a comment, or to make the change. Do not let it write the conversation with the maintainers.

Comments from review bots can be wrong. Check them before you change something.
