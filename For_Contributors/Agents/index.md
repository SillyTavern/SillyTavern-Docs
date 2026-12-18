---
order: 10
icon: dependabot
label: Working with AI Agents
expanded: false
templating: false
route: /for-contributors/agents/
---

# Working with AI Agents

Coding agents such as Claude Code, Codex or GitHub Copilot can write scripts, build extensions and fix bugs in SillyTavern. They work much better when they know how SillyTavern works, and when you know what to check. This section helps with both.

You do not need an agent for anything here, and you do not need to be a programmer to use one.

## What do you want to make?

Start with the smallest thing that solves your problem. Agents like to build big things when a small one is enough.

| You want to | Make this | Guide |
| --- | --- | --- |
| Automate clicks, add buttons, build a small game or tool in the chat | A script in a Quick Reply | [Scripts, World Info and characters](content.md) |
| Add instructions or facts to the prompt, but only when they are needed | World Info entries | [Scripts, World Info and characters](content.md) |
| Add an interface, store data, react to messages, change the prompt with code | A UI extension | [Build an extension](extensions.md) |
| Connect an API service | Often nothing. Try **Custom (OpenAI-compatible)** first | [Integrating an External Provider](../Provider-Integrations.md) |
| Fix a bug or improve SillyTavern for everyone | A pull request | [Contribute to SillyTavern](contributing.md) |

## The guides for agents

SillyTavern 1.20.0 and newer come with guides written for agents. They are part of the repository, so they always match the version you have.

- [`AGENTS.md`](https://github.com/SillyTavern/SillyTavern/blob/release/AGENTS.md) is the start. It has the rules that apply everywhere, and links to the rest.
- The frontend, the backend and the extensions folder have their own `AGENTS.md`.
- **Skills** are instructions for one kind of task. They are in the `.agents/skills` folder: extensions, generation and API connections, STscript, macros, World Info, tests, and documentation.

Many tools read `AGENTS.md` on their own when you start them in the SillyTavern folder, such as current versions of Claude Code and Codex. This depends on the tool, its version and your settings. Ask the agent which guides it has read. If `AGENTS.md` is missing, begin with this:

```text
Read AGENTS.md first. Then open the guides it links for this task, before you change anything.
```

Does your tool only have a chat window, and no access to files? Give it the text of the guide that fits. Every page of this documentation is also available as plain Markdown in the [docs repository](https://github.com/SillyTavern/SillyTavern-Docs).

## Keep your data safe

An agent can read, change and delete every file it has access to. What it reads is usually sent to the company that runs the model.

!!!warning Your SillyTavern folder is private
The `data` folder has your chats, your characters, and your API keys in `secrets.json`. If you are not sure what an agent will do, give it a separate copy of SillyTavern. It starts with empty data.
!!!

### Use a separate copy

This is the best choice for most work, and always for changes to SillyTavern itself. Set it up once:

```sh
git clone -b release https://github.com/SillyTavern/SillyTavern SillyTavern-dev
cd SillyTavern-dev
npm ci
node server.js --port 8011
```

It opens at `http://127.0.0.1:8011`, next to your normal SillyTavern. To change SillyTavern itself, use `-b staging` instead of `-b release`.

- Only copy characters and chats into it that you do not mind sharing with the agent.
- Type API keys into SillyTavern yourself. Never paste them into the chat with the agent.
- Read a command before you allow it, above all when it deletes something or touches a folder outside the copy.

### Use your real data

Some extensions are easier to build with the chats, characters and lorebooks you really use. You can do that, if you know what it means: the agent, and the company behind it, can see what it reads.

1. **Make a backup first.** Open the user settings, select **Account**, then **Download Backup**.
2. **Let the agent work in the separate copy, and try the result yourself.** Install the extension in your own SillyTavern, use it with your real chats, and tell the agent what you see. This way the agent does not need your data.
3. **If it has to see real data**, copy the one chat or book it needs into a new folder. Do not use the folder of the extension: files in there are easily published with it. Delete the copy afterwards.
4. **Check what the agent may read.** Opening only one folder is not a lock. Many agents can still read other folders on your computer, unless you forbid it in their settings.
5. Never give it `secrets.json`, and never let it run automated tests on your real data. They create and delete things.

## Work in small steps

1. **Say what you want to reach**, not how to code it. Describe what you click and what should happen then.
2. **Ask for a plan first.** Ask which existing feature comes closest. Often half of it is there already.
3. **Build one small part**, try it in SillyTavern, then go on.
4. **Tell it what you see.** Copy the error from the browser console (press F12) instead of writing "it does not work".
5. **Start a new session** when it goes in circles. Give it the goal and what you have learned.

An agent sounds just as sure when it is wrong. "Done and tested" can mean that it only read the code. Ask what exactly it ran, and try it yourself.
