# dsh-balance-display-simple

DSH 侧边栏顶部品牌行下方实时显示 **DeepSeek API 账户余额**。

> 名字里的 `simple` 是实话：只做「查余额、显示余额」。没有图表、历史记账、多供应商切换。

## 功能

- 侧边栏 deepseek 标题正下方显示 `API 余额 ¥19.74`，多币种用 ` · ` 拼接
- 免 API Key：DSH 里登录过 DeepSeek 账号就直接读账号钱包；没登录才回退到 `DEEPSEEK_API_KEY`
- 每 60 秒自动刷新；点击余额条立即刷新
- 状态圆点：绿 = 正常，红 = 账户不可用，橙 = 查询失败（保留上次数值）
- 侧边栏折叠成 rail 时自动隐藏
- 右侧时段文字：中间的名字红色加粗放大，按 DeepSeek 峰谷定价显示「此时是 梁文锋时段」（峰时）或「此时是 梁文谷时段」（谷时）
- 跟随主题配色

## 截图

谷时（周一至周五 12:00–14:00、18:00–次日 09:00，以及周末和法定节假日全天）：

![谷时：此时是 梁文谷时段](assets/screenshot-valley.png)

峰时（周一至周五 09:00–12:00、14:00–18:00，北京时间）：

![峰时：此时是 梁文锋时段](assets/screenshot-peak.png)

截图用的余额是固定示例值（`¥17.42`），不含任何真实账户信息；生成方式见
[`assets/preview.html`](assets/preview.html) 顶部注释（Edge headless 渲染，`--force-device-scale-factor=2`）。
品牌行里的 `assets/wordmark.svg` 是从 DeepSeek Harness 前端包里提取的原版字标（鲸鱼 + deepseek + HARNESS 徽标），
只用于让截图和真实侧栏一致，不参与插件运行。

## 图标

两个用途、两个文件：

| 用途 | 文件 | 说明 |
| --- | --- | --- |
| 插件行图标（插件管理器 / 设置页） | `icon.svg` | 36×36 透明底，只画 `¥` 和绿色状态点，底色与圆角容器由 DSH 自己套；`package.json` 顶层 `"icon": "icon.svg"` 指向它 |
| 插件市场卡片图标 | `assets/icon.svg` / `assets/icon.png` | 512 栅格的深色圆角瓦片（市场卡片需要自己的底），索引 `icon` 字段指向它 |

插件行图标必须**在包内**、≤256 KiB、SVG/PNG/JPEG/WebP，写成绝对路径或 URL 会被拒绝。标题和描述由
`locale/zh.json`、`locale/en.json` 的 `meta.title` / `meta.description` 提供（插件未激活时也会读）。

插件市场索引的 `icon` 字段指向市场瓦片：

```json
"icon": "https://raw.githubusercontent.com/happyde2b/dsh-balance-display-simple/main/assets/icon.svg"
```

DSH 索引格式 1 里 `icon` 也接受内联的 base64 `data:` URL（SVG/PNG/JPEG/WebP，解码后 ≤ 32 KiB）或相对
索引 URL 的路径。

## 余额来源

优先用 **DeepSeek 账号登录**（不需要手动填 API Key）：DSH 的 `deepseekAccount` 服务在账号 OAuth 登录后
可直接查询平台钱包，插件把「充值余额 + 赠送额度」按币种求和显示，响应里 `source: 'account'`。

账号未登录、服务不存在或查询失败时，回退到 **API Key** 路线（`DEEPSEEK_API_KEY` →
`https://api.deepseek.com/user/balance`），响应里 `source: 'apiKey'`。两条路线拿的是同一个 DeepSeek
账户的钱，所以数值一致；区别只是要不要手动准备 Key。

## 安全设计

浏览器 / 渲染进程**不接触 API Key 和账号 token**：

- **Host 半区**（`lib/index.js`）注册同源端点 `GET /api/deepseek-balance-simple`：先尝试可选服务
  `ctx.get('deepseekAccount')` 的 `getBalance({ version, locale, timezoneOffsetSeconds })`；
  拿不到再通过 `credentials` 服务解析 `DEEPSEEK_API_KEY`（来源：进程环境 > `<DSH_HOME>/.credentials.yaml` > `.env`），
  由服务端调用 `https://api.deepseek.com/user/balance`（15 秒超时，`cache-control: no-store`）。
