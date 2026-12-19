---
icon: cpu
route: /administration/config-yaml/
---

# Configuration File

!!!warning Disclaimer

This documentation may be obsolete, incomplete, or incorrect. Please refer to the [default config.yaml](https://github.com/SillyTavern/SillyTavern/blob/release/default/config.yaml) in your installation for the most up-to-date list of settings.

**WARNING: DO NOT EDIT THE DEFAULT CONFIG DIRECTLY. THIS WON'T HAVE ANY POSITIVE EFFECT. EDIT ITS COPY IN THE REPOSITORY ROOT INSTEAD.**
!!!

`config.yaml` is the main configuration file for the SillyTavern server which you can find in the repository root directory after [completing the installation](/Installation/index.md) and running the server for the first time. It is a YAML file that contains various settings, such as network, security, and backend-specific options. **The changes made to this file will take effect after restarting the server.**

New settings that are added upstream are automatically populated with default values when restarting the server after [updating the repository](/Installation/Updating/index.md). You can then modify these settings as needed. To add missing settings before startup, run the `npm run init` script.

For nested settings, dot notation is used to indicate the hierarchy. For example, `protocol.ipv6: false` refers to the `ipv6` setting under the `protocol` section with a value of `false`.

```yaml
protocol:
  ipv6: false
```

## Command-Line Arguments

You can pass command-line arguments when starting the SillyTavern server to override some settings in [config.yaml](../Administration/config-yaml.md).

### Examples

```shell
node server.js --port 8000 --listen false
# or
npm run start -- --port 8000 --listen false
# or (Windows only)
Start.bat --port 8000 --listen false
```

### Supported arguments

!!!tip
None of the arguments are required. If you don't provide them, SillyTavern will use the settings in `config.yaml`.
!!!

| Option                          | Description                                                          | Type     |
|---------------------------------|----------------------------------------------------------------------|----------|
| `--version`                     | Shows the version number                                             | boolean  |
| `--global`                      | Forces the use of system-wide paths for application data             | boolean  |
| `--configPath`                  | Overrides the path to the config.yaml file (standalone mode only)    | string   |
| `--dataRoot`                    | Sets the root directory for data storage (standalone mode only)      | string   |
| `--port`                        | Sets the port under which SillyTavern will run                       | number   |
| `--listen`                      | Makes SillyTavern listen on all network interfaces                   | boolean  |
| `--whitelist`                   | Enables whitelist mode                                               | boolean  |
| `--basicAuthMode`               | Enables basic authentication                                         | boolean  |
| `--enableIPv4`                  | Enables the IPv4 protocol (`true`, `false` or `auto`)                | string   |
| `--enableIPv6`                  | Enables the IPv6 protocol (`true`, `false` or `auto`)                | string   |
| `--listenAddressIPv4`           | Specifies the IPv4 address to listen on                              | string   |
| `--listenAddressIPv6`           | Specifies the IPv6 address to listen on                              | string   |
| `--dnsPreferIPv6`               | Prefers IPv6 for DNS                                                 | boolean  |
| `--enableKeepAlive`             | Enables HTTP/HTTPS keep-alive                                        | boolean  |
| `--heartbeatInterval`           | Sets the heartbeat file interval in seconds (0 to disable)           | number   |
| `--ssl`                         | Enables SSL                                                          | boolean  |
| `--certPath`                    | Sets the path to your certificate file                               | string   |
| `--keyPath`                     | Sets the path to your private key file                               | string   |
| `--keyPassphrase`               | Sets the passphrase for your private key                             | string   |
| `--browserLaunchEnabled`        | Automatically launches SillyTavern in the browser                    | boolean  |
| `--browserLaunchHostname`       | Sets the browser launch hostname                                     | string   |
| `--browserLaunchPort`           | Overrides the port for browser launch                                | string   |
| `--browserLaunchAvoidLocalhost` | Avoids using 'localhost' for browser launch in auto mode             | boolean  |
| `--corsProxy`                   | Enables the CORS proxy                                               | boolean  |
| `--requestProxyEnabled`         | Enables the use of a proxy for outgoing requests                     | boolean  |
| `--requestProxyUrl`             | Sets the request proxy URL (HTTP or SOCKS protocols)                 | string   |
| `--requestProxyBypass`          | Sets the request proxy bypass list (space-separated list of hosts)   | array    |
| `--disableCsrf`                 | Disables CSRF protection (NOT RECOMMENDED)                           | boolean  |

## Environment Variables

Configuration may also be set via environment variables, which will override the values in the `config.yaml` file.

The environment variables should be prefixed with `SILLYTAVERN_` and use uppercase letters for the setting names. For example, the `dataRoot` setting can be overridden with the `SILLYTAVERN_DATAROOT` environment variable.

The nested settings should be separated by underscores. For example, `protocol.ipv6` can be overridden with the `SILLYTAVERN_PROTOCOL_IPV6` environment variable.

!!!warning
Configurations that expect arrays or objects should be JSON-stringified. For example, to override the `whitelist` setting with the `SILLYTAVERN_WHITELIST` environment variable, you should set it as a JSON string: `SILLYTAVERN_WHITELIST='["127.0.0.1", "::1"]'`.
!!!

If you are using Node.js v20 or later, you can also store environment variables in a `.env` file and pass it to the server with the `--env-file` flag. For example, to use the `.env` file located in the repository root, you can start the server with the following command:

```bash
node --env-file=.env server.js
```

Alternatively, pass the environment variables directly via the command line:

```bash
SILLYTAVERN_LISTEN=true SILLYTAVERN_PORT=8000 node server.js
```

See more about using environment variables in the [Node.js documentation](https://nodejs.org/en/learn/command-line/how-to-read-environment-variables-from-nodejs).

## Data Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `dataRoot` | Root directory for user data storage (standalone mode only) | `./data` | Any valid directory path |
| `skipContentCheck` | Skip checks for new default content | `false` | `true`, `false` |
| `enableDownloadableTokenizers` | Enable on-demand tokenizer downloads | `true` | `true`, `false` |
| `whitelistImportDomains` | List of trusted domains for importing web-hosted character cards and assets. Redirects are only followed to domains on this list | `["cdn.discordapp.com", "files.catbox.moe", "raw.githubusercontent.com"]` | Array of strings |

## Logging Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|------------------|
| `logging.minLogLevel` | Minimum log level to display in the terminal | `0` (DEBUG) | (DEBUG = 0, INFO = 1, WARN = 2, ERROR = 3) |
| `logging.enableAccessLog` | Write server access logs to a file and the console | `true` | `true`, `false` |

## [Network Configuration](/Administration/remote-connections.md)

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `listen` | Enable listening for incoming connections | `false` | `true`, `false` |
| `port` | Server listening port | `8000` | Any valid port number (1-65535) |
| `heartbeatInterval` | Interval in seconds to write a heartbeat file for Docker healthchecks. Set to 0 to disable | `0` | `0` (disabled), positive integer |
| `protocol.ipv4` | Enable listening on the IPv4 protocol | `true` | `true`, `false`, `auto` |
| `protocol.ipv6` | Enable listening on the IPv6 protocol | `false` | `true`, `false`, `auto` |
| `listenAddress.ipv4` | Listen on a specific IPv4 address | `0.0.0.0` | Valid IPv4 address |
| `listenAddress.ipv6` | Listen on a specific IPv6 address | `'[::]'` | Valid IPv6 address |
| `dnsPreferIPv6` | Prefer IPv6 for DNS resolution | `false` | `true`, `false` |
| `enableKeepAlive` | Enable HTTP/HTTPS keep-alive globally | `false` | `true`, `false` |

## SSL Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|------------------|
| `ssl.enabled` | Enable SSL/TLS encryption and HTTPS protocol | `false` | `true`, `false` |
| `ssl.keyPath` | Path to SSL private key (relative to the server directory) | `"./certs/privkey.pem"` | Valid file path |
| `ssl.certPath` | Path to SSL certificate (relative to the server directory) | `"./certs/cert.pem"` | Valid file path |
| `ssl.keyPassphrase` | Passphrase for the SSL private key. Leave empty if not required | `""` | Any string |

## Security Configuration

### IP Whitelisting

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `whitelistMode` | Enable IP whitelist filtering | `true` | `true`, `false` |
| `enableForwardedWhitelist` | Check forwarded headers for whitelisted IPs. Headers are defined in the [Forwarded Headers Configuration](#forwarded-headers-configuration) section | `true` | `true`, `false` |
| `whitelist` | List of allowed IP addresses | `["::1", "127.0.0.1"]` | Array of valid IP addresses |
| `whitelistDockerHosts` | Automatically whitelist Docker host IPs | `true` | `true`, `false` |

### Forwarded Headers Configuration

!!!
Adjust which headers are used to determine the real IPs for features like IP whitelisting, rate limiting and access logging.

Only change if you are sure that you use a correctly configured [reverse proxy](./reverse-proxying.md), otherwise this may lead to IP spoofing.
!!!

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `forwardedHeaders.xRealIp` | Use the `X-Real-IP` header for client IP detection | `true` | `true`, `false` |
| `forwardedHeaders.xForwardedFor` | Use the `X-Forwarded-For` header for client IP detection | `true` | `true`, `false` |
| `forwardedHeaders.cfConnectingIp` | Use the `CF-Connecting-IP` header for client IP detection | `false` | `true`, `false` |
| `forwardedHeaders.requireTrustedProxy` | Only read the headers above from requests sent by one of the `trustedProxies` | `true` | `true`, `false` |
| `forwardedHeaders.trustedProxies` | IP addresses of your reverse proxies | `["::1", "127.0.0.1"]` | Array of valid IP addresses, CIDR ranges, or wildcard patterns. `["*"]` trusts every sender |

A reverse proxy on the same machine works without changes. If your proxy runs on another machine or in another container, add its address to `forwardedHeaders.trustedProxies`. Until then its headers are not used for rate limiting and access logging, and the server console names the address once. With several proxies in a row, list all of them: the client is the last address in `X-Forwarded-For` that is not one of your proxies.

The IP whitelist is stricter on purpose: with `enableForwardedWhitelist`, a request is also blocked when its headers name an address outside the whitelist, whoever sent it.

### Private Address Whitelisting

!!!
This is an additional layer of security to prevent Server-Side Request Forgery (SSRF) attacks, performing whitelist checks against server-side HTTP requests that resolve to private IP addresses. When enabled, [private network ranges](./remote-connections.md#what-is-considered-a-private-address) will be blocked, unless explicitly allowed in the `privateAddressWhitelist.allowedRanges` setting.

**By default (`auto`) the filter turns on when the server listens on the network or user accounts are enabled, and stays off for a local single-user setup.** Before this setting was called `mode`, it was `privateAddressWhitelist.enabled` and off by default; existing configs are switched to `auto` once on update.
!!!

In Docker, `auto` also allows the host (`host.docker.internal`) and the networks of the container, so that backends on the host or in another container of the same network keep working. This does not include the networks of the host itself if the container uses `network_mode: host`. Set `mode` to `true` to allow only the addresses in `allowedRanges`.

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `privateAddressWhitelist.mode` | When to filter private addresses: `auto` turns it on for listen mode or user accounts | `auto` | `auto`, `true`, `false` |
| `privateAddressWhitelist.allowUnresolvedHosts` | Allow requests to hosts that cannot be resolved | `false` | `true`, `false` |
| `privateAddressWhitelist.allowedRanges` | List of allowed private IP addresses and CIDR ranges | `['127.0.0.0/8', '::1/128']` | Array of valid IP addresses and CIDR ranges |
| `privateAddressWhitelist.log.blockedRequests` | Log blocked requests that resolve to private IP addresses | `true` | `true`, `false` |
| `privateAddressWhitelist.log.allowedRequests` | Log allowed requests that resolve to private IP addresses | `false` | `true`, `false` |

### Host Whitelisting

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `hostWhitelist.enabled` | Enable host whitelisting | `false` | `true`, `false` |
| `hostWhitelist.scan` | Log incoming requests from untrusted hosts | `true` | `true`, `false` |
| `hostWhitelist.hosts` | List of trusted hostnames | `[]` | Array of valid hostnames |

### Security Overrides

!!!danger
**DISABLING SECURITY MEASURES IS HIGHLY DISCOURAGED. PLEASE MAKE SURE YOU UNDERSTAND WHAT YOU ARE DOING BEFORE MAKING CHANGES.**
!!!

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|------------------|
| `allowKeysExposure` | Allow unmasked API key exposure in the UI | `false` | `true`, `false` |
| `disableCsrfProtection` | Disable CSRF protection (not recommended) | `false` | `true`, `false` |
| `securityOverride` | Disable startup security checks (not recommended) | `false` | `true`, `false` |

## [User Authentication](/Administration/multi-user.md)

!!!tip
Rate limiting is applied by default to both basic auth and user account login attempts. You can adjust the limits in the [Rate Limiting Configuration](#rate-limiting-configuration) section.

If using basic auth behind a tunneled connection (e.g., Cloudflare Tunnel), make sure to adjust the [rate limiting settings](#rate-limiting-configuration) and [IP address detection](#forwarded-headers-configuration) accordingly to prevent lockouts.
!!!

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `basicAuthMode` | Enable basic authentication | `false` | `true`, `false` |
| `basicAuthUser.username` | Basic auth username | `"user"` | Any string |
| `basicAuthUser.password` | Basic auth password | `"password"` | Any string |
| `enableUserAccounts` | Enable multi-user mode | `false` | `true`, `false` |
| `enableDiscreetLogin` | Hide the user list on the login screen | `false` | `true`, `false` |
| `sessionTimeout` | User session timeout in seconds. With a positive number, a session ends after this time without activity. An open SillyTavern tab keeps it active | `-1` (disabled) | Any number (-1 to disable, 0 for browser close, >0 for timeout) |
| `perUserBasicAuth` | Use account credentials for basic auth | `false` | `true`, `false` |

### SSO Auto-Login

!!!warning
Inadequately securing an SSO flow can lead to unauthorized access. Make sure to properly configure trusted proxies and test your setup before enabling SSO. If you are unsure about the security implications, it is recommended to keep SSO auto-login disabled and resort to other authentication methods instead.
!!!

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|------------------|
| `sso.trustedProxies` | List of trusted proxy IPs for SSO authentication | `["::1", "127.0.0.1"]` | Array of valid IP addresses, CIDR ranges, or wildcard patterns |
| `sso.autheliaAuth` | Enable Authelia-based auto-login. See: [SSO](/Administration/sso.md) | `false` | `true`, `false` |
| `sso.authentikAuth` | Enable Authentik-based auto-login. See: [SSO](/Administration/sso.md) | `false` | `true`, `false` |

## Rate Limiting Configuration

!!!tip
To disable rate limiting for a specific route, set the limit to `0`.

For example, to disable login rate limiting, set `rateLimiting.accountsLoginMaxAttempts` to `0`.
!!!

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|------------------|
| `rateLimiting.preferRealIpHeader` | Use IP from headers configured in the [Forwarded Headers Configuration](#forwarded-headers-configuration) instead of the socket IP for rate limiting | `false` | `true`, `false` |
| `rateLimiting.accountsLoginMaxAttempts` | Maximum login attempts for user accounts before temporary lockout (1 minute) | `5` | Any positive integer, or `0` |
| `rateLimiting.accountsRecoverMaxAttempts` | Maximum password recovery attempts before temporary lockout (5 minutes) | `5` | Any positive integer, or `0` |
| `rateLimiting.accountsResetMaxAttempts` | Maximum account reset attempts before temporary lockout (5 minutes) | `5` | Any positive integer, or `0` |
| `rateLimiting.basicAuthMaxAttempts` | Maximum basic auth attempts before temporary lockout (1 minute) | `5` | Any positive integer, or `0` |

## Request Proxy Configuration

!!!warning
Request proxying conflicts with the private address whitelist feature. If you enable both, only the requests that bypass the proxy will be checked against the private address whitelist, while the proxied requests will not be checked at all. If unsure, disabling the request proxy is recommended.
!!!

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `requestProxy.enabled` | Enable proxy for outgoing requests | `false` | `true`, `false` |
| `requestProxy.url` | Proxy server URL | `null` | Valid proxy URL (e.g., `"socks5://username:password@example.com:1080"`) |
| `requestProxy.bypass` | Hosts to bypass the proxy | `["localhost", "127.0.0.1"]` | Array of hostnames/IPs |

## CORS Proxy Configuration

!!!warning
An enabled CORS proxy may be required by some extensions. It is not required by any built-in features.

Enabling a CORS proxy without proper security measures (e.g., IP, host, and private address whitelists) can lead to SSRF vulnerabilities. Make sure to configure the whitelists accordingly if you enable this feature, and only enable it if you trust the extensions that require it.
!!!

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `enableCorsProxy` | Enable CORS proxy middleware | `false` | `true`, `false` |

!!!info For extension developers
Requests through `/proxy/` other than `GET` need the CSRF token, like all other requests to the SillyTavern server. Use `getRequestHeaders()` from the context. The token is not passed on to the target.

```js
const { getRequestHeaders } = SillyTavern.getContext();
await fetch('/proxy/https://example.com/api', { method: 'POST', headers: getRequestHeaders(), body: JSON.stringify(data) });
```
!!!

## CORS Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `cors.enabled` | Enable or disable CORS middleware | `true` | `true`, `false` |
| `cors.origin` | Allowed origins. `"null"` matches the default browser file origin | `["null"]` | `"*"` (any origin), array of allowed origins |
| `cors.methods` | Allowed HTTP methods | `["OPTIONS"]` | Array of HTTP methods |
| `cors.allowedHeaders` | Allowed request headers | `[]` | Array of header names |
| `cors.exposedHeaders` | Exposed response headers | `[]` | Array of header names |
| `cors.credentials` | Allow credentials (cookies, authorization headers) | `false` | `true`, `false` |
| `cors.maxAge` | Preflight cache max age in seconds | `null` | `null`, positive integer |

## Browser Launch Configuration

> Previously known as "Autorun" settings.

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `browserLaunch.enabled` | Open the browser automatically on server startup | `true` | `true`, `false` |
| `browserLaunch.browser` | Browser to use for opening the URL | `"default"` | `"default"`, `"chrome"`, `"firefox"`, `"edge"`, `"brave"` |
| `browserLaunch.hostname` | Override the hostname for browser launch | `"auto"` | `"auto"`, any valid hostname (e.g., `"localhost"`, `"st.example.com"`) |
| `browserLaunch.port` | Override the port for browser launch | `-1` | `-1` (use server port), any valid port number |
| `browserLaunch.avoidLocalhost` | Avoid using 'localhost' in the launch URL | `false` | `true`, `false` |

## Performance Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|------------------|
| `performance.lazyLoadCharacters` | Lazy-load character data | `false` | `true`, `false` |
| `performance.useDiskCache` | Enable disk caching for character cards | `true` | `true`, `false` |
| `performance.memoryCacheCapacity` | Maximum memory cache capacity | `100mb` | Human-readable size (e.g., `100mb`, `1gb`) |
| `performance.requestCompression.enabled` | Enable gzip compression for client requests with large payloads (e.g. settings or chat saves) | `false` | `true`, `false` |
| `performance.requestCompression.minPayloadSize` | Minimum payload size to trigger compression. Set to 0 to compress all requests regardless of size | `256kb` | Human-readable size (e.g., `256kb`, `1mb`) |
| `performance.requestCompression.maxPayloadSize` | Hard upper payload size limit for compression. Set to 0 to allow compression of any size | `8mb` | Human-readable size (e.g., `8mb`, `16mb`) |
| `performance.requestCompression.timeout` | Timeout for request compression in milliseconds | `4000` | Positive integer |

## Cache Buster Configuration

!!!warning
Requires localhost or a domain with HTTPS, otherwise will not work!
!!!

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|------------------|
| `cacheBuster.enabled` | Clear browser cache on first load or after uploading image files | `false` | `true`, `false` |
| `cacheBuster.userAgentPattern` | Only clear the cache for user agents matching the specified regex pattern. Example: `'firefox'` (case-insensitive). | `''` | Any valid regex string |

## Thumbnailing Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `thumbnails.enabled` | Enable thumbnail generation | `true` | `true`, `false` |
| `thumbnails.quality` | JPEG thumbnail quality | `95` | 0-100 |
| `thumbnails.format` | Image format for thumbnails | `jpg` | `jpg`, `png` |
| `thumbnails.dimensions.bg` | Background thumbnails size | `[160, 90]` | Array of two numbers (width, height) |
| `thumbnails.dimensions.avatar` | Avatar thumbnails size | `[96, 144]` |  Array of two numbers (width, height) |
| `thumbnails.dimensions.persona` | Persona thumbnails size | `[96, 144]` |  Array of two numbers (width, height) |

## Upload Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `uploads.maxFileSizeMb` | Maximum size of a single uploaded file in megabytes (character cards, images, archives, audio). Larger uploads are rejected with a `413` error | `500` | Positive number, `0` for no limit |

## Backup Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `backups.common.numberOfBackups` | Number of backups to keep | `50` | Any positive integer |
| `backups.chat.enabled` | Enable automatic chat backups | `true` | `true`, `false` |
| `backups.chat.checkIntegrity` | Verify integrity of chat files before saving | `true` | `true`, `false` |
| `backups.chat.throttleInterval` | Backup throttle interval (ms) | `10000` | Any positive integer |
| `backups.chat.maxTotalBackups` | Maximum total chat backups to keep | `-1` | Any positive integer or -1 |
| `backups.allowFullDataBackup` | Allow users to create a full backup archive of their data | `true` | `true`, `false` |

## [Extensions Configuration](/extensions/index.md)

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `extensions.enabled` | Enable UI extensions | `true` | `true`, `false` |
| `extensions.autoUpdate` | Auto-update extensions (if enabled by the extension manifest) | `true` | `true`, `false` |
| `extensions.models.autoDownload` | Enable automatic model downloads | `true` | `true`, `false` |
| `extensions.models.classification` | HuggingFace model ID for classification | `"Cohee/distilbert-base-uncased-go-emotions-onnx"` | Valid model ID |
| `extensions.models.captioning` | HuggingFace model ID for image captioning | `"Xenova/vit-gpt2-image-captioning"` | Valid model ID |
| `extensions.models.embedding` | HuggingFace model ID for embeddings | `"Cohee/jina-embeddings-v2-base-en"` | Valid model ID |
| `extensions.models.speechToText` | HuggingFace model ID for speech-to-text | `"Xenova/whisper-small"` | Valid model ID |
| `extensions.models.textToSpeech` | HuggingFace model ID for text-to-speech | `"Xenova/speecht5_tts"` | Valid model ID |

## MCP Configuration

See [MCP servers](/Usage/Tools/mcp.md) for how to connect to MCP servers.

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `mcp.allowLocalPrograms` | Allow admins to add MCP servers that run as programs on this computer, with the rights of SillyTavern. Servers with a web address work without this | `false` | `true`, `false` |

## Skills Configuration

See [Skills](/Usage/Tools/skills.md) for how to add and use them.

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `skills.allowScripts` | Allow admins to run skill scripts, and code written by the model, on this computer. They run with the rights of SillyTavern, without a sandbox | `false` | `true`, `false` |
| `skills.allowFolders` | Allow admins to add skills from folders on this computer | `true` | `true`, `false` |

## [Server Plugins](/For_Contributors/Server-Plugins.md)

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `enableServerPlugins` | Enable server-side plugins | `false` | `true`, `false` |
| `enableServerPluginsAutoUpdate` | Attempt to automatically update server plugins on startup | `true` | `true`, `false` |

## Git Configuration

!!! Git backends explained

1. `auto` - prefer system binary, falling back to integrated
2. `system` - system git binary using [simple-git](https://www.npmjs.com/package/simple-git)
3. `builtin` - integrated engine using [isomorphic-git](https://www.npmjs.com/package/isomorphic-git)
!!!

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `git.backend` | Git backend for plugin/extension repository operations | `auto` | `auto`, `system`, `builtin` |

## [API Integration Settings](/Usage/API_Connections/index.md)

### Request Header Overrides

`requestOverrides` sets custom request headers for certain hosts. It applies to the KoboldAI and Text Completion APIs. Default: `[]`. Include the port in the host if it is not 80 or 443.

```yaml
requestOverrides:
  - hosts:
      - 127.0.0.1:5001
    headers:
      X-Custom-Header: value
```

### OpenAI Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `promptPlaceholder` | Default message for empty prompts | `"[Start a new chat]"` | Any string |
| `openai.randomizeUserId` | Randomize the user ID for API calls | `false` | `true`, `false` |
| `openai.captionSystemPrompt` | System message for caption completion | `""` | Any string |

### MistralAI Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `mistral.enablePrefix` | Enable reply prefilling. **The prefix will be echoed in the response** | `false` | `true`, `false` |

### Ollama Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `ollama.keepAlive` | Model keep-alive duration (seconds) | `-1` | `-1` (indefinite), `0` (immediate unload), positive integer |
| `ollama.batchSize` | Controls the "num_batch" (batch size) parameter of the generation request | `-1` | `-1` (model default), positive integer |

### Claude Configuration

!!!warning **IMPORTANT!**

Use with caution and only when the prompt prefix is static and doesn't change between requests. \{\{random\}\} macro, lorebooks, vectors, summaries, etc. will likely invalidate the cache and you'll just waste money on cache misses. The provider may have a minimum prompt size requirement for caching. Behavior may be unpredictable and no guarantees can or will be made, please review the API documentation.

See: [Prompt Caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
!!!

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `claude.enableSystemPromptCache` | Enable system prompt caching | `false` | `true`, `false` |
| `claude.cachingAtDepth` | Enable message history caching. Also applies to Claude models on OpenRouter, Electron Hub and NanoGPT (NanoGPT since 1.20.0) | `-1` | `-1` (disabled), `0` or positive integer |
| `claude.extendedTTL` | Use 1h TTL instead of the default 5m. Note that this also increases the cost of the request. | `false` | `true`, `false` |
| `claude.enableAdaptiveThinking` | Enables adaptive thinking for supported models (Opus 4.6+). Disable to enforce legacy thinking mode (with thinking budget). See: [Adaptive Thinking](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking) | `false` | `true`, `false` |

### Google Gemini Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `gemini.apiVersion` | API endpoint version (AI Studio only) | `v1beta` | `v1beta`, `v1alpha` |
| `gemini.thoughtSignatures` | Adds thought signatures to requests (if available). Only for Gemini 3 and above | `true` | `true`, `false` |
| `gemini.enableSystemPromptCache` | Enables caching of the system prompt (OpenRouter only) | `false` | `true`, `false` |
| `gemini.image.personGeneration` | See: <https://ai.google.dev/gemini-api/docs/imagen#imagen-configuration> | `allow_adult` | `dont_allow`, `allow_adult`, `allow_all` |

### NanoGPT Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `nanogpt.useDirectApi` | Use the [direct API host](https://docs.nano-gpt.com/api-reference/miscellaneous/api-hosts) for larger requests and longer inference. Keep it off on IPv6-only networks | `false` | `true`, `false` |

### DeepL Configuration

| Setting | Description | Default | Permitted Values |
|---------|-------------|---------|-----------------|
| `deepl.formality` | Translation formality level | `"default"` | `"default"`, `"more"`, `"less"`, `"prefer_more"`, `"prefer_less"` |
