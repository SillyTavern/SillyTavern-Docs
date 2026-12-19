---
order: 125
icon: tools
route: /usage/tools/
templating: false
---

# Tools

Tools let the model do things while it writes a reply: roll dice, search the web, read your notes, or ask you a question. Skills tell it how to do a certain task well. They come from:

* **Connections** to [MCP servers](/Usage/Tools/mcp.md). MCP is an open standard, so the servers that work with other AI apps also work here.
* [**Skills**](/Usage/Tools/skills.md) that you add: instructions with files and sometimes scripts.
* **Extensions** that bring their own tools, skills and connections. See [Function Calling](/For_Contributors/Function-Calling.md) if you want to write one.

All of them are in one list: click <i class="fa-solid fa-screwdriver-wrench"></i> **Tools** in the top bar.

![The Tools menu with two connections, a skill and the tools of extensions](/static/tools/menu.png)

The mark next to each name shows where it is from, like for slash commands and macros:

* <i class="fa-solid fa-user"></i> You added it.
* <i class="fa-solid fa-cubes"></i> It belongs to an extension, whose name is next to it. Built-in extensions are green, others are orange.
* The SillyTavern logo: it is a part of SillyTavern.

## Before you start

Tools need a Chat Completion API and a model that supports them. Then turn on **Use in replies** at the top of the Tools menu. This is the same setting as "Enable function calling" in the AI Response Configuration panel.

Below it you see how many tools every message carries, and about how many tokens they need.

### Your first tool

This takes about a minute and needs no account:

1. Open the Tools menu and turn on **Use in replies**.
2. Click **Add connection**, enter `https://mcp.deepwiki.com/mcp` as the **Address** and click **Connect**. DeepWiki answers questions about projects on GitHub.
3. Ask in a chat: *Use DeepWiki to find out how macros work in SillyTavern/SillyTavern.*
4. The message asks whether the tool may run. Click **Run once**.

The model reads the result and answers you. If it does not use the tool, see [If something does not work](#if-something-does-not-work).

## In the chat

Each tool call is one line in the message. Click it to see what the tool got and what it answered. Below the line you see what the tool made, like an image, a sound, a file to download, or a page you can use. If SillyTavern is closed while a tool runs, the chat still shows the call, marked as stopped.

![An opened tool call in a message, with what the tool got and what it answered](/static/tools/tool-call.png)

* If a tool asks first, the question is in the message. Pick **Run once**, **Always allow** or **Don't run**.
* Images of a tool also go to the model, if it can see images and you allow sending them in the AI Response Configuration panel.
* A swipe starts the whole reply again, with all its tool calls. To keep the tool results and only write a new text, open the <i class="fa-solid fa-ellipsis"></i> menu of the message and click <i class="fa-solid fa-rotate-right"></i> **Write the answer again, keep the tool calls**.

## Choose what the model gets

Each connection, each skill and each tool of an extension has one of these states:

| State | What it does |
|-------|--------------|
| **Always on** | The model gets the tools with every message. Of a skill it gets the name and the description. |
| **On demand** | The model gets only a short hint, and searches when it needs something. Good for servers with many tools. |
| **Off** | The model does not know about it. |

You also choose how each tool may run:

| Rule | What it does |
|------|--------------|
| **Runs freely** | The tool runs without a question. |
| **Asks first** | You see what the tool is about to do and can refuse. This is the default for tools of MCP servers. |
| **Off** | The tool never runs, and the model does not know about it. |

To change a whole connection at once, use **All tools** above its list.

!!! Note
The rule belongs to you, not to the server. Keep **Asks first** for tools that send, change or delete something.
!!!

What you allowed is for this one server. If the connection leads to another server later, for example because you changed its address, its tools ask again. What is off stays off.

### Save tokens

Every tool that is **Always on** goes to the model with every message, even if it is not used. A server with many tools can need thousands of tokens. The top of the Tools menu shows how many it is right now.

* Set large connections to **On demand**. The model then looks up a tool when it needs one.
* Set tools you never use to **Off**, so the rest of the connection stays small.
* Save a tools profile for each use, for example one for stories and one for work.

### Tools profiles

A **tools profile** remembers which connections, skills and tools are on. Set everything up the way you want it, then click <i class="fa-solid fa-file-circle-plus"></i> next to **Tools profile**.

* A connection, skill or tool that is newer than the profile is off in it, until you turn it on and save.
* Rules are not part of a profile. A tool whose rule is **Off** stays off in all of them.
* [Connection Profiles](/Usage/API_Connections/Connection-Profiles.md) can remember the tools profile too. An existing Connection Profile picks it up when you update it.

## Questions

Tools can ask you something while a reply is written. The question appears in the message, at the place where the reply waits, with options to pick, a text field, or both. If you scrolled away, a button above the chat input brings you there. The reply goes on after your answer. **Skip** tells the tool that you do not want to answer, and stopping the reply closes the question.

![A question in a message, with two options and a text field](/static/tools/question.png)

* **MCP servers** can ask for what they need, for example which file you mean. The name of the connection is above the question. A server can also ask you to open a page, for example to pay. Check the address before you open it, and never enter passwords or keys into a question.
* **The model** can ask you by itself. Set **Ask the user** in the Tools menu to **Always on**. It is off by default.

## Where it is stored

Every user of your SillyTavern has their own connections, skills, logins and tools profiles. They are in the [data folder](/Administration/config-yaml.md#data-configuration) of the user:

* `mcp.json` has the connections, without any keys or logins.
* `secrets.json` has the keys and logins, together with your API keys. Never share this file.
* `skills` has the skills you added. Those you linked from another folder stay there.
* `settings.json` has the states, rules and tools profiles.

## Commands

| Command | What it does |
|---------|--------------|
| `/tools-state` | Gets or sets the state of a connection, skill or tool, for example `/tools-state state=off Notion` |
| `/tools-profile` | Gets or selects the tools profile |
| `/skill` | Uses a skill in this chat, for example `/skill campaign-journal`. With `stop=true` it is no longer used. Returns the names of the skills in use |
| `/swipe keepTools=true` | Writes a new reply after the last tool call, so no tool runs again |
| `/tools-list` | Lists all tools |
| `/tools-invoke` | Runs a tool |

## If something does not work

| What you see | What to do |
|--------------|------------|
| The model never uses a tool | Ask for it directly. Not every model is good at using tools, and many tools at once make it harder. |
| **Mandatory prompts exceed the context size** | The tools, the character and your settings need more room than the model gets. Raise **Context Size** in the AI Response Configuration panel, or [save tokens](#save-tokens). |
| The model says that it has no tools | Check that **Use in replies** is on at the top of the Tools menu, and that your model supports tools. |

See also the help for [connections](/Usage/Tools/mcp.md#if-something-does-not-work) and for [skills](/Usage/Tools/skills.md#if-something-does-not-work).
