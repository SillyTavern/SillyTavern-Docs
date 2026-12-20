---
order: 20
icon: plug
label: Build an extension
templating: false
route: /for-contributors/agents/extensions/
---

# Build an Extension with an Agent

Extensions are a good place to work with an agent. You decide what it does and how, and nobody has to review it before you can use it. The full reference is [UI Extensions](../Writing-Extensions.md).

## Set it up

1. Make a [separate copy of SillyTavern](index.md#use-a-separate-copy), so that the agent does not see your real data.
2. Create the folder of your extension in `public/scripts/extensions/third-party/`, for example `third-party/My-Extension`. Make it its own Git repository with `git init`.
3. Start the agent in the **main folder of the copy**, not in the folder of the extension. Only then does it find the guides, and the code it has to work with.

Git ignores the `third-party` folder, so your extension does not get mixed up with SillyTavern.

Does your extension need long chats or big lorebooks to be useful? You can also [develop it with your real data](index.md#use-your-real-data). A good way is to build it in the copy, and then install it in your own SillyTavern to try it.

## Start with a plan

```text
I want to build a SillyTavern extension in public/scripts/extensions/third-party/My-Extension.

Read AGENTS.md and the st-writing-extensions skill first.

The extension should: <what you see, what you click, what happens>

Before you write code, tell me:
- which parts SillyTavern can do already
- which events and context functions you will use
- where the data is stored
- what the smallest useful first version is
- whether something is missing in SillyTavern itself

Keep the extension in its own folder. If SillyTavern is missing an event or a function,
do not work around it. Tell me, and we decide together.
```

## When SillyTavern is missing something

Sometimes there is no event for what you need, a function is not available to extensions, or a text cannot be translated. Agents then like to build a workaround. It works today, and breaks with an update or with another extension.

**Help to add the missing part instead.** We are happy about small changes like these:

- a new event, or more information in an existing one
- a function or a hook that extensions can use
- a missing translation
- a fix for a bug that your extension ran into

Your agent can prepare the change in your fork of SillyTavern, apart from your extension. Read it, try it, and make sure you can explain it. Then open the pull request. [Contribute to SillyTavern](contributing.md) shows how.

Do not only change the files in your own copy. The change is gone with the next update, and nobody who installs your extension has it.

## What agents often get wrong

| Problem | Ask for this |
| --- | --- |
| It replaces functions of SillyTavern or the browser, such as `fetch` | Use events and `SillyTavern.getContext()` |
| It watches the page to guess what is going on | Use an event |
| It only works with one API | Use `generateRaw()` or `generateQuietPrompt()`, and test a Chat Completion and a Text Completion connection |
| It saves a lot of data in the extension settings | Use files. Settings are loaded and saved as a whole, again and again |
| It saves an API key in the extension settings | Never do this. Every extension can read them. Use [`providerRequests`](../Provider-Integrations.md#call-the-api), or ask for the key in each session and do not save it |
| It forgets group chats, swipes, or changing the chat | Test each of them |
| It puts text from a character or a model into the page as HTML | Escape or sanitize it first |

## Test it yourself

- [ ] Reload the page. The browser console shows no new errors.
- [ ] Turn the extension off and on again.
- [ ] Switch between characters, and open a group.
- [ ] Swipe, edit and delete a message while it is active.
- [ ] Use it in a long chat, and on a phone if it has an interface.
- [ ] Install it in another copy with the link to its repository. Files you forgot to commit show up here.

## Guides for your own repository

If other people will work on your extension, add an `AGENTS.md` to its repository. Keep it short:

```md
# My Extension

A UI extension for SillyTavern. It <what it does>.

- To work on it, put this repository into `public/scripts/extensions/third-party/`
  of a separate SillyTavern copy. Use real data only if the person says so.
- Read `AGENTS.md` and `.agents/skills/st-writing-extensions/SKILL.md` of SillyTavern first.
- Missing an event or a function in SillyTavern? Do not work around it. Suggest a small
  change for SillyTavern, and prepare it only if the person agrees.
- Settings are in `extensionSettings.my_extension`. Old settings have to keep working.
- Test with: <the steps that show it works>
```

## Share it

Anyone can install your extension with the link to its repository. Say in the README what it does, which data it sends where, and what it costs, if anything.

When it is finished and useful for others, you can suggest it for the list inside SillyTavern. See [Extension submissions](../Writing-Extensions.md#extension-submissions).
