---
label: Extensions
icon: plug
expanded: true
order: 35
route: /extensions/
---

# Extensions

SillyTavern comes with many extensions that can be enabled or disabled in the Extensions panel. Extensions can add new
features, change the behavior of existing features, or provide additional content for your AI to use. More extensions
can be found and installed in the [extension library](#extension-library).

## Extensions panel

To open or close the Extensions panel, choose **<i class="fa-solid fa-cubes fa-fw"></i> Extensions** in the top bar.

- **<i class="fa-solid fa-cubes"></i> Manage extensions**: Enable, disable, and update extensions. See [Manage installed extensions](#manage-installed-extensions)
- **<i class="fa-solid fa-book-open"></i> Browse extensions**: Find, install and learn about extensions. See [Extension library](#extension-library)
- **Download Assets**: Get characters, sounds, and other files from the SillyTavern repository
- **<i class="fa-solid fa-cloud-arrow-down"></i> Install extension**: Import a [third-party extension](#third-party-extensions) from a Git repository URL

## Extension library

The library shows all extensions in one place: the ones that come with SillyTavern, the ones you installed, and the ones you can download. Open it with **<i class="fa-solid fa-book-open"></i> Browse extensions** in the Extensions panel.

At first, you see only the extensions you already have. Press **Download list** to see the others.

### Find an extension

- **Search** by name, by what you want to do, or by a slash command such as `/roll`.
- Press a tag such as **Audio** or **Function tools** to see only extensions that fit.
- Sort by stars, by newest release, or by last change. **Trending** shows which extensions gained the most stars in the last 30 days.
- Switch between pictures and a compact list with the buttons next to the order.
- Press **Save** on an extension to find it again under **Saved**. Nobody else sees this.

Press an extension to read what it does, how to try it, and which commands it adds. The symbol next to its name shows if it is built in, made by the SillyTavern team, or made by somebody else.

### Before you install

Each page answers six questions: whether the extension sends or downloads data, requires a key or costs money, changes chats or files, adds function tools, runs additional code, or requires a server plugin. The page says who gave the answers, and for which version. The answers are a hint and can be outdated. They are not checked for every new version. A question without an answer is shown as not known.

!!!warning
The answers are information, not a limit. Every extension can read and change everything in SillyTavern, including your chats and settings. Being on the list does not mean that somebody checked the code. Install only extensions from people you trust.
!!!

Press **Install** to add the extension. You can use it right away.

### Manage installed extensions

Press **<i class="fa-solid fa-cubes"></i> Manage extensions** in the Extensions panel, or choose **Installed** in the library. Extensions that could not be loaded come first, with the reason. Extensions with an update come next.

- Use the switch next to an extension to enable or disable it. Built-in extensions have the same switch under **Built-in**.
- **Disable all** turns off all installed extensions. Built-in extensions stay on. **Restore** turns on the ones that **Disable all** turned off.
- Open the page of an extension to switch its branch, clean its data, or delete it. Administrators can also choose whether it is available to all users.

Most changes need a reload. Press **Reload** when you are done.

### Update extensions

The library checks for updates when you open **Installed** for the first time after loading SillyTavern. The check contacts the server that each extension was installed from, usually GitHub. Press **Update** next to an extension, or **Update all**, and then **Reload**.

To be told about updates, turn on **Notify on extension updates** in the Extensions panel. SillyTavern then checks once a day, when it is loaded, and shows which extensions have an update. It checks the extensions that are made for automatic updates, and those where you turned them on.

#### Automatic updates

When SillyTavern itself has a new version, it also updates extensions. Use **Update with SillyTavern** on the page of an extension to choose whether it is included. At first, this is set to what the author of the extension chose. Disabled extensions are not updated automatically. Extensions for all users are updated only for administrators.

To turn this off for all extensions, set [`extensions.autoUpdate`](../Administration/config-yaml.md) to `false`. The switch is then hidden.

### Choose where the list comes from

Press **Change** at the top of the library to choose a source:

- **Official list** has the extensions from the [official content repository](https://github.com/SillyTavern/SillyTavern-Content).
- **Custom list** uses the address you enter. SillyTavern then does not contact the official list.
- **No list** shows only the extensions you have.

The extensions you installed stay when you change the list. You can write [your own list](/For_Contributors/Extension-Listings.md#publish-your-own-list), too.

SillyTavern contacts a list only when you press **Download list** or **Refresh**. If you want, it can also get a new copy when you open the library, at most once a day. It downloads the list, its star counts and its pictures. It sends nothing about you or your extensions. The server of the list can see your IP address, as with every download. All of it stays in your browser, so opening the library contacts nobody, and it also works offline. If you do not want the pictures, turn off **Show pictures from the list**. When you turn it on again and the pictures are missing, they are downloaded then.

## Built-in extensions

These extensions are built into SillyTavern and do not need to be installed. They can be enabled or disabled in the Extensions panel. The extension library has a page with first steps for each of them.

:::callout
**[Chat Translation](Translation.md)**

Translate chat messages to a different language
:::

:::callout
**[Image Captioning](captioning.md)**

Generates text from images so your AI can "see" and respond to visual content in your conversations
:::

:::callout
**[Image Generation](Stable-Diffusion.md)**

Use local or cloud-based Stable Diffusion, FLUX or DALL-E APIs to generate images
:::

:::callout
**[Expression Images](Expression-Images.md)**

Images (aka 'sprites') of your AI character, shown next to or behind the chat window
:::

:::callout
**[Summarize](Summarize.md)**

Auto-summary of the chat history
:::

:::callout
**[Chat Vectorization](Chat-vectorization.md)**

Finds relevant messages from chat history and adds them into the context
:::

:::callout
**[Text To Speech](TTS.md)**

Voice narration for your chat messages via ElevenLabs, Silero, your system TTS, **[AllTalk](AllTalk.md)**, **[XTTS](XTTS.md)**, and more
:::

:::callout
**[Quick Reply](/For_Contributors/st-script.md#quick-replies-script-library-and-auto-execution)**

Reply to chat messages with a single click, run commands and STscripts, and more
:::

:::callout
**Token Counter**

Converts text into tokens and counts the number of tokens
:::

---

## Installable extensions

!!!tip
You **must** have git installed to download extensions. Follow the instructions on the [Git installation page](https://git-scm.com/downloads) if you don't have it installed.
!!!

Find and install these and more in the [extension library](#extension-library). Here is a selection.

!!!info Extensions are not Extras
The Extras project was discontinued in April 2024. You do not need to install Extras to use extensions.
!!!

:::callout
**[Blip](Blip.md)**

Animate the text of character messages with variable speed and play sound along the animation.
:::

:::callout
**[Dynamic Audio](Dynamic-Audio.md)**

Adds immersive background music and ambient sounds to your chats.
:::

:::callout
**[EmulatorJS](EmulatorJS.md)**

Play retro console games directly in SillyTavern chats.
:::

:::callout
**[Live2d](Live2d.md)**

Adds support for live2d models. Customizable expressions, animations and interactions.
:::

:::callout
**[Objective](Objective.md)**

Set an Objective for the AI to aim for during the chat.
:::

:::callout
**[RVC](RVC.md)**

Adds Realtime Voice Cloning capabilities to the Text-to-Speech module.
:::

:::callout
**[Speech Recognition](Speech-Recognition.md)**

Convert your speech to text using browser or extras.
:::

:::callout
**[VRM](VRM.md)**

Adds support for VRM models. Customizable expressions, animations and interactions.
:::

:::callout
**[Web Search](WebSearch.md)**

Adds web search results to LLM prompts.
:::

:::callout
**[Weather](https://github.com/SillyTavern/Extension-Weather)**

Provides weather information using one of the available weather APIs as a slash command or a function tool.
:::

:::callout
**[Chat Top Bar](https://github.com/SillyTavern/Extension-TopInfoBar)**

Adds a top bar to the chat window with shortcuts to quick actions.
:::

:::callout
**[Chess](https://github.com/SillyTavern/SillyTavern-Chess)**

Play the game of chess with the LLM.
:::

:::callout
**[Code Runner](https://github.com/SillyTavern/Extension-CodeRunner)**

Allows running JavaScript and STscript code from code blocks in chat.
:::

:::callout
**[D&D Dice](https://github.com/SillyTavern/Extension-Dice)**

A set of 7 classic D&D dice for all your dice rolling needs.
:::

:::callout
**[Duplicate Finder](https://github.com/SillyTavern/Extension-DupeFinder)**

Adds an ability to cluster characters by similarity groups to easily find duplicates.
:::

:::callout
**[Emoji Picker](https://github.com/SillyTavern/Extension-EmojiPicker)**

Adds a button to quickly insert emojis into a chat message.
:::

:::callout
**[Group Greetings](https://github.com/SillyTavern/Extension-GroupGreetings)**

Allows setting alternate greetings that are specific to group chats.
:::

:::callout
**[Group SendAs](https://github.com/SillyTavern/SillyTavern-GroupSendAs)**

Adds a button to quickly insert a /sendas command template for the selected group member.
:::

:::callout
**[HypeBot](https://github.com/SillyTavern/Extension-HypeBot)**

Show personalized suggestions based on your recent chats using the NovelAI's HypeBot engine. Requires an active NovelAI subscription.
:::

:::callout
**[Idle](https://github.com/SillyTavern/Extension-Idle)**

Adds "idle prompting" after the user has been idle for some time to organically continue the conversation.
:::

:::callout
**[Image Metadata Viewer](https://github.com/SillyTavern/Extension-ImageMetadataViewer)**

View metadata of enlarged images attached to a chat.
:::

:::callout
**[LaTeX](https://github.com/SillyTavern/Extension-LaTeX)**

Render LaTeX and AsciiMath formulas in chat messages.
:::

:::callout
**[Mermaid](https://github.com/SillyTavern/Extension-Mermaid)**

Adds Mermaid diagrams & flowcharts rendering to SillyTavern chats.
:::

:::callout
**[Notebook](https://github.com/SillyTavern/Extension-Notebook)**

Adds a place to store your notes. Supports rich text formatting.
:::

:::callout
**[Parameter Randomizer](https://github.com/SillyTavern/Extension-Randomizer)**

Adds ability to randomize API settings sliders with every generation.
:::

:::callout
**[Prome Visual Novel Extension](https://github.com/Bronya-Rand/Prome-VN-Extension)**

Enhances the current visual novel experience with more features (Focus Mode, Letterbox Mode, and more)!
:::

:::callout
**[Prompt Inspector](https://github.com/SillyTavern/Extension-PromptInspector)**

Adds an option to inspect and edit output prompts before sending them to the server.
:::

:::callout
**[Push Notifications](https://github.com/SillyTavern/SillyTavern-PushNotifications)**

Allows to receive push notifications for incoming chat messages.
:::

:::callout
**[Quick Persona](https://github.com/SillyTavern/Extension-QuickPersona)**

Adds a dropdown menu for selecting user personas from the chat bar.
:::

:::callout
**[RSS](https://github.com/SillyTavern/Extension-RSS)**

Gets the latest news from RSS feeds as a slash command or a function tool.
:::

:::callout
**[Screen Share](https://github.com/SillyTavern/Extension-ScreenShare)**

Provides the screen image for multimodal models when you send a message.
:::

:::callout
**[Silence Player](https://github.com/SillyTavern/Extension-Silence)**

Adds a silence audio player to the extensions menu. Can help if the browser tab is being killed in a background.
:::

:::callout
**[Timelines](https://github.com/SillyTavern/SillyTavern-Timelines)**

Adds a timeline navigation to the chat history.
:::

:::callout
**[Variable Viewer](https://github.com/LenAnderson/SillyTavern-Variable-Viewer)**

Easy way to view and modify variables.
:::

:::callout
**[WebLLM](https://github.com/SillyTavern/Extension-WebLLM)**

Provides an interface for extensions to use language models directly in the browser.
:::

## Third-party extensions

!!!danger
Using third-party extensions can have unintended side effects and may pose security risks. 
Always make sure you trust the source before importing an extension via **<i class="fa-solid fa-cloud-arrow-down"></i> Install extension**. 
We are not responsible for any damage caused by third-party extensions.
!!!

To install a third-party extension, go to the **<i class="fa-solid fa-cubes"></i> Extensions** => **<i class="fa-solid fa-cloud-arrow-down"></i> Install Extension** menu and paste the URL of the extension repository. Optionally, specify the branch and (in [multi-user](../Administration/multi-user.md) scenarios) the installation target: all users or just the current user. The extension will be downloaded and loaded automatically.
