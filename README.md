# Firefox MCP

English | [简体中文](README.zh-CN.md)

[![CI](https://github.com/LTHPKBTE/firefox-devtools-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/LTHPKBTE/firefox-devtools-mcp/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-blue.svg)](#license)

Model Context Protocol (MCP) server that lets AI agents control and inspect Firefox over WebDriver
BiDi, with tools for pages, snapshots, network, console, debugging, profiler, and Android.

> **Note**: Independent fork of [mozilla/firefox-mcp](https://github.com/mozilla/firefox-mcp)
> (formerly `mozilla/firefox-devtools-mcp`) with unlocked internal modules and prebuilt
> distributions. Not affiliated with Mozilla.

> **Security notice**: The recommended setup below (`--connect-existing`, `--tool-preset mozilla`,
> `--unrestricted-save-paths`, and the `stealth` patch) deliberately goes beyond the security
> design of upstream Mozilla builds: it exposes privileged browser APIs, your live profile data,
> unrestricted file writes, and hides the WebDriver flag. Read [SECURITY.md](SECURITY.md) before
> using it, and run it only against a profile and environment you are willing to expose.

---

## Fork Features

Compared to the upstream `@mozilla/firefox-mcp` package:

- **All-tools build**: `prefs`, `privileged`, `launch`, `bidi`, and `stealth` are compiled into
  the Mozilla build entry point (`src/index.moz.ts`). Upstream's public npm package strips these
  internal modules. This fork still defaults to the `basic` preset; pass `--tool-preset` or
  `--tools` to enable additional modules.
- **Built-in `stealth-cli`**: Binary patcher for `xul.dll` / `libxul.so` that makes
  `navigator.webdriver` return `false` while automation is active.
- **Prebuilt distributions**: GitHub Release tarballs, `.mcpb` bundles for Claude Desktop, and CI
  artifacts, requiring no npm account or local build.

This fork is distributed only through this repository's GitHub Releases and CI artifacts.
`@mozilla/firefox-mcp` and `@mozilla/firefox-devtools-mcp` on npm are published by upstream and do
not include the fork changes.

## Requirements

- **Node.js** 20.19.0 or later
- **Firefox** 153 or later installed locally
- Firefox is detected automatically on Windows; pass `--firefox-path` for a custom or portable
  installation

---

## Install

### Option A: Prebuilt tarball

Download the latest `firefox-mcp-vX.Y.Z.tar.gz` from
[Releases](https://github.com/LTHPKBTE/firefox-devtools-mcp/releases):

```bash
mkdir firefox-mcp && cd firefox-mcp
tar -xzf path/to/firefox-mcp-vX.Y.Z.tar.gz -C .
npm install --omit=dev
# Entry point: dist/index.js
```

### Option B: Claude Desktop bundle

Download `firefox-mcp-X.Y.Z.mcpb` from
[Releases](https://github.com/LTHPKBTE/firefox-devtools-mcp/releases) and install it in Claude
Desktop. The bundle contains the all-tools build.

### Option C: Build from source

```bash
git clone https://github.com/LTHPKBTE/firefox-devtools-mcp
cd firefox-devtools-mcp
npm install
npm run build:moz
# Entry point: dist.moz/index.js
```

`npm run build:moz` builds the all-tools bundle. `npm run build` builds the public entry point
used by the integration tests, and `npm run build:all` builds both.

### Option D: CI artifact

Every push to `main` uploads a build for that commit. Open the latest
[CI run](https://github.com/LTHPKBTE/firefox-devtools-mcp/actions/workflows/ci.yml), download the
`firefox-mcp-package` artifact, and unpack it. The layout matches the tarball above (`dist/`,
`package.json`, both READMEs, and licenses):

```bash
npm install --omit=dev
# Entry point: dist/index.js
```

## Client configuration

The server communicates over `stdio`. Replace `/path/to/dist/index.js` with the absolute path to
your local build or extracted release.

### JSON configuration

Claude Desktop, Cursor, Cline, and other MCP clients:

```json
{
  "mcpServers": {
    "firefox": {
      "command": "node",
      "args": [
        "/path/to/dist/index.js",
        "--connect-existing",
        "--tool-preset",
        "mozilla",
        "--unrestricted-save-paths"
      ]
    }
  }
}
```

The `firefox` server key prefixes tool names as `mcp__firefox__navigate_page`. If you already have
a manual configuration, you can keep your existing server key.

*Windows*: use forward slashes (`C:/tools/dist/index.js`) or escaped backslashes in paths.

### Claude Code (CLI)

```bash
claude mcp add firefox node /path/to/dist/index.js -- --auto-profile
```

### MCP Inspector

```bash
npx @modelcontextprotocol/inspector node /path/to/dist/index.js --headless --viewport 1280x720 --start-url https://example.com
```

Then try `list_pages`, `navigate_page`, `take_snapshot` followed by `click_by_uid` or
`fill_by_uid`, `list_network_requests`, `screenshot_page`, and `list_console_messages`.

---

## Core usage guides

### Connect to an existing Firefox

`--connect-existing` attaches the agent to a running browser session, including cookies, logins,
and open tabs.

1. To keep Firefox closer to a regular browsing profile, set
   `remote.prefs.recommended = false` in `about:config` or in the target profile's `user.js`.
   Firefox reads this setting only when starting with automation enabled; it does not apply
   retroactively to an already-running browser.
2. Start Firefox with both remote-control flags:
   - Standard mode:
     ```bash
     firefox --marionette --remote-debugging-port -p focusmanager.testmode=false
     ```
   - With browser chrome access (required for the `mozilla` preset):
     ```bash
     firefox --marionette --remote-debugging-port -p focusmanager.testmode=false --remote-allow-system-access
     ```
3. Start the server:
   ```bash
   node /path/to/dist/index.js --connect-existing --tool-preset mozilla --unrestricted-save-paths
   ```

Both `--marionette` and `--remote-debugging-port` are required: the server needs WebDriver Classic
for the session handshake and WebDriver BiDi for commands and events. If Firefox is already
running with the same profile, the command only opens another window and ignores the flags.

To keep everyday browsing separate, use a dedicated profile. Firefox runs one process per profile:

```bash
firefox -CreateProfile firefox-mcp
firefox -P firefox-mcp --marionette --remote-debugging-port
```

Call `close_firefox_session` when finished to release the connection without closing Firefox.
A `--connect-existing` session also disconnects after `--idle-timeout` seconds without tool
calls (1800 by default).

> **Warning**: Do not leave Marionette enabled during normal browsing. It sets
> `navigator.webdriver = true` and alters other browser fingerprint signals, which can trigger
> bot detection on sites protected by Cloudflare, Akamai, etc. Restart Firefox without the flags
> when finished, or apply the `stealth` patch below.

### Hiding the WebDriver flag (stealth)

`navigator.webdriver` is implemented in C++. `stealth-cli` patches the browser's shared library
(`xul.dll` on Windows, `libxul.so` on Linux) so the native getter returns `false` while Firefox is
under automation, backing up the original library first.

Run it from an elevated terminal with all browser processes using that installation closed. On
Windows, writing to a loaded library fails with a busy-file error.

```bash
# Check status
node dist/stealth-cli.js status

# Apply patch; accepts the executable or the install directory
node dist/stealth-cli.js patch --firefox-path "C:\Program Files\Mozilla Firefox"

# Restore the original library
node dist/stealth-cli.js restore --firefox-path "C:\Program Files\Mozilla Firefox"

# Remove backups that no longer belong to the installed build
node dist/stealth-cli.js prune --dry-run
node dist/stealth-cli.js prune
```

The commands above use the Release layout (`dist/`). In a local `build:moz` checkout, the bundle is
under `dist.moz/`. Inside an MCP session, the same operations are available as
`get_stealth_status`, `patch_navigator_webdriver`, and `restore_navigator_webdriver` from the
`stealth` module, which is part of the `all` preset.

Backups and records live under `~/.firefox-mcp/stealth/backups/`. A browser update replaces the
library and reports `unrecognized` until a signature exists for the new build; it never restores
an old library over a newer install. See [docs/stealth.md](docs/stealth.md) for the written bytes,
signature rules, record fields, and measured behavior.

### Firefox for Android

Use `--android-device` to automate Firefox on an attached Android device. Requires `adb` on your
`PATH`; geckodriver is managed automatically.

> **Warning**: Android mode wipes all data of the target app before every session. Tabs,
> history, bookmarks, passwords, cookies, and settings are lost. geckodriver runs
> `adb shell pm clear <package>` when creating the session, then uses its own temporary profile.
> Install a build dedicated to automation rather than automating your everyday mobile browser.

```bash
# List connected devices
adb devices

# Single connected device
node dist/index.js --android-device auto --android-wipe-app-data

# Target a specific device
node dist/index.js --android-device <serial> --android-wipe-app-data

# Use Firefox Nightly
node dist/index.js --android-device <serial> --android-package org.mozilla.fenix --android-wipe-app-data
```

Port forwarding between host and device is handled by geckodriver.

### Saving bulky output to disk

Several tools accept `saveTo` to write large results to a file instead of returning them inline.
See [docs/tools.md](docs/tools.md#tools-that-accept-saveto) for the list. `saveTo` accepts:

- a file path, relative to the current working directory or absolute within `~/.firefox-mcp/output`,
  creating parent directories as needed;
- an existing directory, where a timestamped file is generated;
- `true`, to generate a timestamped file under `~/.firefox-mcp/output/`.

The response returns the file path and byte size while writing the complete, untruncated data to
disk. Text tools also accept `preview` to return a character-limited excerpt inline.

```javascript
screenshot_page({ saveTo: "page.png" })
take_snapshot({ saveTo: true })
list_network_requests({ urlContains: "api", saveTo: "network.json" })
evaluate_script({ function: "() => performance.getEntries()", saveTo: true, preview: 2000 })
```

By default, save paths are restricted to the current working directory and `~/.firefox-mcp`.
Paths pointing into Firefox profiles, or into files the server reads back, are rejected.
`--unrestricted-save-paths` lifts these restrictions and lets the agent write anywhere the server
process can reach.

---

## CLI options

Flags and their environment-variable equivalents:

- `--firefox-path <path>`: absolute path to the Firefox binary.
- `--headless`: run without a window (`FIREFOX_HEADLESS=true`).
- `--viewport <WxH>`: initial window size, for example `1280x720`.
- `--auto-profile`: use a persistent profile under `~/.firefox-mcp/` (`AUTO_PROFILE=true`).
- `--profile-path <path>`: use a specific profile directory. Firefox runs in a
  `firefox_mcp_profile` subfolder marked with a `.firefox-mcp` file; pointing at a marked profile
  reuses it directly. Legacy `firefox_devtools_mcp_profile` folders and `.firefox-devtools-mcp`
  markers are still recognized and migrated.
- `--firefox-arg <arg>`: extra Firefox argument, repeatable.
- `--env KEY=VALUE`: environment variable for the launched Firefox process, repeatable.
- `--start-url <url>`: open this URL on start (`START_URL`).
- `--accept-insecure-certs`: ignore TLS errors (`ACCEPT_INSECURE_CERTS=true`).
- `--connect-existing`: attach to a running Firefox (`CONNECT_EXISTING=true`).
- `--marionette-port <port>`: Marionette port for existing sessions, default 2828 (`MARIONETTE_PORT`).
- `--idle-timeout <seconds>`: idle time before a `--connect-existing` session releases Firefox,
  default 1800 (`IDLE_TIMEOUT`). The next tool call reconnects.
- `--pref name=value`: set a Firefox preference at startup, repeatable.
- `--tool-preset <preset>`: `slim`, `basic` (default), `developer`, `mozilla`, `all`, or a path
  to a JSON file holding an array of module names or `{ "modules": [...] }` (`TOOL_PRESET`).
- `--tools <module...>`: explicit module list, overriding `--tool-preset`.
- `--enable-script`: deprecated, selects the `developer` preset (`ENABLE_SCRIPT=true`).
- `--enable-privileged-context`: deprecated, selects the `mozilla` preset
  (`ENABLE_PRIVILEGED_CONTEXT=true`).
- `--android-device <serial|auto>`: enable Android mode for the ADB device; omit the value or use
  `auto` to select the single connected device.
- `--android-wipe-app-data`: confirm that Android mode may wipe the target app
  (`ANDROID_WIPE_APP_DATA=true`); required with `--android-device`.
- `--android-package <package>`: Android package, default `org.mozilla.firefox`
  (`ANDROID_PACKAGE`). Other examples: `org.mozilla.firefox_beta`, `org.mozilla.fenix`.
- `--unrestricted-save-paths`: allow `saveTo` to write outside the default roots
  (`UNRESTRICTED_SAVE_PATHS=true`).
- `--log-file <path>`: write server logs to a file instead of stderr. Set `DEBUG=*` or
  `DEBUG=firefox-mcp` for verbose debug logs. Legacy `DEBUG=firefox-devtools` is also recognized.
- `--output-file <path>`: write Firefox stdout and stderr to a file instead of
  `~/.firefox-mcp/output/`.

### Tool modules and presets

Tools are grouped into modules. Select them with `--tool-preset` or an explicit `--tools` list.
When both are given, `--tools` wins.

- `slim`: minimum set to browse and interact with pages.
- `basic` (default): adds tools for regular browsing, including `evaluate_script`.
- `developer`: adds `debugging`, `network`, `console`, and `profiler`.
- `mozilla`: adds `launch`, `prefs`, `privileged`, and `bidi`.
- `all`: every module, including `stealth`.

See [docs/tools.md](docs/tools.md#modules-and-presets) for the module list and generated tool
reference. The default `basic` preset includes `evaluate_script`, which gives the agent arbitrary
JavaScript execution in page contexts. See [SECURITY.md](SECURITY.md#tool-modules-and-presets)
and use `--tool-preset slim` or an explicit `--tools` list to exclude it.

The fork's all-tools build includes modules that upstream reserves for its Mozilla-internal build.
`prefs` and `privileged` still require `MOZ_REMOTE_ALLOW_SYSTEM_ACCESS=1` in the launched browser.
The upstream public npm package omits these modules even when requested.

```bash
# Use the developer preset
node dist/index.js --tool-preset developer

# Enable only specific modules
node dist/index.js --tools pages network console
```

### Useful preferences (`--pref`)

- `remote.prefs.recommended=false`: skip Firefox's automation RecommendedPreferences and stay
  closer to a regular browser configuration.
- `remote.log.level=Trace`: verbose WebDriver protocol logs in Firefox and geckodriver.
- `dom.confirm_repost.testing.always_accept=false`: keep the resend POST prompt. The server sets
  this preference to `true` by default so reloading a POST page does not block the tab. It is not
  applied with `--connect-existing`.
- `app.update.disabledForTesting=false`: allow Firefox to update automatically. Updates may
  interrupt the session; also set `remote.prefs.recommended=false`.

## Development

```bash
npm install
npm run build:all
npm run typecheck
npm run test:run
```

Run only the unit suite with `npm run test:unit`. See [CONTRIBUTING.md](CONTRIBUTING.md) and
[docs/testing.md](docs/testing.md) for test layout and conventions, and
[docs/ci-and-release.md](docs/ci-and-release.md) for CI and release artifacts.

## Troubleshooting

- **Firefox binary not found**: pass `--firefox-path` with the executable path, for example
  `"/Applications/Firefox.app/Contents/MacOS/firefox"` on macOS.
- **First run is slow**: geckodriver sets up the session on launch; subsequent runs are faster.
- **Stale UIDs**: a UID stays valid until its element is removed or the page navigates. Take a
  fresh snapshot with `take_snapshot` when a UID tool reports it is gone.
- **Windows `-32000 Connection closed`**: wrap the command with `cmd /c`:
  ```json
  "command": "cmd",
  "args": ["/c", "node", "C:\\tools\\dist\\index.js"]
  ```
- **`stealth` reports `unrecognized` after a browser update**: the installed library is a new
  build with no matching signature yet. The updated browser library is already in place; a new
  signature entry is needed before patching again.

## Uninstall

1. Restore the browser library if `stealth` was applied:
   ```bash
   node dist/stealth-cli.js restore --firefox-path "/path/to/firefox"
   node dist/stealth-cli.js prune --dry-run
   node dist/stealth-cli.js prune
   ```
   `prune` keeps the backup belonging to the installed original library, so run `restore` first
   and remove `~/.firefox-mcp/stealth` manually if you do not want any backups left behind.
2. Remove the `firefox` block from the MCP client configuration, or run
   `claude mcp remove firefox`.
3. Delete the cloned or extracted repository directory and the server data directory:
   - Windows: `%USERPROFILE%\.firefox-mcp`
   - Linux/macOS: `~/.firefox-mcp`

Server data used to live in `~/.firefox-devtools-mcp`. On first start, the MCP server moves that
directory—including stealth backups and records—to `~/.firefox-mcp`. If the move cannot be
completed (for example, because a file is open), the legacy directory remains in use and the move
is retried on the next start. The standalone `stealth` command uses the new directory when it
exists and falls back to the legacy one otherwise.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for issue reporting, local development, and tests.

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE).
