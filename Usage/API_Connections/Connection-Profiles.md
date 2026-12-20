---
icon: paperclip
route: /usage/core-concepts/connection-profiles/
order: 100
---

# Connection Profiles

A Connection Profile saves an API, a model and the presets and templates that belong to it. Select a profile to use all of them at once. Profiles can also build on each other: a [partial profile](#partial-profiles) changes only a few settings of the profile below it.

## Accessing Connection Profiles

Connection Profiles is a built-in extension. Open **API Connections** (the plug icon). The top of the panel shows the profile in use, its model, whether it is connected, and its [stack](#stacks).

* Click a profile to use it. Favorites come first.
* Click a partial profile to apply it temporarily. Click its name in the card to disable or enable it.
* If you changed settings, the card lists them. **Save** saves them to the profile, if it contains these settings. **Save as partial profile** creates a new profile from them, and **Undo** reverts them.
* The **x** deselects the profile. Your current settings stay.

To disable the extension, open **Extensions** > **Manage extensions** and switch off **Connection Profiles**. SillyTavern then uses the current settings. Your profiles stay saved.

## What is Saved

Connection Profiles store the following selections.

### Common

* [API type, model and the server URL](/Usage/API_Connections/index.md)
* [Secret Key](/Usage/faq.md#where-are-my-api-keys-stored-why-cant-i-see-them)
* [Settings preset](/Usage/Common-Settings.md)
* [Start Reply With](/Usage/Prompts/advancedformatting.md#start-reply-with) (can be explicitly empty)
* [Custom Stopping Strings](/Usage/Prompts/advancedformatting.md#custom-stopping-strings) (can be explicitly empty)
* [Reasoning Formatting](/Usage/Prompts/reasoning.md#configuration)
* [Regex preset](/extensions/Regex.md#regex-presets)
* [Decision Model](/extensions/Decision-Models.md#switch-it-with-your-connection-profiles)

### Text Completion APIs

* [System Prompt and its state](/Usage/Prompts/advancedformatting.md#system-prompt)
* [Instruct Mode state and template](/Usage/Prompts/instructmode.md)
* [Context Template](/Usage/Prompts/advancedformatting.md#context-template)
* [Tokenizer](/Usage/Prompts/advancedformatting.md#tokenizer)

### Chat Completion APIs

* [Prompt Post-Processing](/Usage/API_Connections/openai.md#prompt-post-processing)
* [Additional Parameters](/Usage/API_Connections/openai.md#additional-parameters) (can be explicitly empty)
* Proxy preset

## Managing Connection Profiles

!!!info Note
Profiles save which preset or template is selected, not what is in it. Save your changes to presets and templates before you switch to another profile, or they are lost.
!!!

* To create a profile, set everything up and click **Save as new**. Choose what to include and enter a name. **A name should be unique.**
* Changes to your settings are not saved to the profile until you click **Save**.
* To discard changes, click **Undo**.
* If a setting of a profile can't be applied, an error is shown and the previous connection is restored.

Everything else is in the profile manager. Click **Manage profiles** to open it. On a narrow screen it shows one area at a time.

| Area | What it shows |
| --- | --- |
| Library | All profiles, with search and favorites. New, import, export and [**Organize profiles**](#share-a-connection) are here too |
| Profile | The profile you clicked in the library. Viewing it does not load it. **Use profile** does |
| Live setup | What is in use right now, and what has changed since the profile was loaded. Each change can be reverted |

The profile area has these tabs:

* **Stack**: the [partial profiles](#stacks) on top of the profile, and its [shared connection](#share-a-connection).
* **Settings**: what the profile changes, and where each value comes from. **Clears the setting** means that the profile empties it. **Unchanged** means that the profile does not touch it.
* **Compare**: the differences to the live setup or to another profile.
* **Usage**: the profiles, settings, groups and extensions that use the profile. Quick Replies and scripts use profiles by name and are not listed. Check them before you rename or delete a profile.

Full profiles do not save temperature, Top P, reasoning effort, response length, streaming, function calling or web search. These belong to the settings preset. A partial profile can change them.

### Export and import

An export file contains server addresses, models and names, but no API keys and no request headers. Select the keys again after the import. An import adds new profiles and does not replace any.

## Partial profiles

A partial profile contains only the settings you select, for example "Calm" with a low temperature and Top P.

1. Change the settings.
2. Click **Save as partial profile**. The settings you changed are already selected.
3. Enter a name.

**Available for** limits it to the selected profile. With other profiles, it is only found by searching, or under **More profiles** when you add it to a stack.

## Stacks

A stack is a list of partial profiles on top of a profile. Loading the profile loads its stack too. Profiles higher in the list take priority.

* **Add to stack** in the **Stack** tab saves a partial profile to the stack.
* **Apply temporarily** uses it without saving it to the stack. Temporary changes stay after a page reload, and end when you load a profile.
* Each entry can be enabled, disabled, moved and removed.
* The same partial profile can be on top of several profiles. If you edit it, it changes in all of them.

Each entry shows how much of it is in effect, such as "1 of 2 active". The rest is overridden by a profile higher in the list, or by a setting you changed by hand.

A [decision model](/extensions/Decision-Models.md#change-only-a-part-of-your-settings) can choose between partial profiles for each reply.

## Share a connection

Several profiles can use the same connection, so that a new server or key has to be entered only once. Choose **Use the connection of another profile** in the **Stack** tab. Its server, key and model are used, but not its preset or its stack. If both profiles use the same server, the profile keeps its own model.

**Organize profiles** in the library finds profiles with the same connection. You choose which of them share it, and can undo it. Profiles with another key, proxy or parameter are listed as separate, with the reason.

**Sort suggestions with a model** is optional. It shows what is sent before it sends anything, and can cost money. Profile names are only included if you select that.

## Another profile for one reply

Both work with Chat Completion profiles, and do not change the selected profile.

* **Next reply only** in the profile manager lets a profile write the next reply. The API panel shows it, and can cancel it.
* **Swipe with another profile** in the menu of the last reply generates one swipe. It also lists which profile wrote each swipe.

An [adaptive profile](/extensions/Decision-Models.md#let-a-decision-model-choose-the-writer) lets a decision model choose the profile for each reply.

## Slash Commands

| Command | Use |
| --- | --- |
| `/profile [name]` | Switches to a profile. Returns the name of the current profile if no name is given. `/profile <None>` deselects it |
| `/profile-create [name]` | Saves the current settings as a new profile |
| `/profile-update` | Saves the current settings to the selected profile |
| `/profile-list` | Returns the names of the full and partial profiles as a JSON list. `kind=adaptive` and `kind=decision` list the other kinds |
| `/profile-get [name]` | Returns a profile as a JSON object |
| `/profile-description profile=[name]` | Gets or sets the description of a profile |
| `/profile-duplicate [name]` | Duplicates a profile and returns the name of the copy |
| `/profile-delete [name]` | Deletes a profile that is not selected, without confirmation |
| `/profile-export`, `/profile-import` | Exports and imports profiles as JSON, without API keys |

### Partial profiles and stacks

```stscript
/profile-partial values={"temperature":0.3} Calm |
/profile-stack-add profile=Story Calm |
/profile-stack-toggle profile=Story state=off Calm
```

| Command | Use |
| --- | --- |
| `/profile-partial` | Creates or updates a partial profile. Without `values` and `settings`, it saves the changes made since the profile was loaded |
| `/profile-stack` | Returns the enabled profiles of the stack as a JSON list, from lowest to highest |
| `/profile-stack-add`, `/profile-stack-remove` | Adds a profile to the top of the stack, or removes it |
| `/profile-stack-toggle state=on` | Enables or disables a profile in the stack |
| `/profile-stack-move by=1` | Moves a profile up. Negative values move it down |
| `/profile-stack-choose` | Chooses a partial profile of an adaptive profile. `auto=true` lets the decision model choose again |
| `/profile-connection` | Gets or sets the shared connection of a profile |

Without `profile=` or `save=true`, the stack commands only change what is in use now. The change is lost when a profile is loaded. Moving or removing a saved profile requires `save=true`.
