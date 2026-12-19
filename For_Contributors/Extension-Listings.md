---
order: -21
icon: book
templating: false
route: /for-contributors/extension-listings/
---

# Extension Listings

A listing is the page of an extension in the [extension library](/extensions/index.md#extension-library). It says what the extension does, how to try it, and what people should know before they install it. A good listing helps people to find your extension and to trust it.

You can write a listing in two places:

- **In your extension**, as a file next to the `manifest.json`. SillyTavern shows it to everybody who has the extension, wherever they got it from.
- **In a list**, such as the [official list](https://github.com/SillyTavern/SillyTavern-Content). It is shown before people install the extension.

If both exist, the list counts, and your own file fills what the list leaves out. There is one exception: after people install the extension, they see your answers to [the six questions](#the-six-questions) instead of the ones from the list. Your file belongs to the version they have.

## Add a listing to your extension

Create a `listing.json` next to your `manifest.json`:

```json
{
    "description": "Rolls dice in your chat",
    "tags": ["games", "commands", "function-tools"],
    "icon": "fa-dice",
    "cover": "cover.webp",
    "keywords": ["dnd", "d20", "random"],
    "about": "Rolls standard dice or a custom formula. The model can also request rolls.",
    "steps": [
        "Select **Roll Dice** in the wand menu and choose a die, or send `/roll 1d20`."
    ],
    "notes": ["Manual rolls are not sent to the model."],
    "commands": ["/roll"],
    "touches": {
        "stated_by": "author",
        "version": "1.0.0",
        "network": "no",
        "cost": "no",
        "data": { "answer": "yes", "note": "Adds the result to the chat." },
        "tools": { "answer": "depends", "note": "Optional tool for rolling dice." },
        "code": "no",
        "plugin": "no"
    },
    "docs": "https://github.com/your/extension#readme"
}
```

Then name the file in your `manifest.json`:

```json
{
    "listing": "listing.json"
}
```

The file has to be inside the folder of your extension. Older versions of SillyTavern ignore this field.

## Fields

All fields are optional. Texts can use `**bold**` and `` `code` ``, and nothing else. Longer texts are cut off.

The texts are part of the interface. Write them short, neutral and factual: say what the extension does, without advertising and without talking to the reader.

| Field | Content | Limit |
| --- | --- | --- |
| `name` | Name of the extension. Without it, `display_name` from the manifest is used. | 100 characters |
| `description` | One sentence about what it does. | 500 characters |
| `tags` | Keys of [tags](#tags). | 20 |
| `icon` | Name of a free solid [Font Awesome](https://fontawesome.com/search?o=r&m=free&s=solid) icon. | |
| `cover` | The main picture. A screenshot of the extension at work is best, around 640 × 360 pixels. Without one, SillyTavern draws a cover. | |
| `cover_fit` | `"contain"` if the whole picture has to be visible, for example for a logo. | |
| `images` | More pictures, each with `src` and `caption`. | 10 |
| `keywords` | Other words people may search for. | 20, with 50 characters each |
| `about` | What it does, in one to three short sentences. | 3000 characters |
| `steps` | The shortest way to use it. | 20, with 500 characters each |
| `notes` | Requirements and limits. | 20, with 500 characters each |
| `commands` | Slash commands that it adds. | 100 |
| `touches` | What it does beyond its own settings. See [The six questions](#the-six-questions). | |
| `docs` | Address of the documentation. | |

Addresses of pictures are relative to the file they are in. Pictures from other servers are not loaded. SillyTavern downloads the pictures of a list together with the list, and then shows them from the browser. So nobody learns when people open the library, or what they look at.

## The six questions

People see the answers next to the **Install** button. Answer them from your code.

| Question | Answer `yes` if your extension |
| --- | --- |
| `network` | sends anything to a server, or loads anything from one. This includes extra requests to the model that the user is connected to. |
| `cost` | needs a key or an account, or makes requests that can cost money. |
| `data` | changes chats, characters, lorebooks or files. Its own settings do not count. |
| `tools` | gives the model [function tools](Function-Calling.md). |
| `code` | runs code that is not part of it, such as scripts from a server, from a message or from the user. |
| `plugin` | needs a [server plugin](Server-Plugins.md). |

An answer is `"yes"`, `"no"`, or an object with an `answer` and a `note`. Use `"depends"` if it is up to the settings, and explain it in the note. If you leave a question out, the page says that the answer is not known.

Set `version` to the version of your extension that the answers are for, and `stated_by` to `"author"`. It does not have to match every new version. Update it when the answers change.

!!!info
The answers are information for people. SillyTavern does not check or enforce them.
!!!

## Tags

| For what it is | Adds or uses |
| --- | --- |
| `memory`, `appearance`, `scenes`, `characters`, `audio`, `images`, `guidance`, `prompt`, `scripting`, `chats`, `connected`, `games` | `commands`, `macros`, `function-tools`, `wand-menu`, `changes-prompt`, `own-requests`, `world-info`, `interface-only` |

Choose two or three for what it is for, and all that fit for what it adds or uses. A tag that SillyTavern does not know is not shown. A list can add more tags.

## Publish your own list

Anybody can publish a list. People enter its address in the library under **Change** > **Custom list**. SillyTavern then uses only this list, and does not contact the official one.

A list is one JSON file on a web server that allows requests from other sites (CORS). A file in a public GitHub repository works, with its `raw.githubusercontent.com` address.

```json
{
    "name": "My list",
    "updated": "2027-01-31",
    "signals": "signals.json",
    "tags": {
        "weather": {
            "name": "Weather",
            "description": "Weather and forecasts",
            "group": "purpose",
            "color": "#005879",
            "color2": "#ffffff",
            "words": ["rain", "forecast"]
        }
    },
    "extensions": [
        {
            "id": "Extension-Weather",
            "name": "Weather",
            "description": "Gets the weather for any place",
            "url": "https://github.com/SillyTavern/Extension-Weather",
            "tags": ["weather", "commands"]
        }
    ]
}
```

- Only `extensions` is required, and each extension needs a `url`. This is the repository that SillyTavern installs. All [fields of a listing](#fields) can be added.
- `tags` adds your own tags, or changes the names and colors of the existing ones. `group` is `purpose` or `uses`. `color` is the background, and `color2` is the text.
- `signals` is the address of a second file with stars and dates, see below. Leave it out if you do not have one. SillyTavern never asks GitHub for these numbers.
- `former_urls` is for an extension whose repository was moved or renamed. It is an array with the old addresses. SillyTavern then still recognizes copies that were installed from there.
- Pictures and the signals file have to be on the same server as the list. A picture can have up to 2 MB, and all pictures together up to 50 MB.

Lists in the older format keep working. This is an array of assets, where extensions have `"type": "extension"`.

### Stars and dates

The signals file belongs to a list and can be updated on its own, for example once a day. The keys are the addresses of the repositories without `https://`.

```json
{
    "updated": "2027-01-31T04:23:00Z",
    "repositories": {
        "github.com/SillyTavern/Extension-Weather": {
            "stars": 12,
            "trend": 3,
            "changed": "2027-01-20T10:00:00Z",
            "version": "1.0.0",
            "release": { "tag": "1.0.0", "date": "2027-01-20T10:05:00Z" },
            "archived": false
        }
    }
}
```

`trend` is the number of stars gained in the last 30 days. `version` is the current version in the `manifest.json` of the extension. If it is newer than the version of the answers, the library shows it next to them. Leave out what you do not know. SillyTavern then shows nothing, instead of a wrong zero.
