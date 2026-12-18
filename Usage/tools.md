---
order: 125
icon: tools
route: /usage/tools/
templating: false
---

# Tools and MCP

Tools let the model do things while it writes a reply: roll dice, search the web, read your notes, or ask you a question. They come from two places:

* **Connections** to [MCP](https://modelcontextprotocol.io/) servers. MCP is an open standard, so the servers that work with other AI apps also work here.
* **Extensions** that bring their own tools. See [Function Calling](/For_Contributors/Function-Calling.md) if you want to write one.

Both are in one list: click <i class="fa-solid fa-screwdriver-wrench"></i> **Tools** in the top bar.

## Before you start

Tools need a Chat Completion API and a model that supports them. Then turn on **Use in replies** at the top of the Tools menu. This is the same setting as "Enable function calling" in the AI Response Configuration panel.

Below it you see how many tools every message carries, and about how many tokens they need.

## Choose what the model gets

Each connection, and each tool of an extension, has one of these states:

| State | What it does |
|-------|--------------|
| **Always on** | The model gets the tools with every message. |
| **On demand** | The model gets only a short hint, and looks the tools up when it needs them. Good for servers with many tools. |
| **Off** | The model does not know about the tools. |

You also choose how each tool may run:

| Rule | What it does |
|------|--------------|
| **Runs freely** | The tool runs without a question. |
| **Asks first** | You see what the tool is about to do and can refuse. This is the default for tools of MCP servers. |
| **Blocked** | The tool never runs, and the model does not get it. |

!!! Note
The rule belongs to you, not to the server. Keep **Asks first** for tools that send, change or delete something.
!!!

### Tools profiles

A **tools profile** remembers which connections and tools are on. Set everything up the way you want it, then click <i class="fa-solid fa-file-circle-plus"></i> next to **Tools profile**.

* A connection or tool that is newer than the profile is off in it, until you turn it on and save.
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
4. Click **Sign in**.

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

## Questions

Tools can ask you something while a reply is written. The question appears above the chat input, with options to pick, a text field, or both. The reply goes on after your answer. **Skip** tells the tool that you do not want to answer, and stopping the reply closes the question.

* **MCP servers** can ask for what they need, for example which file you mean. The name of the connection is above the question. A server can also ask you to open a page, for example to pay. Check the address before you open it, and never enter passwords or keys into a question.
* **The model** can ask you by itself. Set **Ask the user** in the Tools menu to **Always on**. It is off by default.

## Commands

| Command | What it does |
|---------|--------------|
| `/tools-state` | Gets or sets the state of a connection or tool, for example `/tools-state state=off Notion` |
| `/tools-profile` | Gets or selects the tools profile |
| `/tools-list` | Lists all tools |
| `/tools-invoke` | Runs a tool |

## If something does not work

| What you see | What to do |
|--------------|------------|
| **Sign-in needed** | Open the connection and click **Sign in**. This also happens when a login has run out, or when a tool needs more rights. |
| **Login not accepted** | The key or the client secret is wrong or has run out. Click **Edit** and enter a new one. |
| **Not connected** | Open the connection to see the reason, then click **Try again**. |
| The address is refused | Your server may only allow certain private addresses. See [Private Address Whitelisting](/Administration/config-yaml.md#private-address-whitelisting). |
| The model never uses a tool | Ask for it directly. Not every model is good at using tools, and many tools at once make it harder. |

Servers that only support the old SSE transport do not work. Most services offer a newer address that usually ends in `/mcp`.
