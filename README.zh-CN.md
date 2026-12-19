# Firefox MCP

[English](README.md) | 简体中文

[![CI](https://github.com/LTHPKBTE/firefox-devtools-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/LTHPKBTE/firefox-devtools-mcp/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-blue.svg)](#许可)

通过 WebDriver BiDi 让 AI Agent 控制并调试 Firefox 的 Model Context Protocol（MCP）服务器，提供页面、
快照、网络、控制台、调试、性能分析和 Android 相关工具。

> **说明**：本项目是 [mozilla/firefox-mcp](https://github.com/mozilla/firefox-mcp)（原名
> `mozilla/firefox-devtools-mcp`）的独立 Fork，解锁了内部模块并提供预构建发行包。非 Mozilla
> 官方仓库。

> **安全提示**：下面的推荐配置（`--connect-existing`、`--tool-preset mozilla`、
> `--unrestricted-save-paths` 以及 `stealth` 补丁）有意超出了上游 Mozilla 构建的安全限制：它会暴露
> 浏览器特权 API、真实配置文件数据，允许无限制的文件写入，并隐藏 WebDriver 标志。使用前请阅读
> [SECURITY.md](SECURITY.md)，且仅在你明确愿意暴露的配置文件和环境中使用。

---

## Fork 特性

与上游 npm 包 `@mozilla/firefox-mcp` 相比：

- **全工具集构建**：`prefs`、`privileged`、`launch`、`bidi` 和 `stealth` 都编译进了 Mozilla 版入口
  （`src/index.moz.ts`），而上游公开 npm 包会移除这些内部模块。本 Fork 默认预设仍是 `basic`，可
  通过 `--tool-preset` 或 `--tools` 启用更多模块。
- **内置 `stealth-cli`**：用于给 `xul.dll` / `libxul.so` 打二进制补丁，使自动化会话期间的
  `navigator.webdriver` 返回 `false`。
- **预构建分发**：提供 GitHub Release 压缩包、Claude Desktop 用的 `.mcpb` 包以及 CI 制品，无需 npm
  账号或本地构建即可安装。

本 Fork 仅通过当前仓库的 GitHub Releases 和 CI 制品分发。npm 上的 `@mozilla/firefox-mcp` 与
`@mozilla/firefox-devtools-mcp` 由上游发布，不包含本 Fork 的改动。

## 环境要求

- **Node.js** 20.19.0 或更高版本
- 本地已安装 **Firefox** 153 或更高版本
- Windows 上会自动探测 Firefox；自定义或便携版安装请传入 `--firefox-path`

---

## 安装

### 方式 A：预构建压缩包

从 [Releases](https://github.com/LTHPKBTE/firefox-devtools-mcp/releases) 下载最新的
`firefox-mcp-vX.Y.Z.tar.gz`：

```bash
mkdir firefox-mcp && cd firefox-mcp
tar -xzf path/to/firefox-mcp-vX.Y.Z.tar.gz -C .
npm install --omit=dev
# 入口：dist/index.js
```

### 方式 B：Claude Desktop 包

从 [Releases](https://github.com/LTHPKBTE/firefox-devtools-mcp/releases) 下载
`firefox-mcp-X.Y.Z.mcpb` 并在 Claude Desktop 中安装。该包包含全工具集构建。

### 方式 C：从源码构建

```bash
git clone https://github.com/LTHPKBTE/firefox-devtools-mcp
cd firefox-devtools-mcp
npm install
npm run build:moz
# 入口：dist.moz/index.js
```

`npm run build:moz` 构建全工具集包；`npm run build` 构建集成测试使用的公开入口；`npm run build:all`
同时构建两者。

### 方式 D：CI 制品

每次推送到 `main` 都会上传对应提交的构建产物。打开最新的
[CI 运行](https://github.com/LTHPKBTE/firefox-devtools-mcp/actions/workflows/ci.yml)，下载
`firefox-mcp-package` 制品并解压。目录结构与上面的压缩包一致（`dist/`、`package.json`、中英文
README 与许可证）：

```bash
npm install --omit=dev
# 入口：dist/index.js
```

## 客户端配置

服务器通过 `stdio` 通信。请将 `/path/to/dist/index.js` 替换为本地构建或解压后的绝对路径。

### JSON 配置

适用于 Claude Desktop、Cursor、Cline 等 MCP 客户端：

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

配置中的 `firefox` 键名对应 `mcp__firefox__navigate_page` 这类工具前缀。如果已有手动配置，保留
原来的键名即可。

*Windows*：路径使用正斜杠（`C:/tools/dist/index.js`）或转义后的反斜杠。

### Claude Code（命令行）

```bash
claude mcp add firefox node /path/to/dist/index.js -- --auto-profile
```

### MCP Inspector

```bash
npx @modelcontextprotocol/inspector node /path/to/dist/index.js --headless --viewport 1280x720 --start-url https://example.com
```

随后可以尝试 `list_pages`、`navigate_page`，用 `take_snapshot` 配合 `click_by_uid` 或
`fill_by_uid`，以及 `list_network_requests`、`screenshot_page` 和 `list_console_messages`。

---

## 核心使用指南

### 连接已有的 Firefox

`--connect-existing` 让 Agent 接入正在运行的浏览器会话，包括 Cookie、登录状态和已打开的标签页。

1. 如需让 Firefox 更接近日常浏览环境，可以在目标配置文件的 `about:config` 或 `user.js` 中设置
   `remote.prefs.recommended = false`。该选项仅在 Firefox 带自动化参数启动时读取，不会对已经在
   运行的浏览器生效。
2. 同时带上两个远程控制参数启动 Firefox：
   - 标准模式：
     ```bash
     firefox --marionette --remote-debugging-port -p focusmanager.testmode=false
     ```
   - 允许访问浏览器 chrome（`mozilla` 预设需要此权限）：
     ```bash
     firefox --marionette --remote-debugging-port -p focusmanager.testmode=false --remote-allow-system-access
     ```
3. 启动服务器：
   ```bash
   node /path/to/dist/index.js --connect-existing --tool-preset mozilla --unrestricted-save-paths
   ```

`--marionette` 与 `--remote-debugging-port` 缺一不可：服务器需要 WebDriver Classic 完成会话握手，
并使用 WebDriver BiDi 收发命令和事件。如果 Firefox 已经用同一配置文件运行，上述命令只会打开新窗口，
两个参数会被忽略。

使用专用配置文件可以把日常浏览与自动化隔离开来。Firefox 每个配置文件只能运行一个进程：

```bash
firefox -CreateProfile firefox-mcp
firefox -P firefox-mcp --marionette --remote-debugging-port
```

完成后调用 `close_firefox_session` 释放连接，浏览器本身不会被关闭。`--connect-existing` 会话在
连续 `--idle-timeout` 秒没有工具调用后也会自动断开（默认 1800 秒）。

> **警告**：日常浏览时请勿开启 Marionette。它会设置 `navigator.webdriver = true` 并改变其他
> 浏览器指纹信号，可能触发 Cloudflare、Akamai 等站点的机器人检测。结束后请去掉参数重启 Firefox，
> 或使用下面的 `stealth` 补丁。

### 隐藏 WebDriver 标志（stealth）

`navigator.webdriver` 由 C++ 实现。`stealth-cli` 会修改浏览器共享库（Windows 为 `xul.dll`，Linux
为 `libxul.so`），让原生 getter 在 Firefox 处于自动化状态时返回 `false`，并在修改前备份原文件。

请使用管理员或 root 终端运行，并先关闭所有正在使用该安装目录的浏览器进程。在 Windows 上，写入正被
加载的库文件会报文件被占用错误。

```bash
# 查看状态
node dist/stealth-cli.js status

# 应用补丁，可传浏览器可执行文件或安装目录
node dist/stealth-cli.js patch --firefox-path "C:\Program Files\Mozilla Firefox"

# 恢复原始库文件
node dist/stealth-cli.js restore --firefox-path "C:\Program Files\Mozilla Firefox"

# 清理不再属于当前安装版本的备份
node dist/stealth-cli.js prune --dry-run
node dist/stealth-cli.js prune
```

上面的命令对应 Release 目录结构（`dist/`）；本地用 `build:moz` 构建时产物在 `dist.moz/`。在 MCP
会话中，同样的功能作为 `stealth` 模块的 `get_stealth_status`、`patch_navigator_webdriver` 和
`restore_navigator_webdriver` 提供，该模块包含在 `all` 预设中。

备份与记录保存在 `~/.firefox-mcp/stealth/backups/`。浏览器更新会覆盖库文件，在新版本加入对应签名
前状态会显示为 `unrecognized`，工具不会把旧库覆盖回新版本。写入的字节、签名规则、记录字段和实测行为
见 [docs/stealth.md](docs/stealth.md)。

### Firefox for Android

使用 `--android-device` 通过 ADB 控制已连接 Android 设备上的 Firefox。需要 `PATH` 中有 `adb`；
geckodriver 由工具自动管理。

> **警告**：Android 模式会在每个会话前清空目标应用的全部数据，标签页、历史、书签、密码、Cookie
> 和设置都会丢失。geckodriver 创建会话时会执行 `adb shell pm clear <package>`，随后使用自己的
> 临时配置文件。请安装专用于自动化的版本，不要直接拿日常使用的手机浏览器来跑自动化。

```bash
# 列出已连接设备
adb devices

# 只有一个已连接设备
node dist/index.js --android-device auto --android-wipe-app-data

# 指定设备
node dist/index.js --android-device <serial> --android-wipe-app-data

# 使用 Firefox Nightly
node dist/index.js --android-device <serial> --android-package org.mozilla.fenix --android-wipe-app-data
```

主机与设备之间的端口转发由 geckodriver 自动处理。

### 将大体积输出写入磁盘

多个工具支持 `saveTo` 参数，将较大的结果写入文件而不是直接返回进上下文。支持该参数的工具清单见
[docs/tools.md](docs/tools.md#tools-that-accept-saveto)。`saveTo` 支持三种写法：

- 文件路径：相对于当前工作目录，或位于 `~/.firefox-mcp/output` 内的绝对路径，需要时会自动创建父目录；
- 已有目录：在其中生成带时间戳的文件；
- `true`：在 `~/.firefox-mcp/output/` 下生成带时间戳的文件。

工具会返回保存路径和字节数，写入磁盘的始终是完整、未截断的数据。输出文本的工具还支持 `preview`
参数，可在返回路径的同时附带指定字符数的内容预览。

```javascript
screenshot_page({ saveTo: "page.png" })
take_snapshot({ saveTo: true })
list_network_requests({ urlContains: "api", saveTo: "network.json" })
evaluate_script({ function: "() => performance.getEntries()", saveTo: true, preview: 2000 })
```

默认只允许写入当前工作目录和 `~/.firefox-mcp`；写入 Firefox 配置目录，或写入服务器会读回的文件，
都会被拒绝。`--unrestricted-save-paths` 会解除这些限制，允许 Agent 写入服务器进程有权限访问的任意
位置。

---

## 命令行选项

参数及其对应的环境变量：

- `--firefox-path <path>`：Firefox 可执行文件的绝对路径。
- `--headless`：无窗口运行（`FIREFOX_HEADLESS=true`）。
- `--viewport <WxH>`：初始窗口大小，例如 `1280x720`。
- `--auto-profile`：使用 `~/.firefox-mcp/` 下的持久化配置文件（`AUTO_PROFILE=true`）。
- `--profile-path <path>`：使用指定配置目录。Firefox 会在名为 `firefox_mcp_profile` 且带
  `.firefox-mcp` 标记的子目录中运行；直接指向已有标记的配置目录则会复用该目录。旧的
  `firefox_devtools_mcp_profile` 目录和 `.firefox-devtools-mcp` 标记仍可识别并自动迁移。
- `--firefox-arg <arg>`：额外的 Firefox 启动参数，可重复指定。
- `--env KEY=VALUE`：传给所启动 Firefox 进程的环境变量，可重复指定。
- `--start-url <url>`：启动时打开该 URL（`START_URL`）。
- `--accept-insecure-certs`：忽略 TLS 证书错误（`ACCEPT_INSECURE_CERTS=true`）。
- `--connect-existing`：连接到正在运行的 Firefox（`CONNECT_EXISTING=true`）。
- `--marionette-port <port>`：已有会话的 Marionette 端口，默认 2828（`MARIONETTE_PORT`）。
- `--idle-timeout <seconds>`：`--connect-existing` 会话释放 Firefox 前的空闲秒数，默认 1800
  （`IDLE_TIMEOUT`）。下一次调用工具时会自动重连。
- `--pref name=value`：启动时设置 Firefox 首选项，可重复指定。
- `--tool-preset <preset>`：`slim`、`basic`（默认）、`developer`、`mozilla`、`all`，或指向 JSON
  文件的路径；文件内容为模块名数组或 `{ "modules": [...] }`（`TOOL_PRESET`）。
- `--tools <module...>`：显式指定模块列表，会覆盖 `--tool-preset`。
- `--enable-script`：已弃用，等效于选择 `developer` 预设（`ENABLE_SCRIPT=true`）。
- `--enable-privileged-context`：已弃用，等效于选择 `mozilla` 预设
  （`ENABLE_PRIVILEGED_CONTEXT=true`）。
- `--android-device <serial|auto>`：为指定 ADB 设备启用 Android 模式；省略值或使用 `auto` 会选中
  唯一已连接的设备。
- `--android-wipe-app-data`：确认允许 Android 模式清空目标应用数据
  （`ANDROID_WIPE_APP_DATA=true`）；与 `--android-device` 搭配使用且为必填项。
- `--android-package <package>`：Android 包名，默认 `org.mozilla.firefox`（`ANDROID_PACKAGE`），
  其他示例：`org.mozilla.firefox_beta`、`org.mozilla.fenix`。
- `--unrestricted-save-paths`：允许 `saveTo` 写入默认根目录之外的位置
  （`UNRESTRICTED_SAVE_PATHS=true`）。
- `--log-file <path>`：将服务器日志写入文件而非 stderr。设置 `DEBUG=*` 或 `DEBUG=firefox-mcp`
  可输出详细调试日志；旧的 `DEBUG=firefox-devtools` 仍被识别。
- `--output-file <path>`：将 Firefox 的 stdout 和 stderr 写入指定文件，默认写入
  `~/.firefox-mcp/output/`。

### 工具模块与预设

工具按模块分组，可通过 `--tool-preset` 或显式的 `--tools` 列表选择。两者同时指定时以 `--tools`
为准。

- `slim`：浏览和操作页面的最小工具集。
- `basic`（默认）：增加日常浏览工具，包含 `evaluate_script`。
- `developer`：增加 `debugging`、`network`、`console` 和 `profiler`。
- `mozilla`：增加 `launch`、`prefs`、`privileged` 和 `bidi`。
- `all`：全部模块，包含 `stealth`。

模块清单与自动生成的工具参考见 [docs/tools.md](docs/tools.md#modules-and-presets)。默认的 `basic`
预设包含 `evaluate_script`，Agent 因此可以在页面上下文中执行任意 JavaScript。相关风险说明见
[SECURITY.md](SECURITY.md#tool-modules-and-presets)，不需要时可用 `--tool-preset slim` 或显式的
`--tools` 列表将其排除。

本 Fork 的全工具集构建包含上游仅保留给 Mozilla 内部构建的模块。`prefs` 与 `privileged` 仍要求所
启动的浏览器设置了 `MOZ_REMOTE_ALLOW_SYSTEM_ACCESS=1`。上游公开 npm 包即使在参数中请求这些模块也
会忽略。

```bash
# 使用 developer 预设
node dist/index.js --tool-preset developer

# 只启用指定模块
node dist/index.js --tools pages network console
```

### 常用首选项（`--pref`）

- `remote.prefs.recommended=false`：跳过 Firefox 自动化的 RecommendedPreferences，更贴近日常
  浏览器配置。
- `remote.log.level=Trace`：在 Firefox 与 geckodriver 中输出详细的 WebDriver 协议日志。
- `dom.confirm_repost.testing.always_accept=false`：保留重发 POST 数据的确认弹窗。服务器默认将
  该项设为 `true`，以免刷新 POST 页面时卡住标签页。使用 `--connect-existing` 时不会应用该项。
- `app.update.disabledForTesting=false`：允许 Firefox 自动更新。更新可能会中断当前会话；通常需
  配合 `remote.prefs.recommended=false` 使用。

## 开发

```bash
npm install
npm run build:all
npm run typecheck
npm run test:run
```

仅运行单元测试使用 `npm run test:unit`。测试结构与约定见 [CONTRIBUTING.md](CONTRIBUTING.md) 和
[docs/testing.md](docs/testing.md)，CI 与发布制品说明见
[docs/ci-and-release.md](docs/ci-and-release.md)。

## 故障排查

- **找不到 Firefox 可执行文件**：通过 `--firefox-path` 指定路径，例如 macOS 上为
  `"/Applications/Firefox.app/Contents/MacOS/firefox"`。
- **首次启动较慢**：geckodriver 需要在首次启动时初始化会话，后续运行会更快。
- **UID 失效**：UID 在元素被移除或页面跳转前有效。工具提示 UID 不存在时，重新调用
  `take_snapshot` 获取即可。
- **Windows 报 `-32000 Connection closed`**：用 `cmd /c` 包裹启动命令：
  ```json
  "command": "cmd",
  "args": ["/c", "node", "C:\\tools\\dist\\index.js"]
  ```
- **浏览器更新后 `stealth` 报告 `unrecognized`**：当前安装的是尚未录入签名的新版本，更新后的原版
  库文件已经就位，需要等对应新构建的签名补充后再重新打补丁。

## 卸载

1. 如果之前打过 `stealth` 补丁，先恢复浏览器库文件：
   ```bash
   node dist/stealth-cli.js restore --firefox-path "/path/to/firefox"
   node dist/stealth-cli.js prune --dry-run
   node dist/stealth-cli.js prune
   ```
   `prune` 会保留当前已安装原版库对应的备份。如果不希望保留任何备份，请在 `restore` 后手动删除
   `~/.firefox-mcp/stealth`。
2. 从 MCP 客户端配置中移除 `firefox` 条目，或运行 `claude mcp remove firefox`。
3. 删除克隆或解压的仓库目录，以及服务器数据目录：
   - Windows：`%USERPROFILE%\.firefox-mcp`
   - Linux/macOS：`~/.firefox-mcp`

服务器数据过去存放在 `~/.firefox-devtools-mcp`。MCP 服务器首次启动时会自动将该目录（包括
stealth 备份和记录）迁移到 `~/.firefox-mcp`。如果迁移未能完成（例如文件正被占用），旧目录会继续
使用，并在下次启动时重试迁移。独立的 `stealth` 命令会在新目录存在时使用新目录，否则回退到旧目录。

## 贡献

问题反馈、本地开发与测试要求见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可

采用 [MIT](LICENSE-MIT) 或 [Apache 2.0](LICENSE-APACHE) 双许可。