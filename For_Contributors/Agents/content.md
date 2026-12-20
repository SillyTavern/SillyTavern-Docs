---
order: 30
icon: terminal
label: Scripts, World Info and characters
templating: false
route: /for-contributors/agents/content/
---

# Scripts, World Info and Characters with an Agent

You can get a lot out of SillyTavern without writing an extension. For these tasks, a normal chat with an AI is enough. It does not need access to your files.

## Give it the right reference

Models know little about STscript, and they mix up macros from different apps. They invent commands that look right. Give them the reference first:

| Task | Reference |
| --- | --- |
| Scripts and Quick Replies | [STscript Language Reference](../st-script.md) |
| Placeholders such as `{{user}}` | [Macros](/Usage/macros.md) |
| World Info | [World Info](/Usage/worldinfo.md) |
| Characters | [Character Design](/Usage/Characters/characterdesign.md) |

If the tool can open links, send it the address of the page. If not, paste the part that matters.

Your own SillyTavern has the list that fits your version and your extensions. Type `/help slash` for the commands and `/help macros` for the macros.

## Scripts

Describe what starts the script, what it does, and what you see at the end:

```text
Write an STscript for a SillyTavern Quick Reply. Use only commands from the reference I gave you.

When I click the button, ask me for a place. Save it in a variable of this chat.
Then show a short message with the new place.
If I cancel or enter nothing, change nothing.

Explain each line in one sentence.
```

Then check it:

1. Paste it into a new Quick Reply. The editor shows commands and arguments it does not know.
2. Run it in a chat that does not matter.
3. Cancel every question it asks, and leave inputs empty. That is where most scripts break.
4. Look for commands that delete or hide messages, or that send something to the model in a loop.

## World Info

World Info is more than lore. An entry is a piece of prompt that is added when its conditions are met. Tell the agent that, or it will only write encyclopedia articles.

- **Give it an example.** Create one entry the way you like it, export the book, and use that file as the pattern. This also shows the agent the correct format.
- **Say when each entry is needed.** The keys are as important as the text. Ask for words that really appear in your chats.
- **Ask for short entries** that make sense on their own. The model sees them without the rest of the book.
- **Import the result as a new book**, with a new file name. A book with the same name would be replaced. Keep the old one until you are happy.

Then test it. An imported book is not active yet. Select it in **Active World(s) for all chats**, or connect it to your test chat as [Chat Lore](/Usage/worldinfo.md#chat-lorebook). Write a message with one of the keys, let the model reply, and check that the right entries were added, and not half of the book. [Prompt Itemization](/Usage/Prompts/index.md) shows what was sent.

## Characters

An agent can help to sort ideas, shorten a description, or find contradictions. Keep an eye on three things:

- `{{char}}` and `{{user}}` stay as they are. They must not be replaced with names.
- Example messages keep their format. See [Character Design](/Usage/Characters/characterdesign.md).
- Longer is not better. Everything permanent costs space in every single message.

## When a script is not enough

If the script gets long, needs its own window, or has to react to everything that happens, it is time for an [extension](extensions.md).