- 端点先过 dsh 自己的访问栅栏 `ctx.connection.requestRejection(request)`（Host/Origin 校验与浏览器登录，
  拒绝时返回 401/403），与 dsh 内置 `/api` 路由一致；老版本 dsh 没有该服务时退回 loopback 信任栅栏，
  只放行回环 Host、拒绝 cross-site 请求。因此浏览器里打开的外部网页无法调用这个端点。
- **Client 半区**（`lib/client.js`）只请求这个本地端点，经 MutationObserver 在侧边栏品牌行后注入余额条，
  React 重渲染后自动重新挂载。

## 安装

前置：Node.js 20+；`DSH_HOME` 指向 DSH 数据家，或用 `--dsh-home` 显式传入。

**方式 A：手动复制（不需要 pnpm）**

```powershell
git clone https://github.com/happyde2b/dsh-balance-display-simple.git
cd dsh-balance-display-simple
node install.js                  # → <DSH_HOME>\profiles\desktop\node_modules\dsh-balance-display-simple
node install.js --profile web    # 指定 profile
# 同时更新 profile 的 package.json（dependencies + dsh.profile.bundles）
```

**方式 C：目录链接（本机开发推荐，改动即时生效）**

在 DSH 里用插件管理器把**本仓库目录**作为 bundle 安装（本机已经是这样：profile 的
`node_modules\dsh-balance-display-simple` 是指向本目录的 junction）。之后改源码只需按右上角的刷新按钮，不用重启。

**方式 B：官方插件管理器**

```powershell
node install.js --pack           # 产物：<DSH_HOME>\downloads\dsh-balance-display-simple-<版本>.tgz
# 在 DSH「插件 → 添加插件」里填该 tgz 的绝对路径，安装后启用
```

目录链接安装：按刷新按钮即可看到新代码。tgz 安装：**重启 DSH 桌面端**生效。

## 市场安装一直转圈？

从 DSH Market 点安装时，市场优先用 npm 包名；本插件发布 npm 之前，市场给的是 GitHub Release 的 tgz 直链，
桌面端启动的 pnpm 拿不到系统代理，可能直连 GitHub 卡住（DSH 要等 10 分钟无输出才终止）。完整排查见
[`docs/market-install-hang.md`](https://github.com/happyde2b/dsh-balance-display-simple/blob/main/docs/market-install-hang.md)。

1. **先看是不是界面假卡住**：设置 → 插件 里若已出现 `dsh-balance-display-simple`，切到别的设置页再回来，或重启桌面端。
2. **手动装本地 tgz（最稳）**：下载 Release 资产
   `https://github.com/happyde2b/dsh-balance-display-simple/releases/latest/download/dsh-balance-display-simple.tgz`
   （也可本机 `node install.js --pack` 打包），在 DSH 侧栏「插件 → 添加插件」填 tgz 绝对路径 → 安装 → 立即启用 → 重启桌面端。
3. **让 pnpm 走代理**：在 profile 目录（如 `<DSH_HOME>\profiles\desktop\.npmrc`）写入
   `proxy=http://127.0.0.1:<端口>`、`https-proxy=http://127.0.0.1:<端口>`、
   `noproxy=registry.npmjs.org,registry.npmmirror.com,127.0.0.1,localhost`，重启 DSH 再试。

已发布到 npm 后，市场会自动优先用 npm 安装，绕开 GitHub 直连。

## 配置

暂无配置项。轮询间隔在 `lib/client.js` 顶部 `REFRESH_MS = 60000`，改后重启桌面端。

## 验证

```powershell
node --check lib/index.js
node --check lib/client.js
```

桌面端运行中可直接查端点：

```powershell
curl http://127.0.0.1:<DSH Web 端口>/api/deepseek-balance-simple
# {"ok":true,"fetchedAt":...,"is_available":true,"balance_infos":[{"currency":"CNY","total_balance":"19.74"}]}
```

## 目录结构

```
lib/index.js        Host 半区：注册余额端点
lib/client.js       Client 半区：侧边栏余额条
cordis.patch.yml    bundle 配置层（插入插件行）
install.js          手动安装 / 打包脚本
```

## 许可

MIT
