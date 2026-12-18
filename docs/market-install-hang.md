# 市场安装一直转圈：排查记录与解决方案

> 对象：`dsh-balance-display-simple` v0.1.2（DSH Market 收录版本）
> 排查日期：2026-12-18
> 结论强度：**本机链路已实测；另一台电脑的现场日志尚未拿到，根因为高置信度推断。** 排查期间没有执行任何 npm / 市场发布操作。

## 1. 现象

- 在**另一台电脑**上从 DSH Market 点安装 `dsh-balance-display-simple`，卡片一直转圈，等待很久也不成功；更换多个网络仍然失败。
- 本机 Windows：DeepSeek Harness Desktop `0.3.0-rc.2`，`dshmarket` `1.88.1`，安装正常。
- 插件本身很小：GitHub Release 上的 tgz 只有 **13,893 字节**。

## 2. 结论速览

1. **不是插件太大或构建卡住。** 插件没有依赖、没有安装脚本（`package.json` 无 `scripts` / `dependencies`），只有 `lib/index.js`、`lib/client.js`、`cordis.patch.yml`、`icon.svg`、`locale` 等文件。
2. **市场给这个插件的安装目标是 GitHub Release 直链**，而不是 npm 包：
   `https://github.com/happyde2b/dsh-balance-display-simple/releases/latest/download/dsh-balance-display-simple.tgz`
   （该链接会跳到 v0.1.2 的同名资产）。
3. 桌面端走官方插件管理器 → `pnpm add <上述 URL>`。**pnpm 从 GitHub 下载卡住时重试几次就静默；DSH 插件管理器只在连续 600 秒（10 分钟）无输出后才杀掉 pnpm。** 旧版市场还存在「管理器不返回 → 界面永久安装中」的问题；新版市场超时返回 `operation-incomplete` 后，部分版本界面也不会立刻结束转圈。
4. 更换网络没用的常见原因：桌面端启动的 pnpm **不会继承系统代理/市场自己的加速线路**，仍直连 `github.com` / `objects.githubusercontent.com`；市场里的 GitHub 区域加速只改写 `github:owner/repo` 形式的短路目标，**不会改写 release tarball URL**。国内网络直连 GitHub 文件下载常出现 TLS/连接卡住。

> 需要先排除一种更乐观的情况：如果插件其实已经装进「插件」列表、余额条也能用，那只是界面的「正在安装 1/1」没清掉（dsh-market #904），切到设置别的页再回来或重启即可。

## 3. 已确认的事实（本机）

| 项目 | 结果 |
| --- | --- |
| DSH Desktop | `0.3.0-rc.2`（本机安装目录下 `@deepseek-ai/dsh-desktop-host` 同版本） |
| dshmarket | `1.88.1` |
| 市场目录里的目标 | `npm: null`，`tarball: https://github.com/happyde2b/dsh-balance-display-simple/releases/latest/download/dsh-balance-display-simple.tgz` |
| Release v0.1.2 资产 | `dsh-balance-display-simple.tgz`，**13,893 B**，sha256 `26748a2e470ac2959828be207cbf922bdfcbaee5ec7d76a83e1c7591c422f2d2` |
| 直接下载 | GitHub 直链 → 302 → 最终下载 200，13,893 B，约 1.42 s |
| 命令行安装同一 URL | 临时 `DSH_HOME` + 临时 profile `repro`：`dsh plugin --profile repro add "<上述 URL>"`，总耗时约 7 秒（pnpm 约 2.3 s），exit 0，profile 的 `dependencies` 与 `dsh.profile.bundles` 正常写入 |
| npm 发布状态 | `https://registry.npmjs.org/dsh-balance-display-simple` 返回 **404**（截至排查时未发布） |

### 3.1 安装调用链（本机 DSH 0.3.0-rc.2 / dshmarket 1.88.1）

1. `dshmarket/lib/sources.js` 的 `installTargetFor(entry)`：优先 npm 包名；本插件 `npm: null`，所以采用 `entry.tarball`（GitHub Release 直链）。
2. `dshmarket/lib/routes.js:9853`：`acceleratedTarget(pinnedTarget, region)`。在 `dshmarket/lib/accelerate.js:184`，只有匹配 `BARE_GITHUB_RE = /^github:([A-Za-z0-9_.-]+\/[A-Za-z0-9_.-]+)$/` 的裸仓库短路目标才会改为带 commit 的 `github:owner/repo#<sha>`；**release tarball URL 原样保留**。
3. `dshmarket/lib/routes.js:10037`：`runPlugin(config.profile, ['add', target])`。
4. `dshmarket/lib/official-desktop.js:1066` 的 `runPlugin` → `installOrReinstall(...)` → `manager.installBundle(spec, options)`（官方桌面插件管理器）。
5. `@deepseek-ai/dsh-plugin-manager` 的 `src/index.ts:1048` `installBundle` → `runPnpm()`（`src/index.ts:1294`）→ `runProfilePnpm(..., { execution: 'service', idleTimeoutMs: this.idleTimeoutMs, ... })`（`src/operations.ts:305`）。
6. `idleTimeoutMs` 默认 **600,000 ms**（`src/index.ts:337`）。pnpm 重试后静默，600 秒无输出时管理器杀掉进程并写：
   `dsh: pnpm printed nothing for 600000ms and was terminated`
