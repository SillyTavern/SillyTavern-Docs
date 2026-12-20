---
order: -10
icon: code-review
route: /for-contributors/function-calling/
---

# Function Calling

Function Calling allows adding dynamic functionality to your extensions by letting the LLM use structured data that you then can use to trigger a specific functionality of the extension.

Users choose in the [Tools menu](/Usage/Tools/index.md) which tools the model gets and whether a tool has to ask first.

## Example use cases

1. Query external APIs for additional information (news, weather, web search, etc.).
2. Perform calculations or conversions based on user input.
3. Store and recall important memories or facts, including RAG and database queries.
4. Introduce true randomness into the conversation (dice rolls, coin flips, etc.).

## Officially supported extensions using function calling

1. [Image Generation](/extensions/Stable-Diffusion.md) (built-in) - generate images based on user prompts.
2. [Web Search](/extensions/WebSearch.md) - trigger a web search for a query.
3. [RSS](https://github.com/SillyTavern/Extension-RSS/) - fetch the latest news from RSS feeds.
4. [Weather](https://github.com/SillyTavern/Extension-Weather) - fetch the weather information from weather APIs.
5. [D&D Dice](https://github.com/SillyTavern/Extension-Dice) - roll dice for D&D games.

## Prerequisites and limitations

1. This feature is only available for Chat Completion API, supported by the following sources: Custom (OpenAI-compatible), AI/ML API, AI21, Azure OpenAI, Chutes, Claude, Cloudflare Workers AI, Cohere, CometAPI, DeepSeek, Electron Hub, Fireworks, Google AI Studio, Google Vertex AI, Groq, MiniMax, MistralAI, Moonshot (Kimi), NanoGPT, OpenAI, OpenRouter, Pollinations, SiliconFlow, xAI (Grok), and Z.AI (GLM).
2. Text Completion APIs don't support function calls, but some locally-hosted backends like Ollama and TabbyAPI may run in Custom OpenAI-compatible mode under Chat Completion.
3. The support for function calling must be explicitly allowed by the user first. This is done by enabling the "Enable function calling" option in the AI Response Configuration panel.
4. There is no guarantee that an LLM will perform any function calls at all. Most of them require an explicit "activation" through the prompt (e.g., the user asking to "Roll a dice", "Get the weather", etc.).
5. Not all prompts can trigger a tool call. Continuations, impersonation, background ('quiet') prompts are not allowed to trigger a tool call. They can still use past successful tool calls in their responses.
6. Certain models may not support function calling, even if the API source does. Please refer to your API provider's documentation for details on which models support function calling.
7. On OpenAI and Azure OpenAI, function calling is not available for GPT-6 Astra, GPT-6.1 Sol and GPT-6.1 Terra. GPT-6 Sol and GPT-6 Luna only support it with [Reasoning Effort](/Usage/Prompts/reasoning.md#reasoning-effort) set to "Minimum".

## Tool calling recursion limit

To prevent infinite loops of tool calls, there is a recursion limit (default: 5 rounds). If the LLM keeps calling tools repeatedly, execution will stop after the limit is reached. You can adjust this limit in the AI response configuration settings, next to the "Enable function calling" option.

## Interleaved Thinking

When using tool calling with a [reasoning model](../Usage/Prompts/reasoning.md), you can leverage reasoning returned together with tool-call requests to maintain interleaved thinking context. For some models, this is necessary to ensure consistency and preserve important details between tool calls.

Choose one of the following settings in the AI response configuration:

- Disabled: No reasoning context is included in tool-call requests. Highest compatibility, default setting.
- Since Last User Message: Include reasoning for any tool turns that happened after the latest user message.
- Active Tool Chain: Include reasoning only while still inside the current unresolved tool loop; once a normal assistant reply is produced, old tool-chain reasoning is no longer resent.

## How to make a function tool

### Check if the feature is supported

Use `isToolCallingSupported()` from `SillyTavern.getContext()` to check if the current API supports function tool calling and if it's enabled in the settings:

```js
const { isToolCallingSupported } = SillyTavern.getContext();

if (isToolCallingSupported()) {
    console.log('Function tool calling is supported');
}
```

You can also check whether tool calls can be performed for a specific generation type. Continuations, impersonation, and background ('quiet') prompts are not allowed to trigger tool calls:

```js
const { canPerformToolCalls } = SillyTavern.getContext();

if (canPerformToolCalls('normal')) {
    console.log('Can perform tool calls for this generation');
}
```

### Register a function tool

Use `registerFunctionTool()` from `SillyTavern.getContext()` to register a tool. The tool definition follows the [JSON Schema](https://json-schema.org/) format for its parameters:

```js
const { registerFunctionTool } = SillyTavern.getContext();

registerFunctionTool({
    name: 'get_weather',
    displayName: 'Get Weather',
    description: 'Get the current weather for a given location',
    parameters: {
        $schema: 'http://json-schema.org/draft-04/schema#',
        type: 'object',
        properties: {
            location: {
                type: 'string',
                description: 'The city name, e.g. "London"',
            },
            unit: {
                type: 'string',
                enum: ['celsius', 'fahrenheit'],
                description: 'Temperature unit',
            },
        },
        required: ['location'],
    },
    action: async ({ location, unit }) => {
        // Perform your logic here (API calls, computations, etc.)
        const data = await fetchWeatherData(location, unit);
        return JSON.stringify(data);
    },
    formatMessage: ({ location }) => `Checking weather for ${location}...`,
    shouldRegister: () => isWeatherFeatureEnabled(),
    stealth: false,
});
```

### Registration fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique identifier for the tool. If two tools have the same name, the one that was registered last is used, so start it with the name of your extension |
| `displayName` | No | User-friendly display name shown in the UI |
| `description` | Yes | Description sent to the LLM to explain what the tool does and when to use it |
| `parameters` | Yes | JSON Schema defining the tool's input parameters |
| `action` | Yes | Function called when the LLM invokes the tool. Receives the parsed parameters as an object, and [what the call can use](#what-the-action-can-use) as a second argument. Can be async. Must return a string result (non-string values will be JSON-stringified) or a [`ToolResult`](#show-images-files-or-html). |
| `formatMessage` | No | Function returning the text that the line of the tool call shows while the tool runs. |
| `shouldRegister` | No | Function returning a boolean; if `false`, the tool is excluded from the current request. If not provided, the tool is registered for every prompt. |
| `stealth` | No | If `true`, the tool call result is not recorded to visible chat history and no follow-up generation is triggered |

### What the action can use

The second argument of `action` is an object with these properties:

| Property | Description |
|----------|-------------|
| `ask` | Asks the user a question and waits for the answer |
| `askForm` | Asks for several things at once, or to open a page |
| `signal` | An [`AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) that aborts when the user stops the reply. Pass it to `fetch` to cancel your requests |
| `toolCallId` | ID of the call, or `null` if the model did not make it |

### Ask the user something

`ask` shows a question in the message while the reply waits:

```js
action: async ({ city }, { ask, signal }) => {
    const unit = await ask({
        question: `Which unit do you want for ${city}?`,
        options: [
            { value: 'celsius', label: 'Celsius' },
            { value: 'fahrenheit', label: 'Fahrenheit', description: 'Used in the United States' },
        ],
    });
    if (unit === null) {
        return 'The user did not want to choose a unit.';
    }
    const response = await fetch(getWeatherUrl(city, unit), { signal });
    return await response.text();
},
```

| Field | Description |
|-------|-------------|
| `question` | What the user is asked |
| `options` | What the user can pick: strings, or objects with `value`, `label` and `description`. Without options, the user gets a text field |
| `multiple` | If `true`, the user can pick several options |
| `freeText` | If `true`, the user can also write an own answer next to the options |
| `placeholder` | Hint inside the text field |

You get the `value` of the picked option or the text of the user. With `multiple`, you get an array. If the user skips the question, you get `null`. If the user stops the reply, `ask` throws and your tool ends.

Use `askForm` if you need more than one answer:

```js
const { action, content } = await askForm({
    message: 'Where do you want to go?',
    fields: [
        { name: 'city', type: 'text', label: 'City', required: true },
        { name: 'days', type: 'number', label: 'Days', value: 3, limits: { min: 1, max: 14 } },
        { name: 'how', type: 'choice', label: 'How', options: [{ value: 'train', label: 'Train' }, { value: 'ship', label: 'Ship' }] },
        { name: 'hotel', type: 'boolean', label: 'Find a hotel too' },
    ],
});
if (action === 'accept') {
    console.log(content.city, content.days);
}
```

| Field property | Description |
|----------------|-------------|
| `name` | Name of the value in `content` |
| `type` | `text`, `number`, `boolean` or `choice` |
| `label`, `description` | Texts for the user |
| `required` | If `true`, the user has to answer it |
| `value` | Answer to start with |
| `options`, `multiple`, `freeText` | For `choice`, the same as for `ask` |
| `placeholder`, `inputType`, `limits` | Hint, type and attributes of the input |

`action` is `decline` if the user skips the question. Fields without an answer are missing in `content`. Set `url` instead of `fields` to ask the user to open a page.

### Show images, files or HTML

Return a `ToolResult` to show more than the line of the tool call. The model gets the text, the user also sees the blocks:

```js
const { ToolResult } = SillyTavern.getContext().tools;

return new ToolResult('A map of the harbour.', {
    blocks: [{ type: 'image', url: '/user/images/map.png', title: 'Harbour' }],
});
```

| Block | Description |
|-------|-------------|
| `{ type: 'image', url, title }` | An image. If the model can see images and the user allows sending them, it gets the image too |
| `{ type: 'file', url, name, size }` | A file to download. Upload it to `/api/files/upload` first. Only addresses that start with `/user/files/` work. The size is in bytes |
| `{ type: 'html', html }` | HTML. It is sanitized like the HTML in messages |

### Unregister a function tool

To deactivate a function tool, call `unregisterFunctionTool()` with the tool's name:

```js
const { unregisterFunctionTool } = SillyTavern.getContext();

unregisterFunctionTool('get_weather');
```

## Bring skills with your extension

An extension can also bring [skills](/Usage/Tools/skills.md), which tell the model how to do a task. Put each one into its own folder with a `SKILL.md` in the [Agent Skills](https://agentskills.io/) format, and name the folders in your `manifest.json`:

```json
{
    "display_name": "Harbour",
    "js": "index.js",
    "skills": ["skills/tide-tables"]
}
```

The skills are on by default, like the tools of your extension, and have its name next to them in the Tools menu. The user can turn them off. They are gone when your extension is disabled. Their scripts follow the same rules as all others: they do not run unless the user allowed scripts in `config.yaml`.

Tools and skills go well together: the tool does the work, and the skill tells the model when and how to use it.

## Bring MCP connections with your extension

If your extension works together with an [MCP server](/Usage/Tools/mcp.md#add-a-connection), name it in your `manifest.json`. Then the user does not have to enter its address:

```json
{
    "display_name": "Harbour",
    "js": "index.js",
    "mcp_servers": {
        "tides": {
            "name": "Tide tables",
            "url": "https://tides.example.com/mcp",
            "login": "key"
        }
    }
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `url` | Yes | Address of the server |
| `name` | No | Name in the Tools menu. Default: the key of the entry |
| `login` | No | How to log in: `auto` (default), `key` or `client`. These are the [kinds of login](/Usage/Tools/mcp.md#add-a-connection) in the menu |
| `client_id`, `scope` | No | ID of your app at the login server, and the rights to ask for |

The connection is off until the user turns it on, and its tools ask first. The user can enter a key or sign in, but not change the address. Never put a key or secret into the manifest, everybody can read it.

If an update of your extension leads to another server, the user has to log in again. Extensions cannot bring servers that are programs, because those would run on the computer of the user.

## Tips and tricks

1. Tool calls are saved with the message they belong to. Click the line of a tool call to see its parameters and result. If that is not desirable, set `stealth: true` when registering the tool.
2. To stylize or hide tool calls with custom CSS, target the `tool_calls` class, e.g. `.tool_calls { display: none; }`. Chats from older versions have separate messages for tool calls, which have the `toolCall` class: `.mes.toolCall { opacity: 0.5; }`.
3. Write clear, specific descriptions for your tools — the LLM uses these to decide when and how to call them. Include guidance on when the tool should be used.
4. Keep the parameter schema simple and well-documented. Each property's `description` helps the LLM fill in the correct values.
5. Tool calls have a recursion limit (default: 5 rounds). If the LLM keeps calling tools repeatedly, execution will stop after the limit is reached.
