---
order: 100
icon: plug
route: /usage/tools/mcp/
templating: false
---

# MCP servers

[MCP](https://modelcontextprotocol.io/) is an open standard for giving tools to AI models. A server brings the tools, for example to search a documentation, to read your notes or to manage your tasks. SillyTavern connects to it, and the model can use its tools in your chats.

New to this? [Your first tool](/Usage/Tools/index.md#your-first-tool) takes about a minute and needs no account.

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

Many servers are programs that SillyTavern has to start. For these, set [`mcp.allowLocalPrograms`](/Administration/config-yaml.md#mcp-configuration) to `true` in `config.yaml` and restart. Then choose **Program on the server** as **Type**. Only admins can do this.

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

### With Docker

If SillyTavern runs in [Docker](/Installation/Docker.md), "your computer" is the container:

* **A server outside of the container**: `127.0.0.1` does not reach it. With Docker Desktop, use `http://host.docker.internal:3001/mcp` instead. For a server in another container of the same network, use the name of that container. SillyTavern blocks other private addresses in Docker by default, for example another computer in your network. Add such an address to `allowedRanges`, see [Private Address Whitelisting](/Administration/config-yaml.md#private-address-whitelisting).
* **Programs that SillyTavern starts**: they run in the container and can only use what is installed there. The official image has Node.js, so `npx` works. It has no Python, so servers that start with `uvx` or `python` do not.

## Files from servers

Images and sounds from a tool are shown in the message. Other files can be downloaded there. If a file contains text, for example a PDF, the model gets the text too.

Some servers only send a link to a file. The model can then open the file if it needs it:

* Only files that a tool result in this chat links to can be opened, and only through the server that sent the link.
* You are asked before a file is opened. To change this, open the connection in the Tools menu and set **Linked files** to **Always allow** or **Off**.
* Long texts are read in parts. You are asked once for the whole file.

A link to a normal website only works if the server can open it. The model does not load websites with this.

Word, Excel, PowerPoint and OpenDocument files need the [Office Parser plugin](https://github.com/SillyTavern/SillyTavern-Office-Parser). Without it, you can still download them.

## Pages from servers

![A game from a server, which the user plays inside the message](/static/tools/page.png)

Some servers show a page instead of plain text, for example a chart, a form or a map (MCP Apps). It appears in the message, below the line of its tool. You can use it there, and it can tell the model what you did. When you open the chat again later, click **Open** to load the page. This only works while the connection still leads to the same server.

The page runs in a closed frame. It cannot read your chats, your settings or your keys. If it wants to use a tool, write a message or open a website, the rules of the connection apply or you are asked first. Pages cannot use your camera, microphone or location.

Some pages load things from other websites, like a map or a font. Before that happens, SillyTavern shows you the websites and asks once for each of them:

* **Allow** loads the page with the websites you see. If a page wants to use another one later, you are asked again.
* **Don't allow** shows the page, but blocks the websites. Parts of it may be missing.

Your answers are in the Tools menu: open the connection and click **Reset** next to **Saved answers** to forget them. With **Load from other websites** you can also allow or block all websites for this connection. Like with any website, the operators of these websites see your IP address.

## If something does not work

| What you see | What to do |
|--------------|------------|
| **Sign-in needed** | Open the connection and click **Sign in**. This also happens when a login has run out, or when a tool needs more rights. |
| **Login failed** | The key or the client secret is wrong or has run out. Click **Edit** and enter a new one. |
| **Not connected** | Open the connection to see the reason, then click **Try again**. |
| The address is refused | Your server may only allow certain private addresses. See [Private Address Whitelisting](/Administration/config-yaml.md#private-address-whitelisting). |
| A server on the internet uses a login in your own network, and the sign-in is refused | A server or website on the internet cannot lead SillyTavern to an address in your network by itself. If you want that, set `privateAddressWhitelist.mode` to `true` and add the address to `allowedRanges`. |
| **The server response is too large** | SillyTavern stops at 50 MB. Ask for less at once, for example one page instead of all. |

Servers that only support the old SSE transport do not work. Most services offer a newer address that usually ends in `/mcp`.
