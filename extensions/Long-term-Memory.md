---
route: /extensions/long-term-memory/
templating: false
tags:
    [
        memory,
        memories,
        hindsight,
        RAG,
        recall,
        chats
    ]
---

# Long-term Memory

Long-term Memory lets a character remember what happened in other chats, and in parts of the open chat that no longer fit into the context.

A language model reads your chats and writes down short memories, such as "Sam promised Mira to bring the old oven back". Before each reply, the memories that fit your last messages are added to the prompt.

The memories are stored and searched by [Hindsight](https://github.com/vectorize-io/hindsight), a separate program. SillyTavern can install and run it for you.

!!!warning
The memories are written and selected by language models. They can be incomplete, wrong or outdated.
!!!

## Setting up

### On the same computer

You need one of these systems:

| System | Version |
| --- | --- |
| Windows | 10 or 11, x64 |
| macOS | 14 or newer, Apple silicon |
| Linux | glibc 2.35 or newer, x64 or arm64. For example Ubuntu 22.04 or Debian 12 |

The installation downloads about 900 MB and takes up about 2 GB of disk space. Hindsight uses more than 1 GB of RAM while it runs, for each user who has Long-term Memory enabled.

1. Create a [Connection Profile](/Usage/API_Connections/Connection-Profiles.md) for the model that writes the memories. A small, cheap model is enough. Chat Completion and Text Completion profiles are supported.
2. Open **<i class="fa-solid fa-cubes"></i> Extensions** > **Long-term Memory**.
3. Click **Install Hindsight**. Only [administrators](/Administration/multi-user.md) can do this.
4. Select the profile under **Connection Profile**.
5. Check **Enabled**.

The first start of Hindsight can take a few minutes. After that, SillyTavern starts and stops it automatically.

### On another computer

Use this if your system is not in the table. This includes Termux, the SillyTavern Docker image, Macs with an Intel processor, and servers where SillyTavern runs as root.

On a computer with one of the systems above and Node.js 20 or newer, install Hindsight:

```sh
npx sillytavern-hindsight@0.1.0 install
```

Then set the language model and start it. This example is for Linux and macOS, with a model from OpenRouter. Replace `192.168.0.10` with the address of this computer in your home network:

```sh
export HINDSIGHT_API_LLM_PROVIDER=openai
export HINDSIGHT_API_LLM_BASE_URL=https://openrouter.ai/api/v1
export HINDSIGHT_API_LLM_MODEL=the-model
export HINDSIGHT_API_LLM_API_KEY=your-key
npx sillytavern-hindsight@0.1.0 run --host 192.168.0.10
```

It prints an address and an API key, and runs until you press `Ctrl+C`. In SillyTavern:

1. Set **Hindsight Server** to **External**.
2. Enter the address under **Server URL**.
3. Save the API key with the **<i class="fa-solid fa-key"></i>** button.
4. Click **Connect**, then check **Enabled**.

You can also connect to any other Hindsight server. The extension was tested with Hindsight 1.3.3.

!!!warning
- The connection is not encrypted. Everyone in the same network could read the messages and the API key. Use it only in a network you trust, and do not make the server reachable from the internet.
- Do not connect two SillyTavern installations that have a copy of the same data to the same Hindsight server. Each one deletes the memories that do not match its own chats.
!!!

## What is learned

A memory belongs to an exchange: your message and the replies to it.

- **New chats** are learned from the beginning. The character's greeting is not learned.
- **Older chats** are learned from the point where you open them with Long-term Memory enabled. To learn the earlier messages too, open the chat, then **Memories**, and click **Learn whole chat** under **This chat**.
- **The last exchange** of the open chat is not learned immediately, because it is often swiped or edited. It is learned when you continue the chat, open another one, or after 10 minutes.

Memories follow your chats:

| If you | Its memories |
| --- | --- |
| Swipe, edit or delete a message | Are deleted. The new version is learned instead, and so are up to two exchanges after it |
| Hide a message from the prompt | Are deleted, unless **Include hidden messages** is checked |
| Delete a chat | Are deleted, unless you change **When a chat is deleted** |
| Rename a chat or character | Stay |

## Who remembers what

By default, a character remembers all chats that you had with the same persona. Another persona is a stranger to the character. A group has its own memories, which its members do not have in their solo chats.

You can change the mode of a chat in the **Memories** window, under **This chat**:

| Mode | Memories from other chats | Its own memories in other chats |
| --- | --- | --- |
| **Shared (character and persona)** | Yes | Yes |
| **Branch (keep new memories in this chat)** | Yes, except from the chat it branched off | No |
| **Isolated (this chat only)** | No | No |
| **Disabled** | No | No |

**Disabled** keeps the memories that were learned from the chat, but they are not used in any chat until you select another mode. Messages written while the chat is disabled are skipped. To learn them later, select another mode and click **Learn whole chat**. To remove the memories, click **Delete chat memories**.

[Branches and checkpoints](/Usage/Characters/chatfilemanagement.md#checkpoints) use the **Branch** mode automatically.

!!!tip
Use the **Branch** mode for dreams, "what if" stories and other versions of events. Otherwise, the character remembers them as if they had really happened.
!!!

To keep a chat private but still use memories in it, uncheck **Learn from this chat**. Messages written during that time are skipped, even if you check it again later. Only **Learn whole chat** includes them.

To find memories, the last messages of the chat are still sent to the Hindsight server. This matters if the server is on another computer. To send nothing from a chat, set it to **Disabled**.

## The Memories window

Open it with **<i class="fa-solid fa-magic-wand-sparkles"></i> Extensions menu** > **Memories**, or with the button in the settings.

![The Memories window](/static/extensions/long-term-memory.png)

- **Last reply** shows the memories that were added to the prompt of the last reply. Start here if a character says something odd.
- **Available** shows everything that can be used in the open chat.
- **This chat** shows what was learned from the open chat.
- **All** shows the memories of all characters, personas and chats.

Click the line above a memory to go to its messages. Each memory has these buttons:

- **<i class="fa-solid fa-thumbtack"></i> Pin**: always add the memory to the prompt. Pinned memories are added on top of **Max Memory Size**.
- **<i class="fa-solid fa-pencil"></i> Edit**: change the text, or who can use it. If you change who can use it, the memory is kept when its messages or chat are deleted.
- **<i class="fa-solid fa-trash-can"></i> Delete**: delete the memory. It is not learned again, unless you use **Learn whole chat**.

**<i class="fa-solid fa-plus"></i> New** adds your own memory. It can apply to this character with this persona, this character with every persona, every character with this persona, only this chat, or everything.

## Settings

### Learning

- **Learn from new messages**: turn this off to pause learning. Existing memories are still used.
- **Extract memories with the language model**: if this is off, full messages are stored instead of short memories. This costs nothing, but fewer memories fit into the prompt.
- **Summarize memories**: combines related memories into summaries. Learning uses at least twice as many tokens. In our tests, this did not help to find more.
- **Include hidden messages**: also learn messages that are hidden from the prompt.
- **Default for new chats**: the mode of chats that you open for the first time. **Read-only (no learning)** uses memories from other chats, but learns nothing.
- **When a chat is deleted**: delete its memories, keep them, or ask. This applies only to chats with shared memories. In other modes, the memories are always deleted.

### Prompt

- **Add memories to the prompt**: turn this off to keep learning without using the memories.
- **Include dates**: adds the date of the original message to each memory.
- **Max Memory Size (tokens)**: the maximum size of all memories in the prompt, without the pinned ones. The default is 400.
- **Query messages**: the number of recent messages used to find memories. The default is 2.
- **Injection Position** and **Injection Template**: where the memories are added, and the text around them. The template must contain `{{memories}}`.

Memories of messages that are still in the context are not added again.

!!!warning Prompt caching
The memories change with each reply. Everything after them in the prompt has to be processed again. With the default position at depth 4, this affects only the last messages.
!!!

[Chat Vectorization](Chat-vectorization.md) can bring back the same old messages. Use only one of the two for chat messages. SillyTavern asks about this when you enable Long-term Memory.

## Costs

Each learned exchange is sent to the language model once. This uses about 5,000 tokens, and more for long messages. Most of them are instructions that are the same each time, and many providers charge less for those.

As an example, learning 1,000 exchanges with DeepSeek V4.1 Flash through OpenRouter cost about $0.40 in December 2026. With **Summarize memories**, it costs about three times as much, and the memories of a chat are summarized again when you change its mode.

- The last exchange is learned later than the others, so most swipes cost nothing extra.
- If you edit an older message, its exchange and up to two exchanges after it are learned again.
- Old chats are only sent if you click **Learn whole chat**. SillyTavern shows an estimate first. **Cancel learning** stops it.
- Searching for memories does not use the language model.

## Privacy

- The messages of learned chats are sent to the model of the selected **Connection Profile**, or to the external server and its language model.
- To find memories, the text of the last messages is sent to the Hindsight server before each reply. Attached files and reasoning are not included.
- With a local server, the memories stay on your computer, in `data/<user-handle>/memory`. Each user has a separate database.
- An external server may keep copies of deleted memories.
- **Delete all memories** deletes all memories of the current user, including added and edited ones. Other Hindsight servers that you used before keep their copy, and the confirmation lists them. To delete such a copy, connect to that server again and click **Delete all memories**.

## Backups

The [user backup](/Administration/multi-user.md#user-profile) contains your added and edited memories, but not the learned ones. After you restore it, the settings show how many are missing. Click **Relearn** to learn them again from your chats. This uses the language model.

The same happens if you switch to another Hindsight server. The old server keeps its memories, and they are used again when you switch back.

To copy everything, including the learned memories, stop SillyTavern and copy the folder `data/<user-handle>`.

## Slash commands

| Command | What it does |
| --- | --- |
| `/memory on`, `/memory off`, `/memory toggle` | Turns Long-term Memory on or off |
| `/memory-state` | Returns the state: `setup`, `off`, `starting`, `problem` or `ready` |
| `/memory-panel` | Opens the Memories window |
| `/memory-search` | Finds memories for a text |
| `/memory-used` | Returns the memories used for the last reply |
| `/memory-list` | Returns all available memories |
| `/memory-add` | Adds a memory |
| `/memory-edit` | Changes the text or scope of a memory |
| `/memory-pin` | Pins or unpins a memory |
| `/memory-forget` | Deletes a memory, or all memories of an exchange |
| `/memory-chat-mode` | Sets the mode of the open chat: `shared`, `branch`, `isolated` or `off` |
| `/memory-chat-learning` | Turns learning from the open chat on or off |
| `/memory-learn-chat` | Learns the whole open chat |
| `/memory-forget-chat` | Deletes all memories learned from the open chat |
| `/memory-relearn` | Relearns missing and outdated memories |
| `/memory-cancel-learning` | Cancels learning a whole chat or relearning |

For example, this adds a pinned memory that applies to every character with the current persona:

```stscript
/memory-add scope=persona pin=true Sam is allergic to peanuts.
```

Type `/help slash` in the chat to see all arguments.

Extensions can use the same functions with [`getContext().memory`](/For_Contributors/Writing-Extensions.md#long-term-memory).

## Troubleshooting

### The character does not remember something

1. Open **Memories** > **Available** and search for it.
2. If it is not there, check under **This chat** in the original chat whether the exchange was learned. The chat may also have another mode or persona.
3. If it is there, but not under **Last reply**, it was not considered relevant enough. Mention it more clearly, raise **Max Memory Size**, or pin it.
4. If it is under **Last reply**, the model got the memory but did not use it.

### The character remembers something outdated

Both the old and the new version can be in the prompt. Edit or delete the old memory.

### "Language model error" or "Learning failed, retrying"

Check that the selected **Connection Profile** works in a normal chat. The model must be able to answer in JSON, which some small models can't do reliably. Select another profile if the error stays.

### Removing Hindsight

**Remove Hindsight** deletes the program for all users, but not the memories. They are available again after the next installation.

To prevent installations on your server, set [`memory.allowInstall`](/Administration/config-yaml.md#long-term-memory-configuration) to `false` in `config.yaml`.
