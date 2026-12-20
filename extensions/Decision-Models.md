---
route: /extensions/decision-models/
templating: false
---

# Decision Models

A decision model answers questions about a text: yes or no, one of several options, or a score. SillyTavern can use these answers to select an expression, choose who speaks next in a group, activate World Info entries, run Quick Replies, or choose which connection writes a reply.

Decision Models is a built-in extension and can be [switched off](#switch-it-off).

!!!warning Privacy and cost
Each feature sends recent messages to the connection you choose for it. This can be another provider than the one that writes your replies, and every question can cost money. The [local model](#local-model) runs on your own server and is free.
!!!

!!!info Answers are never commands
A decision model can only choose from the given options. It cannot run STscript. Your settings or your script decide what happens with an answer.
!!!

## Set up a connection

Decisions can come from three kinds of connections:

- A **decision model**. It is fast, cheap, and reports a probability for each answer. SillyTavern supports servers with the System One protocol, such as Jev, and the Decisions API of OpenAI.
- The [local model](#local-model), which runs on your SillyTavern server.
- Any **Connection Profile** that writes text. The model answers in a fixed format. It is slower and reports no probabilities.

Open **Extensions** > **Decision Models**, and add one with the plus button. Choose the service, save your key with **API Key**, and choose a model from the list. Press **Test** to see if it answers. The pencil changes it later.

For your own server, choose **Custom (System One)** or **Custom (OpenAI Decisions)** and enter the full address that answers the questions, such as `http://127.0.0.1:8080/v1/systemone`. If the server does not list its models, enter the name yourself.

Or use a command:

```stscript
/decision-model api=openai gpt-6-luna
```

```stscript
/decision-model api=jev ||
/decision-key
```

`api` can also be the full address of any other System One server. A local server without a key works too. Without a value, `/decision-model` returns the current model, and `/decision-model <None>` selects none. `/decision-model-list` shows which models the service has.

The selected model answers for every feature that has no connection of its own. To use a Connection Profile that writes text, select it in the same list, or with `/decision-profile Name of the profile`.

### Local model

SillyTavern can download a small decision model and run it on your server, without a key and without cost. It uses [llama.cpp](https://github.com/ggml-org/llama.cpp) and the model Kev 0.8B.

1. Add a decision model and choose **Local** as the service.
2. Press **Download**. With several user accounts, only an admin can do this.
3. Press **Test**.

| Requirement | |
| --- | --- |
| Memory | About 1.4 GB while the model is loaded, and up to 2.1 GB with long texts. This comes on top of SillyTavern, the browser and the system |
| Video memory | About 1.4 GB, if the GPU is used |
| Disk space | About 900 MB. The download has 840 MB |
| System | Windows, macOS with Apple silicon, or Linux with glibc, on x64 or ARM64. Termux, the Docker image and Macs with Intel are not supported |

!!!warning Devices with little memory
With less than 6 GB of memory in total, SillyTavern warns you before the download. The model can still work there, but the device can become slow, and the system can end programs to free memory. This is common on small laptops, Chromebooks, single-board computers and small rented servers. Use a decision model of an online service there instead.
!!!

The model is loaded with the first question, which takes a few seconds. A message is shown until it is ready. It is unloaded after ten minutes without a question, and its memory is free again.

On Windows (x64) and on Macs with Apple silicon, it uses the GPU. In other cases it runs on the processor. Examples from one computer (GeForce RTX 4090, Core i9-9900K):

| | GPU | Processor |
| --- | --- | --- |
| Short question | under 0.1 s | 0.3 s |
| Expression of a short message | 0.1 s | 1.4 s |
| Long text (about 18,000 characters) | 1 to 2 s | 25 s |

Without a GPU, World Info with many entries may need a higher time limit.

On Windows, turn off **Use GPU** if another model needs the video memory, or use `/decision-model-local gpu=false`. If the GPU does not work, the model runs on the processor, and the panel says so. The first start with a GPU can take up to a minute.

In group chats, the local model usually ends the turn after one reply, even if **Max replies in a row** allows more.

**Delete Local Model** in the same panel removes all downloaded files. It is also shown if another decision model is selected, as long as files are on the disk.

Scripts use `/decision-model api=local` to select it, and `/decision-model-local` to manage it. `/decision-model-local download` and `/decision-model-local delete` return the new state: `downloaded`, `downloading`, `missing` or `unsupported`.

### Switch it with your Connection Profiles

A Connection Profile saves the selected decision model, like the preset or the API. Select the decision model, then create the profile, or update an existing one. When you switch to the profile, its decision model is selected too.

- Do not want that for a profile? Exclude **Decision Model** when you create or edit it.
- Profiles without a saved decision model leave the current one alone. This includes all profiles from before this feature.

!!!info Where the key is
A key is saved with your other API keys, and never in the profile. OpenAI uses the key you saved for its Chat Completion connection, so you do not need to enter it again. If you have several keys, the active one is used. A decision model can also stay with one of them: `/profile-save data={"secret-id":"id of the key"} Name of the model`.
!!!

## Character expressions

Choose **Decision Model** as the Classifier API of the Character Expressions extension. It judges the finished message and can only choose from your expression labels. Turn on the filter to offer only expressions that have a sprite.

## Group chats

Set the **Group reply strategy** to **Decision Model**. The latest messages and a short description of each member are sent, and the model chooses who replies.

- **Max replies in a row**: after each reply, the model chooses the next member or gives the turn back to you.
- **Fallback order**: the order to use if there is no answer.

Muted members are never offered. A member you trigger yourself always replies.

## World Info

Set the strategy of an entry to ⚖️ **Decision** and write a condition, for example "The party is inside the abandoned observatory, and not only talking about it".

| Keywords | The entry activates if |
| --- | --- |
| Condition only | the condition is met |
| Condition and keyword | a keyword matches and the condition is met |
| Condition or keyword | a keyword matches or the condition is met |

Everything else works as usual: character filters, timed effects, probability, inclusion groups, recursion, order and budget. With group scoring, an entry without keywords has the score 0.

### Entries without a condition

You do not have to write conditions for an existing lorebook. An entry with the Decision strategy and an empty condition is judged by what it already has. Choose this for all of them with **Entries Without a Condition** in the World Info settings:

| Setting | What the decision model gets |
| --- | --- |
| Judge by keywords (default) | The keywords and secondary keywords. The content only if there are no keywords |
| Judge by content | The start of the content |
| Judge by keywords and content | Both |
| Do not judge | Nothing. Only **Condition or keyword** can still activate these entries, by a keyword |

Unlike the normal keyword search, the keywords do not have to appear word for word. "The old dome with the telescope" can activate an entry with the keyword "observatory".

**Fallback Prompt** is the text around it. Change it if entries activate too often or too rarely. `{{entry}}` is replaced by the keywords or the content. This text is sent with every entry that has no condition, so keep it short.

Combined with **Condition or keyword**, an entry works as before, and also activates when its subject comes up in other words.

### Limits

Conditions about the same messages are sent together. **Entry Conditions** in the World Info settings limits the time and the number of requests for one reply, and shows what the last reply needed. An entry whose condition could not be checked does not activate. You can also choose not to write a reply in that case.

Use the **Test** button of an entry to ask about the current chat.

## Quick Replies

A Quick Reply that runs automatically can have a condition: **Auto-execute only if**. It runs only if the answer is yes. Without an answer it does not run.

## STscript

`/decide` answers one or more questions about a text.

```stscript
/decide instruction="Did the scene move to another place?" {{lastMessage}} |
/if left={{pipe}} rule=eq right=true {: /echo New place :}
```

```stscript
/decide instruction="What is the mood?" options=["calm","tense","sad"] {{lastMessage}} |
/setvar key=mood
```

Without an answer, the result is empty. That is not a "no". Use `return=object` to see the status, the probabilities and the error.

Write the possible actions into your script and compare the answer with them. Do not build a command out of the answer.

JSON with spaces does not fit directly into a named argument. Put it in a variable first:

```stscript
/let key=q {"rain":{"type":"boolean","instruction":"Is it raining?"}} |
/decide questions={{var::q}} {{lastMessage}}
```

`/decision-info` shows what the decision model can do, its latest requests and the latest World Info decisions.

## Let a decision model choose the writer

An **adaptive profile** has several Connection Profiles and chooses one for each reply. Every profile needs a description that says when to use it:

```stscript
/profile-description profile=Fast Everyday talk and short answers |
/profile-description profile=Quality Emotional climaxes and important scenes |
/profile-save kind=adaptive data={"candidates":["Fast","Quality"],"fallbackProfileId":"Fast"} Story |
/route Story
```

The chosen profile is used for the whole reply: model, key, preset, prompts, context size, stop strings, regex scripts of the preset and reasoning format. The profile you selected stays selected.

- `/route scope=chat Story` sets it for one chat. The chat wins over the character, the character over the group, and the group over all chats. `/route off` uses the selected connection, `/route <None>` follows the wider scope again.
- `/route-pin Quality` chooses the writer of the next reply yourself.
- `/route-test` shows which profiles can be used and why the others cannot. It sends nothing. With `live=true` it asks the decision model, which can cost money.
- Swipes and regenerated messages keep their writer. `/route swipe=reroute` decides again. In a group, a regenerated reply is always decided again. Continues and tool calls always keep the writer.

Profiles that cannot be used are never offered: without a key, with a deleted preset or proxy, or if they cannot see an image you sent. Without a valid choice, the fallback profile writes. If there is none, no reply is written, and your message stays in the input field. If the chosen writer itself fails, no other profile is tried.

Background requests, such as `/gen` and summaries, always use the selected connection. They never ask a decision model.

Only Chat Completion profiles can be used for now.

### Change only a part of your settings

You do not need a full profile for every mood. A **partial profile** has only a few settings, such as a temperature. Put an adaptive profile that chooses between partial profiles on top of your main profile, in the **Stack** tab of the profile manager. Then only these settings are decided for each reply, and the rest stays as it is.

- Everything that the same decision model has to choose is asked in one request.
- Choose an entry by hand, and nothing is asked for it. Switch it off, and it does nothing.
- What you changed by hand in the settings wins over the stack.
- Without a valid answer, the fallback is used, and a message tells you.
- Swipes and continues keep the choice of the reply.
- With Text Completion, the fallback is always used for now.

Adaptive profiles in an imported stack are off until you turn them on.

#### Change a stack with commands

```stscript
/profile-partial values={"temperature":0.3} Calm |
/profile-stack-add profile=Story Calm |
/profile-stack-toggle profile=Story state=off Calm
```

| Command | Use |
| --- | --- |
| `/profile-stack` | Shows what is on top of a profile |
| `/profile-stack-add`, `/profile-stack-remove` | Puts a profile on top, or takes it out again |
| `/profile-stack-toggle state=on` | Switches an entry on or off |
| `/profile-stack-move by=1` | Moves an entry up or down. The highest one wins |
| `/profile-stack-choose Calm` | Makes the choice of an adaptive profile yourself. `auto=true` lets the decision model choose again |
| `/profile-partial` | Saves a partial profile |
| `/profile-delete` | Deletes a profile of any kind that is not in use, without asking |
| `/profile-connection` | Shares the connection of another profile |

Without `profile=` or `save=true`, the stack commands change only what is active now, and the saved profile stays as it is.

## Switch it off

Switch off **Decision Models** in **Extensions** > **Manage extensions**. Nothing is sent to a decision model then, and its commands and settings are gone. What you saved stays, and works again when you switch it on.

| Feature | While it is off |
| --- | --- |
| Replies | The selected connection writes, also if an adaptive profile is set |
| Adaptive profiles in a stack | Their fallback is used |
| World Info entries with a condition | Only their keywords activate them |
| Group chats | The order set in **Fallback order** is used |
| Character expressions | The default expression is shown |
| Quick Replies with a condition | They are not executed automatically |

If you switch off **Connection Profiles** instead, decisions still work, but nothing chooses the writer and no stack is used. The connection you set up by hand writes.
