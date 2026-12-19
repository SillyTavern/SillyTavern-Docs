---
order: 125
icon: tools
route: /usage/tools/
templating: false
---

# Tools, MCP and skills

Tools let the model do things while it writes a reply: roll dice, search the web, read your notes, or ask you a question. Skills tell it how to do a certain task well. They come from:

* **Connections** to [MCP](https://modelcontextprotocol.io/) servers. MCP is an open standard, so the servers that work with other AI apps also work here.
* **Skills** that you add: instructions with files and sometimes scripts.
* **Extensions** that bring their own tools, skills and connections. Their name is next to everything they bring. See [Function Calling](/For_Contributors/Function-Calling.md) if you want to write one.

All of them are in one list: click <i class="fa-solid fa-screwdriver-wrench"></i> **Tools** in the top bar.

![The Tools menu with two connections, a skill and the tools of extensions](/static/tools/menu.png)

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

Each tool call is one line in the message. Click it to see what the tool got and what it answered. Below the line you see what the tool made, like an image, a file to download, or a page you can use.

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
| **Blocked** | The tool never runs, and the model does not get it. |

!!! Note
The rule belongs to you, not to the server. Keep **Asks first** for tools that send, change or delete something.
!!!

What you allowed is for this one server. If the connection leads to another server later, for example because you changed its address, its tools ask again. What is blocked stays blocked.

### Tools profiles

A **tools profile** remembers which connections, skills and tools are on. Set everything up the way you want it, then click <i class="fa-solid fa-file-circle-plus"></i> next to **Tools profile**.

* A connection, skill or tool that is newer than the profile is off in it, until you turn it on and save.
* Rules are not part of a profile. A blocked tool stays blocked in all of them.
* [Connection Profiles](/Usage/API_Connections/Connection-Profiles.md) can remember the tools profile too. An existing Connection Profile picks it up when you update it.

## Add a connection

Click **Add connection**, enter the **Address** of the server and click **Connect**. If the server wants a login, choose how under **Login**:

| Login | When to use it |
|-------|----------------|
| **Automatic** | For servers without a login, and for servers where you sign in with your browser. If a sign-in is needed, the connection shows a **Sign in** button. |
| **Key** | The website of the service gave you a key or token. |
| **Client ID and secret** | SillyTavern logs in by itself, without a person. Mostly used by companies. |

Keys, secrets and logins are stored in the [secrets file](/Usage/faq.md#where-are-my-api-keys-stored-why-cant-i-see-them) on your server. They are never sent back to your browser, so you cannot look at them again.

The following examples show each kind.

### Public server without a login

Enter the address and connect. Nothing else is needed.

| Server | Address |
|--------|---------|
| Cloudflare documentation | `https://docs.mcp.cloudflare.com/mcp` |
| DeepWiki (questions about GitHub projects) | `https://mcp.deepwiki.com/mcp` |
| Hugging Face | `https://huggingface.co/mcp` |
| Microsoft Learn | `https://learn.microsoft.com/api/mcp` |

### Sign in with your account

Enter the address, leave **Login** on **Automatic** and connect. Then click **Sign in**. A page of the service opens, where you log in the way you always do, for example with Google or with a password. SillyTavern never sees that password.

| Server | Address |
|--------|---------|
| Cloudflare | `https://mcp.cloudflare.com/mcp` |
| Linear | `https://mcp.linear.app/mcp` |
| Notion | `https://mcp.notion.com/mcp` |
| Sentry | `https://mcp.sentry.dev/mcp` |

If you use SillyTavern **from another device**, like your phone, the last page of the sign-in does not load. That is expected. Copy its full address and paste it into the window that SillyTavern shows.

### Key from the website

Some services give you a key on their website, often called personal access token or API key. Set **Login** to **Key** and paste it.

**GitHub** is an example: the address is `https://api.githubcopilot.com/mcp/`, and the key is a [personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens). Give the token only the rights that the tools need.

If the key is part of the address, write `{key}` in its place, for example `https://example.com/mcp?api_key={key}`. That way the key is stored with your other secrets.

### Your own app at the service

Some services, like Google and GitHub, do not let unknown apps sign you in. You register SillyTavern there once:

1. Set **Login** to **Automatic** and open **More options**. You find the redirect address for your app there.
2. Create an OAuth app on the website of the service and enter this redirect address. For Google, follow [their guide](https://docs.cloud.google.com/mcp/configure-mcp-ai-application).
3. Copy the **Client ID** and the **Client secret** of the app into the form and connect.
4. Open the connection and click **Sign in**. Some servers, like those of Google, already show their tools before that, but the tools only work after you signed in.

An address from Google is for example `https://bigquery.googleapis.com/mcp`.

### Private server behind a login page

If you protect your own server with a service like Cloudflare Access, open **More options** and enter its **Headers**, one per line:

```txt
CF-Access-Client-Id: your-client-id
CF-Access-Client-Secret: your-client-secret
```

Headers work together with every kind of login.

### Server on your own computer

A server that already runs on your computer has an address too, for example `http://127.0.0.1:3001/mcp`. Add it like any other.

Many servers are programs that SillyTavern has to start. For these, set [`mcp.allowLocalPrograms`](/Administration/config-yaml.md#mcp-configuration) to `true` in `config.yaml` and restart. Then choose **Program on the server** as **Kind**. Only admins can do this.

As an example, this starts the official test server:

* **Program**: `npx`
* **Arguments**, one per line:

    ```txt
    -y
    @modelcontextprotocol/server-everything
    ```

!!!warning
These programs run on the computer with SillyTavern and have the same rights. They can read and change your files. Only add programs you trust.
!!!

### Pages from servers

Some servers show a page instead of plain text, for example a chart, a form or a map (MCP Apps). It appears in the message, below the line of its tool. You can use it there, and it can tell the model what you did. When you open the chat again later, click **Open** to load the page. This only works while the connection still leads to the same server.

The page runs in a closed frame. It cannot read your chats, your settings or your keys. If it wants to use a tool, write a message or open a website, the rules of the connection apply or you are asked first. Pages cannot use your camera, microphone or location.

Some pages load things from other websites, like a map or a font. Before that happens, SillyTavern shows you the websites and asks once for each of them:

* **Allow** loads the page with the websites you see. If a page wants to use another one later, you are asked again.
* **Open without them** shows the page, but blocks the websites. Parts of it may be missing.

Your answers are in the Tools menu: open the connection and click **Ask again** to forget them. With **Load from other websites** you can also allow or block all websites for this connection. Like with any website, the operators of these websites see your IP address.

## Skills

A skill is a folder with instructions for a certain kind of task, for example how to write a campaign journal. It can also have more texts, templates and scripts. SillyTavern supports the open [Agent Skills](https://agentskills.io/) format, so skills made for other AI apps work here too.

The model sees the name and the description of each skill. When one fits your request, it loads the instructions. From then on the skill is **in use in this chat**.

### Add a skill

1. Click **Add skill**.
2. Enter where it is, or click **Upload a file**:
    * A GitHub repository or a folder in it, for example `https://github.com/anthropics/skills`
    * A website that offers skills
    * A ZIP, `.skill` or `.tar.gz` file, or a single `SKILL.md`
    * The full path of a folder on the computer that runs SillyTavern. Only admins can do this. Nothing is copied, so you can edit the skill there.
3. Click **Find skills**, pick the ones you want and click **Add**.
4. If they are from GitHub, a website or a file, SillyTavern shows you the source and asks whether you allow them. It asks only once, not again when you update.

A skill you add this way is **Always on**. You can also put a folder with a `SKILL.md` into `data/<user-handle>/skills`. Skills in local folders and skills of extensions are on right away, without a question.

!!!warning
A skill tells the model what to do, so read it before you use it. Click **View** to see the instructions and all files. What a skill "wants to use" is only information. It never allows anything by itself.
!!!

### Use a skill

The model picks skills by itself. To use one right away, open it in the Tools menu and click **Use in this chat**, or write `/skill campaign-journal`. This also works with models that do not support tools, and with Text Completion.

A skill in use stays in the prompt of this chat, even if you swipe or delete the message that loaded it. The top of the menu shows how many tokens it needs. **Stop using it** takes it out again. If you turn a skill **Off**, it is off everywhere, also in chats that use it.

Skills from GitHub and from websites have an **Update** button. If the new version is worse, click **Back to the version before**.

### Scripts of skills

Some skills have scripts, for example to create a document. SillyTavern does not run them unless you set [`skills.allowScripts`](/Administration/config-yaml.md#skills-configuration) to `true` in `config.yaml` and restart. Only admins can run scripts.

Then the skill shows two more rules, which both ask first:

* **Run its scripts** is for the scripts that came with the skill.
* **Run code the model writes** is for code that the model writes itself while it follows the skill.

The question shows you everything that would run: the script, its arguments, the files that are written first with their full text, and the names of the files in the chat that the script can read.

**Always allow** is for the skill as it is now. When its files change, for example with an update, its scripts ask again.

Files that a script makes appear in the message. Images are shown, other files can be downloaded. Scripts can also read the files that you attached in this chat. A script is stopped after 5 minutes.

Python, JavaScript, Bash, PowerShell and Ruby work if they are installed on the computer that runs SillyTavern. SillyTavern does not install them, and it does not install packages that a script needs.

!!!danger
This is not a sandbox. Scripts have the same rights as SillyTavern. They can read, change and delete files and use the internet. Only allow scripts of people you trust.
!!!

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
| **Sign-in needed** | Open the connection and click **Sign in**. This also happens when a login has run out, or when a tool needs more rights. |
| **Login not accepted** | The key or the client secret is wrong or has run out. Click **Edit** and enter a new one. |
| **Not connected** | Open the connection to see the reason, then click **Try again**. |
| The address is refused | Your server may only allow certain private addresses. See [Private Address Whitelisting](/Administration/config-yaml.md#private-address-whitelisting). |
| A server on the internet uses a login in your own network, and the sign-in is refused | A server or website on the internet cannot lead SillyTavern to an address in your network by itself. If you want that, set `privateAddressWhitelist.mode` to `true` and add the address to `allowedRanges`. |
| A skill **cannot be used** | Open it to see the reason. Often its `SKILL.md` has no description. |
| **The answer of the server is too large** | SillyTavern stops at 50 MB. Ask for less at once, for example one page instead of all. |
| The model never uses a tool | Ask for it directly. Not every model is good at using tools, and many tools at once make it harder. |

Servers that only support the old SSE transport do not work. Most services offer a newer address that usually ends in `/mcp`.