7. 市场侧的期限（`dshmarket/lib/official-desktop.js`）：`INSTALL_DEADLINE_MS = 660_000`，`OPERATION_DEADLINE_MS = 1_380_000`，`IN_PLACE_UPDATE_DEADLINE_MS = 1_980_000`，`IN_PLACE_OPERATION_DEADLINE_MS = 2_040_000`；超时返回 `unanswered()`：`{ application: 'failed', error: { code: 'operation-incomplete' }, repairOnRestart: true }`。
8. 客户端 `dshmarket/client/client.js` 的 `doInstall` 在请求失败/回包丢失的 `.catch(() => {})` 路径不会清掉运行记录；dsh-market #904 记录过「服务端已 `exit=0 hot=true`，界面仍停在正在安装 1/1」的 bug。

## 4. 上游已知问题（参考）

- [dsh-market #1157](https://github.com/dsh-market/dsh-market/issues/1157)：桌面端装 GitHub 插件时，市场为完整性校验改回 GitHub 直连；GUI 启动的 App 拿不到系统代理环境变量，插件管理器用 `scrubbedParentEnv()` 启动 pnpm，导致 pnpm 直连 GitHub；连接超时重试后静默，**600 秒后才被杀**，界面长期「安装中…」。日志里是 `UND_ERR_CONNECT_TIMEOUT` 与 `dsh: pnpm printed nothing for 600000ms and was terminated`。
- [dsh-market #1066](https://github.com/dsh-market/dsh-market/issues/1066)：旧版官方桌面路径中，普通安装/卸载在宿主管理器不返回时会永久卡住（只有「更新」路径带 deadline）。
- [dsh-market #904](https://github.com/dsh-market/dsh-market/issues/904)：安装成功后顶部「正在安装 1/1」不消失，切换设置页再回来才清掉。

## 5. 到另一台电脑上如何确认

请收集以下信息（优先看日志里的关键词）：

1. DSH Desktop 版本、DSH 版本、dshmarket 版本。
2. 市场里「导出日志」，或 profile 下的 `.dsh-market/log.ndjson`：
   - 常见路径：`%USERPROFILE%\.dsh\profiles\desktop\.dsh-market\log.ndjson`
   - 若 DSH_HOME 被改到别处：`<DSH_HOME>\profiles\desktop\.dsh-market\log.ndjson`
   - 本机数据家：`D:\DeepSeekHarness\dsh-home\profiles\desktop\.dsh-market\log.ndjson`
3. 插件管理器日志：`<profile>\.plugin-manager\logs\operation-*\pnpm.log`（最近一次安装的 operation 目录）。
4. 打开设置 → 插件，看 `dsh-balance-display-simple` 是否已经在已安装列表里。

日志判定表：

| 日志现象 | 判定 |
| --- | --- |
| `pnpm.log` 有 `github.com`、`UND_ERR_CONNECT_TIMEOUT`、`ConnectTimeoutError` 或 `pnpm printed nothing for 600000ms and was terminated` | GitHub 直连受阻 + 10 分钟静默看门狗 → 按第 6 节 A 或 B 处理 |
| `.dsh-market/log.ndjson` 有 `exit=0 hot=true`，但界面还在转 | UI 状态没收尾（#904 一类问题）→ 切页/重启；插件已可用 |
| 日志有 `operation-incomplete` / `repairOnRestart` | 官方管理器调用超过市场 deadline 未返回（#1066 类问题）→ 更新 DSH 和 dshmarket；按第 6 节 B/C 处理 |
| pnpm 报 `ERR_PNPM_*INSTALL`、缺构建脚本等 | 与本插件无关（本插件无构建脚本），把日志贴出来继续查 |

## 6. 解决方案

### A. 立即可用：手动安装本地 tgz（绕开 GitHub 下载）

1. 在能访问 GitHub 的电脑上下载 Release 资产（13,893 B，可核对 sha256 与 3 节一致）：
   `https://github.com/happyde2b/dsh-balance-display-simple/releases/latest/download/dsh-balance-display-simple.tgz`
   如果直接用 GitHub 链接也不行，可在本机用 `node install.js --pack` 打包，得到 `<DSH_HOME>\downloads\dsh-balance-display-simple-<version>.tgz`。
2. 把 tgz 拷到出问题的电脑（U 盘 / 微信 / 网盘均可）。
3. 打开 DSH 侧栏「**插件**」→「**添加插件**」→ 填 tgz 的**绝对路径** →「安装」→「立即启用」。
4. 重启桌面端（tgz 安装后 `lib/*.js` 会被进程缓存）。

> 这条路径不经过 pnpm 的 GitHub 下载，最稳；之后市场里的更新仍可能需要 GitHub 或 npm 源。

### B. 让 pnpm 走可用的代理（另一台电脑）

适用于知道本机有 Clash/Mihomo 等代理端口的情况：

在 profile 目录新建或编辑 `.npmrc`（例如 `D:\DeepSeekHarness\dsh-home\profiles\desktop\.npmrc`），写入以下三行，端口换成你的代理端口（常见 7890、7897、10809 等）：

```ini
proxy=http://127.0.0.1:7890
https-proxy=http://127.0.0.1:7890
noproxy=registry.npmjs.org,registry.npmmirror.com,127.0.0.1,localhost
```

或者从终端以环境变量启动 DSH（让 pnpm 继承到代理）：

```powershell
$env:HTTP_PROXY='http://127.0.0.1:7890'
$env:HTTPS_PROXY='http://127.0.0.1:7890'
# 然后从同一个终端启动 DSH Desktop
```

改完重启 DSH 再重试市场安装。注意：仅打开系统代理但 GUI 启动的 DSH 拿不到代理变量，这是 #1157 的关键。

### C. 先确认是不是 UI 假卡住

如果「设置 → 插件」里已经出现 `dsh-balance-display-simple`，或侧边栏已经出现余额条：

- 说明 pnpm/安装其实已经完成，只是「正在安装」没清掉；
- 切到设置的其他页再切回市场，通常提示会消失；不行就重启桌面端。

### D. 长期方案：发布到 npm（作者操作）

本插件目前在 npm 上不存在（registry 返回 404）。市场安装链优先选择 npm 包名（`installTargetFor` 的顺序在 tarball 之前），发布后即可绕开 GitHub 直连。

发布步骤（由插件作者/有 npm 账号凭据的人执行，**本排查不代做**）：

1. 准备好 npm 登录（2FA 需要本人完成），确认 `package.json` 的 `files`、`exports`、`icon`、`dsh` 字段完整。
2. 执行 `npm publish --access public`（或配置 CI 在发布 GitHub Release 时发布）。
3. 验证：`npm view dsh-balance-display-simple` 能看到版本；`https://registry.npmjs.org/dsh-balance-display-simple` 返回 200。
4. 不需要改市场目录的条目：awesome-dsh-plugin 的 `contributing.md` 写明 npm 映射由 registry 自动采集，条目里没有 `npm` 字段，手写 `npm:` 会被校验拒绝。发布后等下一次 nightly 构建把 npm 映射写进目录，市场安装目标就会变成 npm 包名，走 npm registry 而不是 GitHub Release tarball。
5. 在 README 补一段「市场安装卡住时的手动安装/代理说明」。

### E. 平台侧应做的修复（给 dshmarket / DSH Desktop 维护者）

- 把系统代理或用户配置的代理传给 pnpm（#1157 建议写 profile `.npmrc` 或 `add` 时加 `--config.https-proxy`）。
- 对 release tarball URL 也应用可用线路，或在下载失败时尽快给出可读错误（而不是等 600 秒静默超时）。
- 安装失败/超时后客户端立即结束「正在安装」状态（#904），不要等重启或切页。
- 旧版官方管理器调用也应有 deadline（#1066 已在新版市场补上）。

## 7. 待办清单（交给作者 / 另一台电脑现场）

- [ ] 在另一台电脑记录 DSH Desktop / dshmarket 版本与 `.dsh-market/log.ndjson`、`.plugin-manager/logs/operation-*/pnpm.log`；
- [ ] 若确认是 GitHub 下载超时：优先用手动 tgz（6.A）立即解决，或配置 pnpm 代理（6.B）；
- [ ] 作者发布 npm 包（`dsh-balance-display-simple`）；市场目录的 npm 映射由 nightly 构建自动采集，无需手改条目（6.D）；
- [ ] 若日志显示 `exit=0 hot=true`，按 #904 处理 UI 状态即可。
