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

1. Make a [separate copy of SillyTavern](index.md#keep-your-data-safe), so that the agent never sees your real data.
2. Create the folder of your extension in `public/scripts/extensions/third-party/`, for example `third-party/My-Extension`. Make it its own Git repository with `git init`.
3. Start the agent in the **main folder of the copy**, not in the folder of the extension. Only then does it find the guides, and the code it has to work with.

Git ignores the `third-party` folder, so your extension does not get mixed up with SillyTavern.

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

Do not change any file outside of the extension folder.
```

The last line matters. A change to SillyTavern itself is gone with the next update. If an event or a function is missing, [propose it](contributing.md). Small additions like that are welcome.

## What agents often get wrong

| Problem | Ask for this |
| --- | --- |
| It replaces functions of SillyTavern or the browser, such as `fetch` | Use events and `SillyTavern.getContext()` |
| It watches the page to guess what is going on | Use an event |
| It only works with one API | Use `generateRaw()` or `generateQuietPrompt()`, and test a Chat Completion and a Text Completion connection |
| It saves a lot of data in the extension settings | Use files. Settings are loaded and saved as a whole, again and again |
| It saves an API key in the extension settings | Never do this. Every extension can read them |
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
  of a separate SillyTavern copy. Never use someone's real data.
- Read `AGENTS.md` and `.agents/skills/st-writing-extensions/SKILL.md` of SillyTavern first.
- Do not change SillyTavern files.
- Settings are in `extensionSettings.my_extension`. Old settings have to keep working.
- Test with: <the steps that show it works>
```

## Share it

Anyone can install your extension with the link to its repository. Say in the README what it does, which data it sends where, and what it costs, if anything.

When it is finished and useful for others, you can suggest it for the list inside SillyTavern. See [Extension submissions](../Writing-Extensions.md#extension-submissions).
