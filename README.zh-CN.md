# Firefox MCP

[English](README.md) | 简体中文

[![CI](https://github.com/LTHPKBTE/firefox-devtools-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/LTHPKBTE/firefox-devtools-mcp/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-blue.svg)](#许可)

Model Context Protocol 服务器，让 AI 代理使用 Firefox。它通过 WebDriver BiDi 支持代理浏览和辅助
Web 开发，提供页面、快照、网络、控制台、调试、性能分析和 Android 工具。

> **说明**：本项目是 [mozilla/firefox-mcp](https://github.com/mozilla/firefox-mcp)（原名
> `mozilla/firefox-devtools-mcp`）的独立增强 Fork 版本，解锁了内部模块并提供开箱即用的构建产物。
> 非 Mozilla 官方仓库。

> **安全提示**：下面的推荐配置（`--connect-existing`、`--tool-preset mozilla`、
> `--unrestricted-save-paths` 以及 `stealth` 补丁）有意超出了上游 Mozilla 构建的安全设计：
> 它会暴露特权浏览器 API、真实配置文件数据，允许不受限的文件写入，并隐藏 WebDriver 标志。
> 使用前请阅读 [SECURITY.md](SECURITY.md)，并且只在愿意暴露的配置文件和环境中使用。

---

## Fork 特性

相较于上游 npm 包 `@mozilla/firefox-mcp`：

- **全工具集构建**：`prefs`、`privileged`、`launch`、`bidi` 和 `stealth` 都编译进 Mozilla 版入口
  （`src/index.moz.ts`）。上游公开 npm 包会移除这些内部模块。Fork 默认预设仍是 `basic`，通过
  `--tool-preset` 或 `--tools` 选择更宽的模块集合。
- **内置 `stealth-cli`**：二进制补丁工具，修改 `xul.dll` / `libxul.so`，让自动化会话期间的
  `navigator.webdriver` 读取为 `false`。
- **预构建分发**：提供 GitHub Release 压缩包、Claude Desktop 用 `.mcpb` 包以及 CI 制品，无需 npm
  账号或本地构建即可安装。

Fork 只通过本仓库的 GitHub Releases 和 CI 制品分发。npm 上的 `@mozilla/firefox-mcp` 与
`@mozilla/firefox-devtools-mcp` 由上游发布，不包含本 Fork 的改动。

## 环境要求

- **Node.js** 20.19.0 或更高版本
- 本地已安装 **Firefox** 153 或更高版本
- Windows 上会自动探测 Firefox；自定义或便携安装请传 `--firefox-path`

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
`firefox-mcp-X.Y.Z.mcpb`，然后在 Claude Desktop 中安装。该包包含全工具集构建。

### 方式 C：从源码构建

```bash
git clone https://github.com/LTHPKBTE/firefox-devtools-mcp
cd firefox-devtools-mcp
npm install
npm run build:moz
# 入口：dist.moz/index.js
```

`npm run build:moz` 构建全工具集包。`npm run build` 构建集成测试使用的公开入口，`npm run build:all`
同时构建两者。

### 方式 D：CI 制品

每次推送到 `main` 都会上传该提交的构建。打开最新的
[CI 运行](https://github.com/LTHPKBTE/firefox-devtools-mcp/actions/workflows/ci.yml)，下载
`firefox-mcp-package` 制品并解压。目录结构与上面的压缩包一致（`dist/`、`package.json`、中英文
README 与许可证）：

```bash
npm install --omit=dev
# 入口：dist/index.js
```

## 客户端配置

服务器通过 `stdio` 通信。把 `/path/to/dist/index.js` 换成你本地构建或解压后的绝对路径。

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

服务器键 `firefox` 对应 `mcp__firefox__navigate_page` 这类工具名。已有手动配置可以保留自己的键名。

*Windows*：路径使用正斜杠（`C:/tools/dist/index.js`）或转义的反斜杠。

### Claude Code（命令行）

```bash
claude mcp add firefox node /path/to/dist/index.js -- --auto-profile
```

### MCP Inspector

```bash
npx @modelcontextprotocol/inspector node /path/to/dist/index.js --headless --viewport 1280x720 --start-url https://example.com
```

随后可以尝试 `list_pages`、`navigate_page`，用 `take_snapshot` 再配合 `click_by_uid` 或
`fill_by_uid`，以及 `list_network_requests`、`screenshot_page` 和 `list_console_messages`。

---

## 核心使用指南

### 连接已有的 Firefox

`--connect-existing` 让代理接入正在运行的浏览器会话，包括 Cookie、登录状态和已打开的标签页。

1. 如需让 Firefox 更接近日常浏览配置，在目标配置文件的 `about:config` 或 `user.js` 中设置
   `remote.prefs.recommended = false`。该偏好由 Firefox 在启用自动化时启动读取，不会追溯应用到
   已运行的浏览器。
2. 同时使用两个远程控制参数启动 Firefox：
   - 标准模式：
     ```bash
     firefox --marionette --remote-debugging-port -p focusmanager.testmode=false
     ```
   - 允许访问浏览器 chrome，`mozilla` 预设需要此权限：
     ```bash
     firefox --marionette --remote-debugging-port -p focusmanager.testmode=false --remote-allow-system-access
     ```
3. 启动服务器：
   ```bash
   node /path/to/dist/index.js --connect-existing --tool-preset mozilla --unrestricted-save-paths
   ```

`--marionette` 与 `--remote-debugging-port` 缺一不可：服务器需要 WebDriver Classic 完成会话握手，
并使用 WebDriver BiDi 收发命令和事件。如果 Firefox 已用同一配置文件运行，上面的命令只会打开新窗口，
两个参数会被忽略。

专用配置文件可以把日常浏览与自动化隔离。Firefox 每个配置文件只能运行一个进程：

```bash
firefox -CreateProfile firefox-mcp
firefox -P firefox-mcp --marionette --remote-debugging-port
```

完成后调用 `close_firefox_session` 释放连接，浏览器本身不会被关闭。`--connect-existing` 会话在没有
工具调用达到 `--idle-timeout` 秒后也会自动释放，默认 1800 秒。

> **警告**：日常浏览时不要保留 Marionette。它会设置 `navigator.webdriver = true` 并改变其他浏览器
> 指纹信号，可能触发 Cloudflare、Akamai 等站点的机器人检测。结束后请去掉参数重启 Firefox，或使用
> 下面的 `stealth` 补丁。

### 隐藏 WebDriver 标志（stealth）

`navigator.webdriver` 由 C++ 产生。`stealth-cli` 修改浏览器共享库（Windows 的 `xul.dll`、Linux 的
`libxul.so`），让原生 getter 在 Firefox 处于自动化状态时返回 `false`，并在写入前备份原始库文件。

请从管理员或 root 终端运行，并先关闭使用该安装目录的所有浏览器进程。Windows 无法写入正在加载的库，
会报告文件被占用。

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

上面的命令使用 Release 目录布局（`dist/`）。本地 `build:moz` 构建的产物在 `dist.moz/`。在 MCP
会话中，同样的操作作为 `stealth` 模块的 `get_stealth_status`、`patch_navigator_webdriver` 和
`restore_navigator_webdriver` 提供，该模块属于 `all` 预设。

备份与记录位于 `~/.firefox-mcp/stealth/backups/`。浏览器更新会替换库文件，在新版本有对应签名之前
状态报告为 `unrecognized`，不会把旧库恢复到新安装上。写入的字节、签名规则、记录字段和实测行为见
[docs/stealth.md](docs/stealth.md)。

### Firefox for Android

使用 `--android-device` 通过 ADB 自动化已连接的 Android 设备上的 Firefox。要求 `PATH` 中有 `adb`；
geckodriver 由工具自动管理。

> **警告**：Android 模式会在每个会话前清空目标应用的全部数据，标签页、历史、书签、密码、Cookie
> 和设置都会丢失。geckodriver 创建会话时执行 `adb shell pm clear <package>`，随后使用自己的临时
> 配置文件。请安装专用于自动化的浏览器构建，不要自动化日常使用的手机浏览器。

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

多个工具接受 `saveTo`，把大结果写入文件而不是直接返回。支持该参数的工具见
[docs/tools.md](docs/tools.md#tools-that-accept-saveto)。`saveTo` 支持三种形式：

- 文件路径：相对于当前工作目录，或位于 `~/.firefox-mcp/output` 内的绝对路径，需要时自动创建父目录；
- 已有目录：在其中生成带时间戳的文件；
- `true`：在 `~/.firefox-mcp/output/` 下生成带时间戳的文件。

响应返回保存路径和字节数。写入文件的内容始终是完整未截断的数据。文本类工具还支持 `preview`，把
截取后的摘要同时返回到上下文中。

```javascript
screenshot_page({ saveTo: "page.png" })
take_snapshot({ saveTo: true })
list_network_requests({ urlContains: "api", saveTo: "network.json" })
evaluate_script({ function: "() => performance.getEntries()", saveTo: true, preview: 2000 })
```

默认情况下保存路径受限于当前工作目录和 `~/.firefox-mcp`。指向 Firefox 配置文件目录，或指向服务器
会读回的文件，都会被拒绝。`--unrestricted-save-paths` 解除这些限制，允许代理写入服务器进程可访问
的任意位置。

---

## 命令行选项

参数及其对应环境变量：

- `--firefox-path <path>`：Firefox 可执行文件的绝对路径。
- `--headless`：无窗口运行（`FIREFOX_HEADLESS=true`）。
- `--viewport <WxH>`：初始窗口大小，例如 `1280x720`。
- `--auto-profile`：使用 `~/.firefox-mcp/` 下的持久化配置文件（`AUTO_PROFILE=true`）。
- `--profile-path <path>`：使用指定配置目录。Firefox 在名为 `firefox_mcp_profile` 且带
  `.firefox-mcp` 标记的子目录中运行；指向已有标记的配置会直接复用。旧的
  `firefox_devtools_mcp_profile` 目录和 `.firefox-devtools-mcp` 标记仍会被识别并迁移。
- `--firefox-arg <arg>`：额外的 Firefox 参数，可重复。
- `--env KEY=VALUE`：传给启动的 Firefox 的环境变量，可重复。
- `--start-url <url>`：启动时打开该 URL（`START_URL`）。
- `--accept-insecure-certs`：忽略 TLS 错误（`ACCEPT_INSECURE_CERTS=true`）。
- `--connect-existing`：连接到正在运行的 Firefox（`CONNECT_EXISTING=true`）。
- `--marionette-port <port>`：已有会话的 Marionette 端口，默认 2828（`MARIONETTE_PORT`）。
- `--idle-timeout <seconds>`：`--connect-existing` 会话释放 Firefox 前的空闲秒数，默认 1800
  （`IDLE_TIMEOUT`）。下一次工具调用会重新连接。
- `--pref name=value`：启动时设置 Firefox 偏好，可重复。
- `--tool-preset <preset>`：`slim`、`basic`（默认）、`developer`、`mozilla`、`all`，或指向 JSON
  文件的路径；文件内容为模块名数组或 `{ "modules": [...] }`（`TOOL_PRESET`）。
- `--tools <module...>`：显式指定模块列表，覆盖 `--tool-preset`。
- `--enable-script`：已弃用，选择 `developer` 预设（`ENABLE_SCRIPT=true`）。
- `--enable-privileged-context`：已弃用，选择 `mozilla` 预设
  （`ENABLE_PRIVILEGED_CONTEXT=true`）。
- `--android-device <serial|auto>`：为指定 ADB 设备启用 Android 模式；省略值或使用 `auto` 选择
  唯一已连接的设备。
- `--android-wipe-app-data`：确认 Android 模式可以清空目标应用数据
  （`ANDROID_WIPE_APP_DATA=true`）；与 `--android-device` 同时使用。
- `--android-package <package>`：Android 包名，默认 `org.mozilla.firefox`（`ANDROID_PACKAGE`），
  其他示例：`org.mozilla.firefox_beta`、`org.mozilla.fenix`。
- `--unrestricted-save-paths`：允许 `saveTo` 写到默认根目录之外
  （`UNRESTRICTED_SAVE_PATHS=true`）。
- `--log-file <path>`：把服务器日志写入文件而不是 stderr。设置 `DEBUG=*` 或 `DEBUG=firefox-mcp`
  输出详细调试日志，旧的 `DEBUG=firefox-devtools` 仍被识别。
- `--output-file <path>`：把 Firefox 的 stdout 和 stderr 写入指定文件，否则写入
  `~/.firefox-mcp/output/`。

### 工具模块与预设

工具按模块分组，可用 `--tool-preset` 或显式的 `--tools` 列表选择。两者同时给出时 `--tools` 优先。

- `slim`：浏览和操作页面的最小集合。
- `basic`（默认）：增加日常浏览工具，包括 `evaluate_script`。
- `developer`：增加 `debugging`、`network`、`console` 和 `profiler`。
- `mozilla`：增加 `launch`、`prefs`、`privileged` 和 `bidi`。
- `all`：全部模块，包括 `stealth`。

模块清单和自动生成的工具参考见 [docs/tools.md](docs/tools.md#modules-and-presets)。默认的 `basic`
预设包含 `evaluate_script`，代理因此可以在页面上下文执行任意 JavaScript。相关风险见
[SECURITY.md](SECURITY.md#tool-modules-and-presets)，不需要时可用 `--tool-preset slim` 或显式的
`--tools` 列表移除它。

Fork 的全工具集构建包含上游保留给 Mozilla 内部构建的模块。`prefs` 与 `privileged` 仍要求启动的
浏览器设置 `MOZ_REMOTE_ALLOW_SYSTEM_ACCESS=1`。上游公开 npm 包即使被请求也会跳过这些模块。

```bash
# 使用 developer 预设
node dist/index.js --tool-preset developer

# 只启用指定模块
node dist/index.js --tools pages network console
```

### 常用偏好（`--pref`）

- `remote.prefs.recommended=false`：跳过 Firefox 自动化的 RecommendedPreferences，更接近日常浏览器
  配置。
- `remote.log.level=Trace`：在 Firefox 与 geckodriver 中输出详细的 WebDriver 协议日志。
- `dom.confirm_repost.testing.always_accept=false`：保留重发 POST 提示。服务器默认把该偏好设为
  `true`，以免重新加载 POST 页面时阻塞标签页。使用 `--connect-existing` 时不会应用该偏好。
- `app.update.disabledForTesting=false`：允许 Firefox 自动更新。更新可能中断会话，同时需要设置
  `remote.prefs.recommended=false`。

## 开发

```bash
npm install
npm run build:all
npm run typecheck
npm run test:run
```

只运行单元测试使用 `npm run test:unit`。测试布局与约定见 [CONTRIBUTING.md](CONTRIBUTING.md) 和
[docs/testing.md](docs/testing.md)，CI 与发布产物见
[docs/ci-and-release.md](docs/ci-and-release.md)。

## 故障排查

- **找不到 Firefox 可执行文件**：用 `--firefox-path` 指定可执行路径，例如 macOS 上的
  `"/Applications/Firefox.app/Contents/MacOS/firefox"`。
- **首次启动较慢**：geckodriver 在启动时建立会话，后续运行会更快。
- **UID 失效**：UID 在元素被移除或页面导航前保持有效。工具报告 UID 不存在时重新调用
  `take_snapshot`。
- **Windows 报 `-32000 Connection closed`**：用 `cmd /c` 包裹命令：
  ```json
  "command": "cmd",
  "args": ["/c", "node", "C:\\tools\\dist\\index.js"]
  ```
- **浏览器更新后 `stealth` 报告 `unrecognized`**：当前安装的是没有匹配签名的新构建，厂商文件已经
  就位，需要为新构建增加签名条目后才能再次打补丁。

## 卸载

1. 如果应用过 `stealth`，先恢复浏览器库文件：
   ```bash
   node dist/stealth-cli.js restore --firefox-path "/path/to/firefox"
   node dist/stealth-cli.js prune --dry-run
   node dist/stealth-cli.js prune
   ```
   `prune` 会保留属于当前安装原始库的备份。如不想留下任何备份，请在 `restore` 后手工删除
   `~/.firefox-mcp/stealth`。
2. 从 MCP 客户端配置中移除 `firefox` 条目，或执行 `claude mcp remove firefox`。
3. 删除克隆或解压的仓库目录以及服务器数据目录：
   - Windows：`%USERPROFILE%\.firefox-mcp`
   - Linux/macOS：`~/.firefox-mcp`

服务器数据过去位于 `~/.firefox-devtools-mcp`。合并版 MCP 服务器首次启动时会把该目录整体迁移到
`~/.firefox-mcp`，包括 stealth 备份和记录。若迁移无法完成，例如文件正被占用，旧目录会继续使用并在
下次启动重试。独立的 `stealth` 命令在新目录存在时使用新目录，否则回退到旧目录。

## 贡献

问题报告、本地开发和测试见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可

采用 [MIT](LICENSE-MIT) 或 [Apache 2.0](LICENSE-APACHE) 双许可。
