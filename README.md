# AI Provider Monitor

当前版本：**1.6.2**。开发环境要求 Node.js **22.12+**；桌面运行时使用 Electron **45.2.3**。

[GitHub Releases 下载](https://github.com/gagmeng/AIProviderMonitor/releases)。

一款基于 **Electron** 的 AI 服务商（AI Provider）状态与可用模型监控桌面应用。界面采用中性色、清晰的数据层级及浅色/深色主题，支持按服务商自定义周期自动轮循检测连接状态与模型可用性，并在**模型发生变动**时通过微信、QQ、钉钉、Telegram、飞书、Slack、Server酱或自定义 Webhook 推送通知。

适用于企业内部 AI 网关、OpenAI 兼容中转站、本地推理服务（vLLM / Ollama / One-API 等）的可用性巡检与模型变更监控。

![AI Provider Monitor 产品介绍](docs/images/product-intro.png)

---

## 目录

- [系统功能](#系统功能)
- [界面预览](#界面预览)
- [系统架构](#系统架构)
- [实现方案](#实现方案)
- [技术特点](#技术特点)
- [安装与运行](#安装与运行)
- [操作使用说明](#操作使用说明)
- [项目结构](#项目结构)
- [常见问题](#常见问题)

---

## 系统功能

### 1. 服务商管理

| 功能 | 说明 |
|------|------|
| 新增 / 编辑 | 基础表单：模板、名称、URL、API Key、周期、变动上报；高级表单：鉴权、能力、断言、维护、代理、SLO 等 |
| 服务商模板 | OpenAI、OpenAI 兼容、vLLM、LM Studio、原生 Ollama、自定义端点 |
| 一键克隆 | 复制配置并生成唯一名称与 ID；新副本停用，排除 API Key、自定义请求头及代理，不复制检测历史与告警状态 |
| 测试连接 | 编辑弹窗一键试测：不保存直接跑一轮检测，就地显示状态 / 延迟 / 模型可用数；编辑已有服务商时自动沿用已存密钥 |
| 删除 | 单个删除（带确认弹窗） |
| 全选 / 取消全选 | 三态勾选框操作当前筛选结果 |
| 批量删除 | 多选后批量删除，带确认提示 |
| 批量手动检测 | 对选中服务商立即触发一轮检测 |
| 搜索 | 按名称 / URL / 备注 实时过滤 |
| 分组折叠视图 | 按分组分节显示（未分组垫底），节头显示在线数、可折叠；拖拽排序在扁平视图下进行 |
| 拖拽排序 | 无筛选的扁平列表中按行首手柄拖拽调整显示顺序，落盘持久化 |
| 行内信息 | 周期列下方显示下次检测时间；最近检测列下方显示 24h 时间加权可用率（绿 ≥99% / 橙 ≥90% / 红） |
| 启用开关 | 临时停用某个服务商的周期轮循（保留配置） |
| API Key 保护 | 界面仅显示掩码（`sk-R****pB9d`），编辑留空表示不修改 |

每个 AI Provider 由以下字段构成：

| 字段 | 必填 | 说明 |
|------|------|------|
| 供应商名称 | ✅ | 自定义显示名称 |
| URL | ✅ | API 根地址（自动补全 `https://`，去除尾部 `/`），如 `https://api.openai.com` |
| API Key | ❌ | Bearer Token，用于 `/v1/models` 与 `/v1/chat/completions` 鉴权 |
| 轮循周期 | ✅ | 数值 + 单位（秒/分/时/天/周/月/年，最低 5 秒），到达周期自动检测 |
| 模型变化上报 | ✅ | 开启后，模型数量或可用状态变化时触发通知 |
| 备注 | ❌ | 自由文本 |

### 2. 轮循检测引擎

- **连接状态**：请求 `/v1/models`，判定 在线 / 异常 / 离线 / 鉴权失败 四态，并记录延迟（ms）
- **模型列表**：兼容 OpenAI（`data[].id`）、Ollama（`models[].name`）、纯数组三种响应格式
- **模型可用性**：对每个模型发送最小 `chat/completions` 请求（`max_tokens=1`），默认严格模式要求成功 JSON 响应并通过已配置断言；兼容可达性模式可接受部分 400/413/422，但不会绕过断言或接受配额错误；404 / 401 / 403 / 429 / 5xx / 超时分别给出具体失败原因
- **状态语义**：

| 状态 | 判定条件 | 含义 |
|------|----------|------|
| 🟢 在线 up | 至少 1 个模型可用 | 服务正常 |
| 🟠 异常 degraded | 连接成功但所有模型不可用 | 服务在但模型全挂 |
| 🔴 离线 down | 连接失败（网络/超时/DNS） | 服务不可达 |
| 🟣 鉴权失败 authfail | API Key 无效（401/403） | 需更换密钥，不计入普通离线 |

- 每轮探测数量默认上限 20 个，超出部分标记为「未探测」，避免大模型列表拖慢周期

### 3. 变动通知

当某服务商「模型变化上报」开启，且本轮检测的 **可用模型集合** 发生确认变动（新增可用 / 失去可用）时，向已启用的通道推送变化详情：

- **微信**：企业微信群机器人 Webhook
- **QQ**：OneBot v11 HTTP 服务（NapCat / Lagrange / go-cqhttp），支持私聊与群聊、access_token 鉴权
- **钉钉**：自定义群机器人 Webhook，支持官方**加签**安全设置
- **Telegram**：Bot API `sendMessage`，可自定义 API 反代地址
- **飞书**：自定义机器人 Webhook，支持可选加签
- **Slack**：Incoming Webhook
- **Server酱**：`sctapi.ftqq.com` / `sc.ftqq.com`
- **自定义 Webhook**：任意 HTTP(S) 地址，JSON 模板支持 `{{text}}` `{{name}}` `{{status}}` `{{url}}` `{{time}}`

八个通道相互独立、可同时开启，任一通道失败不影响其它通道；通知页「通道健康」面板逐通道显示最近成功 / 失败状态。**某通道连续失败 3 次（此后每再败 5 次）会自动转成一条未读告警并弹托盘气泡**——避免「告警发不出去」只有日志一行、不看界面无从发现。服务商编辑弹窗里的「通知通道路由」可把该服务商的告警限定到指定通道，不勾选则广播全部已启用通道。

### 4. 仪表盘

- 在线 / 异常 / 离线 / 鉴权失败 / 可用模型总数 五张统计卡
- 「最近检测」活动流（最近 8 条，含状态、可用率、错误信息）
- **单击任意条目**打开该服务商状态详情，也可用 Tab 聚焦后按 Enter 打开
- **持续三步引导**：在三步完成或手动关闭前，仪表盘保留「新增服务商 → 配置通知 → 首轮检测」向导，每步带直达按钮与完成态

### 5. 服务商状态详情

- 状态横幅：四态配色 + 可用率 + 延迟
- 元信息：URL、API Key 掩码、轮循周期、最近检测时间、备注、连接错误
- **近 90 天可用率色条**：每天一格（绿 ≥99% / 橙 ≥90% / 红 / 灰无数据），status-page 风格，悬浮显示当日可用率
- **近 24 小时走势图**：可用率（绿）+ 平均延迟（蓝）双轴折线，区分「刚好这轮慢」和「一直慢」
- 可用模型标签云（点击复制模型名，附 24h 可用率徽标）
- 不可用 / 未探测列表：**每个模型旁显示具体失败原因**（模型不存在 404 / 鉴权失败 / 速率受限 / 服务端错误 / 超时 / 未探测）
- **双击服务商列表行任意位置**即可打开详情

### 6. 日志

- 运行日志实时滚动（新增服务商、检测开始/完成、通知成功/失败、配置变更等）
- 按级别着色（info / warn / error / debug）
- **级别下拉过滤 + 按服务商过滤**（日志行内含 `[服务商名]` 标记）
- **日志文件管理**：列表显示磁盘日志文件（大小 / 时间），可打开目录或删除单个文件（仅接受本工具命名规则的文件名）
- 同时落盘到数据目录 `logs/aipm-YYYYMMDD.log`

### 7. 系统集成

- 系统托盘常驻：显示主界面 / 立即检测全部 / 退出；关闭窗口仅隐藏到托盘
- **托盘菜单逐服务商状态**：右键菜单直接列出每个服务商的状态与可用模型数（超过 15 个折叠汇总），点击直达详情
- **全局暂停检测**：托盘勾选项 / 仪表盘按钮一键暂停全部自动轮循，手动检测不受影响；恢复时错过周期的立即补检
- **托盘图标状态染色**：绿 = 全部在线，橙 = 有异常，红 = 有离线 / 鉴权失败，一眼看出整体健康度
- 单实例锁：重复启动自动唤起已有窗口
- 快捷键：`Ctrl+R` 立即检测全部、`F5` 重载界面、`F12` 开发者工具、`Ctrl+Q` 退出

## 界面预览

**仪表盘**：在线 / 异常 / 离线 / 鉴权失败统计、最近检测结果与未读告警。

![仪表盘：状态统计、最近检测与错误详情](docs/images/screenshot-dashboard.png)

**服务商列表**：状态、可用模型、延迟、检测周期、变动上报开关与 24 小时时间加权可用率。

![服务商列表：多服务商状态与可用率一览](docs/images/screenshot-providers.png)

**通知通道**：八种通道的健康状态与配置，微信 / QQ / 钉钉 / Telegram / 飞书 / Slack / Server酱 / 自定义 Webhook。

![通知：通道健康与各通道配置](docs/images/screenshot-notify.png)

**备份与还原**：手动 / 自动备份、覆盖或合并还原、每日自动备份记录。

![备份与还原：创建备份、还原方式与自动备份记录](docs/images/screenshot-backup.png)

**设置**：按分类标签组织的外观与启动、检测选项、告警策略、SLO 目标、网络代理、历史与日志、邮件日报。

![设置：分类标签、外观与启动、快捷键与更新检查](docs/images/screenshot-settings.png)

桌面监控台设计：系统 UI 字体、三层文本颜色、16px 圆角卡片、32/36px 控件与清晰键盘焦点。浅色使用灰蓝背景与白色卡片，深色使用分层深灰蓝表面；蓝色强调主操作和选中导航，绿、红、橙表达健康、故障与警告。全部图标沿用 24×24 viewBox 的线性 SVG，常规显示 16px、描边 1.5；快捷键使用独立按键块，图表与日志使用等宽标注。

---

## 系统架构

```
┌──────────────────────────────────────────────────────────────┐
│                        Electron 应用                          │
│                                                              │
│  ┌─────────────── 主进程 (main.js) ────────────────┐          │
│  │                                                 │          │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────┐   │          │
│  │  │ store.js │  │scheduler │  │  notifier.js │   │          │
│  │  │ 数据持久化│←─│  调度器   │→ │  通知发送     │───┼──→ 微信   │
│  │  └──────────┘  └────┬─────┘  └──────────────┘   │───→ QQ    │
│  │                     ↓                            │───→ 钉钉  │
│  │  ┌──────────┐  ┌──────────┐                     │          │
│  │  │ logger.js│  │detector.js│──→ Provider API     │          │
│  │  │ 日志系统  │  │ 检测引擎  │   (/v1/models 等)   │          │
│  │  └──────────┘  └──────────┘                     │          │
│  └──────────────────────┬──────────────────────────┘          │
│                         │ IPC (contextBridge)                 │
│  ┌──────────────────────┴──────────────────────────┐          │
│  │            渲染进程 (preload.js 沙箱桥接)          │          │
│  │                                                 │          │
│  │  index.html + styles.css + app.js + icons.js    │          │
│  │  仪表盘 / 服务商 / 统计 / 通知 / 备份 / 设置 / 日志 │          │
│  └─────────────────────────────────────────────────┘          │
└──────────────────────────────────────────────────────────────┘
```

### 进程职责划分

| 进程 | 文件 | 职责 |
|------|------|------|
| 主进程 | `main.js` | 应用生命周期、窗口/托盘管理、IPC Handler 注册、检测结果落库与变动判定 |
| 主进程模块 | `src/store.js` | providers.json 读写（原子 JSON 持久化），便携版/安装版数据目录自适应 |
| 主进程模块 | `src/scheduler.js` | 每 Provider 独立定时器、并发池（默认 4）、手动检测去重、周期变更热重载 |
| 主进程模块 | `src/detector.js` | HTTP(S) 探测引擎：模型列表拉取、逐模型可用性探测、失败原因分类 |
| 主进程模块 | `src/notifier.js` | 8 通道通知（企业微信 / OneBot v11 QQ / 钉钉加签 / Telegram / 飞书 / Slack / Server酱 / 自定义 Webhook）+ 通道健康记录 |
| 主进程模块 | `src/alerts.js` | 故障消抖、恢复、静默/维护窗口、冷却；状态随配置落盘 |
| 主进程模块 | `src/history.js` | 按天 JSONL 历史、可用率、鉴权失败计数 |
| 主进程模块 | `src/mailer.js` | SMTP 日报，证书校验与探测分开 |
| 主进程模块 | `src/baseline.js` | 可用模型基线差集，避免轮询误报 |
| 主进程模块 | `src/logger.js` | 内存环形缓冲（600 条）+ 按天落盘 + 实时订阅推送 |
| 预加载脚本 | `preload.js` | contextBridge 暴露类型安全的 `window.aipm` API（`contextIsolation: true`，`nodeIntegration: false`） |
| 渲染进程 | `renderer/*` | 无框架原生 SPA：视图切换、状态渲染、事件委托、弹窗/Toast |

### IPC 通道清单

| 通道 | 方向 | 说明 |
|------|------|------|
| `state:get` / `state-changed` | R→M / M→R | 全量状态快照拉取与推送 |
| `provider:add` / `update` / `delete` / `deleteMany` | R→M | 服务商 CRUD |
| `provider:clone` | R→M | 创建停用的无凭据配置副本 |
| `provider:checkNow` / `checkAll` | R→M | 手动检测（批量/全部） |
| `provider:toggleEnabled` | R→M | 启用/停用轮循 |
| `global:set` | R→M | 全局通知与检测选项 |
| `history:slo` | R→M | 独立滚动窗口的时间加权可用率、覆盖率与错误预算 |
| `notify:test` | R→M | 通道测试消息 |
| `logs:get` / `logs:clear` / `log:line` | R→M / M→R | 日志拉取、清除与实时推送 |
| `app:version` | R→M | 读取应用版本号 |
| `open:path` | R→M | 打开数据/日志目录 |

---

## 实现方案

### 检测流水线（detector.js）

```
detect(provider)
  ├─ GET  {base}/v1/models          ← Bearer 鉴权，20s 超时
  │    ├─ 失败 → status=down, error="连接失败: ..."
  │    └─ 成功 → 提取模型列表（OpenAI/Ollama/数组格式自适应）
  │
  └─ 对稳定排序后的前 probeLimit(=20) 个模型并行 POST /v1/chat/completions
       body: { model, messages:[{role:"user",content:"ping"}], max_tokens:1 }
       ├─ 2xx + JSON + 断言通过  → 可用
       ├─ 400 / 413 / 422        → 严格模式失败；仅兼容模式且无断言、无配额错误时可达
       ├─ 404                    → 不可用「模型不存在」
       ├─ 401 / 403              → 不可用「鉴权失败或无权限」
       ├─ 429                    → 不可用「请求速率受限」
       ├─ 5xx                    → 不可用「服务端错误」
       ├─ 超时                    → 不可用「探测请求超时」
       └─ 超出上限                → 未探测（不计入不可用）
```

### 变动判定与通知触发（main.js）

```
applyResult(provider, result):
  prev = snapshot(provider)                    // {status, modelsAvailable}
  diff = diffBaseline(已确认可用基线, 本轮可用/不可用/未探测/初始未知目录)
  modelChanged = diff.added.length > 0 || diff.lost.length > 0
  decision = alerts.evaluate(全局策略, provider, prev, diff)
  dispatchAlerts(decision.alerts)              // 静默/维护保留待发送事件
  alerts.noteDelivery(provider, event, result) // 成功交付后确认，失败重试
```

通知消息示例：

```
【AI Provider 模型变动】
服务商：Provider B
状态：up → degraded　可用模型 0/3
失去可用：gpt-5.6-terra, gpt-5.6-luna
时间：2026/9/11 10:56:03
```

### 通知通道实现（notifier.js）

| 通道 | 端点 | 请求体 | 鉴权 |
|------|------|--------|------|
| 企业微信 | 群机器人 Webhook | `{ msgtype:"text", text:{ content } }` | key in URL |
| QQ (OneBot v11) | `{base}/send_private_msg` 或 `/send_group_msg` | `{ user_id \| group_id, message }` | `Authorization: Bearer <token>`；校验响应 `retcode===0` |
| 钉钉 | 自定义机器人 Webhook | `{ msgtype:"text", text:{ content } }` | 加签：`timestamp + "\n" + secret` 的 HMAC-SHA256 Base64 附到 URL；校验响应 `errcode===0` |
| Telegram | `{apiBase}/bot{token}/sendMessage` | `{ chat_id, text }` | token in URL |
| 飞书 | 自定义机器人 Webhook | `{ msg_type:"text", content:{ text } }` | 可选加签 `timestamp + "\n" + secret`；校验响应 `code===0` |
| Slack | Incoming Webhook | `{ text }` | URL 自带凭据；非 2xx 视为失败 |
| Server酱 | `sctapi.ftqq.com/{key}.send`（`SCT` 开头）或 `sc.ftqq.com/{key}.send` | 表单 `title` + `desp` | key in URL |
| 自定义 | 用户填写的任意 HTTP(S) URL | `{ text }`，模板与请求头可覆盖 | 由自定义请求头决定 |

`channelEnabled(globalCfg, ch)` 判定「开关打开 **且** 凭据/目标齐全」，只有为真的通道才参与广播；单个通道抛错不影响其它通道，错误计入该通道健康记录。

**通道健康（`notify-health.json`）**：每次真实发送（含「测试」按钮）调用 `noteResult(channel, ok, err)`，记录 `{ fails, lastOkAt, lastFailAt, lastError }`。渲染层拿到的是 `selfmon.notifyHealth` 深拷贝，按「开关 + 配置完整性 + 记录」渲染五态：

| 状态 | 条件 | 展示 |
| --- | --- | --- |
| 未使用 | 通道开关关闭 | 灰点 + `未使用` |
| 配置不完整 | 开关打开但缺 Webhook / Token / 目标 | 灰点 + `配置不完整` |
| 已启用 · 待发送 | 开关打开且配置完整，但还没有发送记录 | 灰点 + `已启用 · 待发送` |
| 正常 | 配置完整且 `lastOkAt` 存在、`fails === 0` | 绿点 + `正常 · 最后成功 {t}` |
| 连续失败 | 配置完整且 `fails > 0` | 红点 + `连续失败 {n} 次 · {t}`，悬停显示 `lastError` |

凭据被清除时（`global:clearSecrets`）对应通道的健康记录同步重置，避免新凭据沿用旧结论。

### 调度器设计（scheduler.js）

- **每 Provider 一个绝对定时器**：周期变更即时重置，避免漂移；执行完一轮后从最新配置重新计算下轮间隔
- **并发池**：全局默认 4 并发（可配 1–16），队列 + 去重（同一 Provider 检测中不接受重复手动触发）
- **停用语义**：`enabled=false` 清除定时器、自动队列并取消在途检测；保留配置，重新启用后恢复

### 数据持久化（store.js）

- 存储位置：`%APPDATA%/ai-provider-monitor/providers.json`
  - 便携版（Portable）：自动切换到 exe 同级 `AIPM-Data/` 目录（U 盘随行）
  - 支持 `AIPM_DATA_DIR` 环境变量覆盖（测试隔离用）
- 写入策略：配置修改即时原子替换并在失败时回滚；检测结果与告警运行态以 2 秒防抖保存，退出时等待通知交付并收尾。JSONL 历史按文件串行追加，查询和退出等待在途写入。

### 安全模型

- `contextIsolation: true` + `nodeIntegration: false`，渲染进程无法触达 Node API
- CSP：`default-src 'self'`，杜绝外部脚本注入
- API Key 仅存本地 JSON，界面传输已掩码，`publicProvider()` 序列化时剥离明文
- 所有渲染层插入点经过 `escapeHtml()` HTML 转义，防 XSS

---

## 技术特点

1. **轻量业务内核** — 网络与 JSONL 历史使用 Node 内置模块；运行依赖包括 electron-updater、https-proxy-agent、nodemailer 和 exceljs，邮件与 Excel 导出按需加载
2. **四态语义判定** — 在线、模型异常、离线与鉴权失败分别展示
3. **失败原因可解释** — 每个不可用模型都带人类可读原因，而非简单布尔
4. **格式自适应** — 同时兼容 OpenAI / Ollama / 数组三种模型列表响应
5. **精确变动检测** — 区分初始未知目录与已确认可用模型，轮询首次覆盖不误报新增；静默和失败交付后保留待发送事件
6. **可测试架构** — 模块冒烟、单元、缺陷回归和真实主进程集成测试覆盖检测/调度/通知/历史与页面路径；提供 `--smoke-test` 应用级自检
7. **便携部署** — Portable 版数据随 exe 目录走，即拷即用
8. **纯 Node 生成图标** — SDF 有符号距离场算法绘制圆角方块 + 心电折线，输出多尺寸 ICO（16/32/48/64/256），无图像处理依赖
9. **一致的 SVG 图标集** — 25+ 图标统一 24×24 viewBox / stroke 1.5 / round cap，常规 16px，导航 18px
10. **数据随行** — 单文件 JSON 存储，可直接备份/迁移/手工编辑

---

## 安装与运行

### 环境要求

- Windows 10/11 x64（本程序打包目标平台）
- 开发模式需要 Node.js ≥ 22.12

### 方式一：安装版（推荐）

1. 运行 `dist-v1.6.2/AIProviderMonitor-1.6.2.exe`（本次验收产物；默认 `npm run dist` 输出到 `dist/`）
2. 按向导选择安装目录（默认安装到用户目录）
3. 完成后从桌面 / 开始菜单启动「AI Provider Monitor」

### 方式二：便携版

直接运行 `dist-v1.6.2/AIProviderMonitor-Portable-1.6.2.exe`，无需安装。数据保存在 exe 同级 `AIPM-Data/` 目录，整个目录拷贝到 U 盘即可随行。

### 方式三：开发模式

```bash
# 安装依赖（注意：若全局 npm 配置了 omit=dev 需加 --include=dev）
npm install --include=dev

# 若 Electron 二进制下载缓慢，用镜像补装
npm_config_electron_mirror=https://npmmirror.com/mirrors/electron/ node node_modules/electron/install.js

# 启动应用
npm start

# 运行测试
npm test                # 模块冒烟测试（35 用例，mock HTTP 服务器，纯 Node）
npm run test:unit       # 单元测试（定时器、基线、健康落盘、日报去重等）
npm run test:regression # 审计缺陷与 SLO 口径回归（本地模拟端点）
npm run test:integration # 正常 main.js 启动 + 真实 preload/IPC + 页面业务路径
npm run test:package -- dist-v1.6.2 # 对本轮打包应用执行隔离启动与 IPC 验收
npm run app-test        # Electron 应用级自检（主进程 + 模块加载 + 资源存在性）
npm run renderer-test   # 渲染层自检（真实 BrowserWindow，校验 CSP 与共享模块加载）
npm run ui-check        # 七页布局、对比度、键盘交互及表单检查（隔离数据）
npm run i18n-check      # i18n 缺键校验（扫描 tx() 与 data-i18n）

# 代码规范
npm run lint            # ESLint 检查
npm run lint:fix        # ESLint 自动修复
npm run format          # Prettier 格式化

# 打包（NSIS 安装包 + 便携版）
npm run dist
```

普通修复、界面调整和重复编译保持当前版本号；只有明确发布新版本时再调整 `package.json` 与锁文件版本。当前同版本重编译命令如下，安装版与便携版文件名均保持 1.6.2：

```powershell
npm run dist -- --config.electronDist=node_modules/electron/dist --config.directories.output=dist-v1.6.2
npm run test:package -- dist-v1.6.2
```

当前 UI 约定：设置默认显示「外观与启动」，使用分类标签切换检测、告警、SLO、网络、历史及邮件配置；可切至「全部设置」。切换分类保留输入内容，跨页面返回时恢复本次会话的滚动位置。服务商列表显示筛选结果与选中数量，可一键清空筛选；通知健康卡可直接定位对应配置。服务商宽表在自身容器内横向滚动，日志使用独立筛选栏。

---

## 操作使用说明

### 1. 添加服务商

1. 切换到「服务商」页签，点击右上角 **新增服务商**
2. 选择适用模板（原生 Ollama 使用 `/api/tags` + `/api/chat`），然后填写：
   - **供应商名称**：如 `OpenAI` / `内部网关`
   - **URL**：API 根地址，如 `https://api.openai.com` 或 `http://192.168.1.100:3000`
   - **API Key**：服务方的密钥（本地 Ollama 等无鉴权服务可留空）
   - **轮循周期**：默认 5 分钟，数值 + 单位（秒/分/时/天/周/月/年）
   - **模型变化时上报**：开启后模型变动会推送通知
   - **备注**：可选
3. 高级配置可设置鉴权、端点、能力矩阵、断言、通知路由、维护、代理和服务商 SLO 目标；下方显示实际请求端点。保存和测试连接使用同一份有效配置。
4. 保存后立即纳入轮循；列表可启停、克隆。克隆副本保持停用，补充凭据后点击启用。

### 2. 手动检测

- **单个**：列表行右侧 ↻ 按钮
- **批量**：勾选多个 → 工具栏「检测」按钮
- **全部**：菜单栏 文件 → 立即检测全部（或 `Ctrl+R`）、仪表盘右上角「检测全部」、托盘菜单「立即检测全部」

### 3. 批量管理

- **全选 / 取消全选**：工具栏三态勾选框，仅操作当前筛选结果
- 批量删除与批量检测都作用于当前勾选集合，删除需二次确认
- 搜索框支持名称 / URL / 备注 模糊过滤（全选仅作用于筛选可见项）

### 4. 查看模型详情

- 点击列表中服务商**名称**，或**双击行任意位置**、双击仪表盘最近检测条目
- 弹窗中：绿色标签为可用模型，红色条目为不可用模型及其失败原因；点击任意模型名复制到剪贴板

### 5. 配置微信通知（企业微信群机器人）

1. 在 PC 端微信打开一个**企业微信群**（没有可自行创建内部群）
2. 群右上角 **「…」→ 群机器人 → 添加机器人**，创建并命名（如「状态监控」）
3. 复制弹出的 Webhook 地址（形如 `https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=xxxx`）
4. 粘贴到 通知 → 微信 → Webhook 地址，打开开关，点击 **发送测试消息** 验证

### 6. 配置 QQ 通知（OneBot v11）

1. 准备一个 QQ 小号作为机器人，部署任一 OneBot v11 实现：
   - [NapCat](https://github.com/NapNeko/NapCatQQ)（推荐，Windows 友好）
   - [Lagrange.OneBot](https://github.com/LagrangeDev/Lagrange.Core)
   - go-cqhttp（已停维护但仍可用）
2. 在机器人端**开启 HTTP 服务端**（NapCat `servers.httpServers` / go-cqhttp `servers.http`），监听端口默认 `5700`
3. 机器人配置了 `access_token` 的话，同步填入程序「Access Token」栏
4. 程序内填写：**机器人 HTTP 服务地址**（如 `http://127.0.0.1:5700`）、**上报目标**（QQ 号或群号）、**上报类型**（私聊/群聊）
5. 打开开关，点击 **发送测试消息** 验证

### 7. 配置钉钉通知（自定义机器人）

1. 钉钉群 → 群设置 **「…」→ 机器人 → 添加机器人 → 自定义（通过 Webhook 接入）**
2. 安全设置三选一（推荐**加签**）：
   - **加签**：复制 `SEC` 开头密钥填入程序「加签密钥 SECRET」栏
   - **自定义关键词**：填入 `监控`（本程序消息标题含该词，直接命中）
   - **IP 地址段**：填写本机公网 IP
3. 复制 Webhook 地址（形如 `https://oapi.dingtalk.com/robot/send?access_token=xxxx`）
4. 粘贴到 通知 → 钉钉 → Webhook 地址，打开开关，点击 **发送测试消息** 验证

> 三种通知通道相互独立，可同时启用；某通道故障不影响其它通道推送。服务商必须单独打开「模型变化时上报」开关才会推送。

### 8. 检测选项（设置页签）

- **启动时自动开始检测**：应用启动即按各服务商周期开始轮循
- **并发检测数**：同时检测的服务商数量上限（1–16），服务商多且周期短时可调大
- **点击关闭按钮时**：隐藏到托盘（默认，后台继续监控）或直接退出程序

### 9. 日志

- 切换到「日志」页签实时查看运行日志，右上角可按级别 / 按服务商 / 关键字过滤、关闭自动滚动、清除日志、打开日志目录
- 「清除」仅清空界面显示，磁盘日志文件保留；底部「日志文件」卡片可删除单个磁盘文件
- 日志文件按天滚动：`%APPDATA%/ai-provider-monitor/logs/aipm-YYYYMMDD.log`

### 10. 托盘与退出

- 点击窗口 ✕ 的行为由 设置 → 点击关闭按钮时 决定：默认隐藏到系统托盘（后台持续轮循），托盘双击或右键「显示主界面」恢复
- 托盘右键菜单：显示主界面 / 立即检测全部 / 暂停检测（勾选）/ 逐服务商状态（点击直达详情）/ 退出
- 真正退出：托盘右键 → 退出，或菜单 文件 → 退出（`Ctrl+Q`）；若关闭行为设为「退出程序」，点 ✕ 即退出

---

## 项目结构

```
AIProviderMonitor/
├── main.js                  # Electron 主进程入口：生命周期/窗口/托盘/未读队列/状态快照 + IPC 装配
├── preload.js               # contextBridge 预加载桥接
├── package.json             # 依赖与 electron-builder 打包配置
├── src/                     # 主进程业务模块
│   ├── store.js             #   JSON 持久化（providers.json）
│   ├── scheduler.js         #   周期调度器（定时器 + 并发池）
│   ├── detector.js          #   检测引擎（模型列表 + 逐模型探测）
│   ├── httpRequest.js       #   可取消、有绝对超时的公共请求生命周期
│   ├── providerTemplates.js #   浏览器/主进程共用协议模板与端点解析
│   ├── notifier.js          #   8 通道通知（微信/QQ/钉钉/Telegram/飞书/Slack/Server酱/自定义）
│   ├── alerts.js            #   告警策略引擎（失败消抖 / 恢复通知 / 冷却 / 静默时段）
│   ├── history.js           #   历史采样与可用率统计（JSONL 分片 + 分位数 + CSV 导出）
│   ├── durfmt.js            #   周期时长工具（主进程与渲染层共用，双模导出）
│   ├── transfer.js          #   服务商批量导入 / 导出（JSON/CSV/文本）
│   ├── backup.js            #   备份与还原（手动 + 每日自动）
│   └── logger.js            #   日志（内存缓冲 + 按天落盘 + 订阅）
│   ├── mailer.js            #   SMTP 日报
│   ├── updater.js           #   electron-updater 懒加载
│   ├── baseline.js          #   模型变动基线
│   ├── httpguard.js         #   重定向时剥离跨源鉴权头
│   ├── report.js            #   状态报告生成（CSV / 自包含 HTML / Excel）
│   ├── ipc/                 #   IPC handler 按域拆分（providers/global/history/backup/transfer/misc）
│   └── providerSchema.js    #   导入/备份字段归一
├── renderer/                # 渲染进程（无框架 SPA）
│   ├── index.html           #   七视图布局（含统计）+ 弹窗
│   ├── styles.css           #   桌面监控台设计系统与浅色/深色主题
│   ├── app.js               #   状态渲染与交互逻辑
│   └── icons.js             #   手绘 SVG 图标集（25+）
├── scripts/
│   └── gen-icons.js         # SDF 算法生成应用图标（PNG/ICO + 托盘状态角标）
├── assets/                  # 运行时图标（随 asar 打包；build/ 是构建资源不入包）
│   ├── icon.ico             #   多尺寸应用图标（托盘 / 窗口）
│   └── icon-ok/warn/err.png #   托盘状态染色角标
├── docs/images/             # README 使用的产品介绍图与界面截图
├── tests/
│   ├── smoke.js             # 模块冒烟测试（35 用例，mock 服务器）
│   ├── unit-logic.js        # 定时器、基线、重定向、告警补发等单测
│   ├── regressions.js       # 审计缺陷、SLO、报表与 SMTP/TLS 回归
│   ├── integration.js       # 正常启动、真实 preload/IPC 与页面业务路径
│   ├── package-smoke.js     # 最终 asar 一致性与解包/便携程序隔离验收
│   ├── app-smoke.js         # Electron 应用级自检（--smoke-test）
│   ├── renderer-check.js    # 渲染层自检（真实窗口加载 + CSP 校验）
│   ├── ui-check.js          # 七页布局、对比度、表单、键盘和健康状态检查
│   └── i18n-check.js        # i18n 缺键校验（扫描 tx() 与 data-i18n）
├── .eslintrc.json           # ESLint 规则
├── .prettierrc.json         # Prettier 格式化配置
├── build/
│   ├── icon.ico             # 多尺寸应用图标（构建期：安装器 / exe 资源）
│   └── icon.png             # 256×256 PNG
└── dist-v1.6.2/          # 本次验收产物（npm run dist 默认输出 dist/）
    ├── AIProviderMonitor-1.6.2.exe          # NSIS 安装包
    ├── AIProviderMonitor-Portable-1.6.2.exe # 便携版
    └── SHA256SUMS-1.6.2.txt                 # 校验和
```

## 数据文件格式

```json
{
  "global": {
    "notifyWeixinEnabled": true,
    "weixinWebhook": "https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=xxx",
    "notifyQQEnabled": false,
    "qqWebhook": "",
    "qqTarget": "",
    "qqTargetType": "private",
    "qqToken": "",
    "notifyDingtalkEnabled": true,
    "dingtalkWebhook": "https://oapi.dingtalk.com/robot/send?access_token=xxx",
    "dingtalkSecret": "SECxxx",
    "autoStartCheckOnLaunch": true,
    "concurrency": 4,
    "closeAction": "tray"
  },
  "providers": [
    {
      "id": 1789094153749,
      "name": "xxx",
      "url": "http://xxx.xxx.xxx.xxx:3000",
      "apiKey": "sk-...",
      "intervalSec": 300,
      "notifyOnModelChange": true,
      "note": "",
      "enabled": true,
      "status": "up",
      "modelsTotal": 8,
      "modelsAvailable": ["model-a", "model-b"],
      "modelsUnavailable": [],
      "modelDetails": [{ "id": "dead-model", "ok": false, "note": "模型不存在（HTTP 404）" }],
      "checkedAt": 1789094153726,
      "lastError": null,
      "modelChanged": false
    }
  ]
}
```

数据目录内的其他文件：

| 文件 | 内容 |
| --- | --- |
| `providers.json` | 主配置（global + providers） |
| `notify-health.json` | 通知通道健康记录（最近成功 / 失败时间、连续失败次数、最后错误） |
| `history/hist-YYYYMMDD.jsonl` | 按天追加的检测采样 |
| `history/mhist-YYYYMMDD.jsonl` | 按天追加的单模型探测结果 |
| `logs/aipm-YYYYMMDD.log` | 运行日志（超限切分为 `.1` / `.2`） |

---

## 常见问题

**Q: 检测显示「在线」但可用模型为 0？**
状态为「异常（degraded）」：服务本身可达、能返回模型列表，但所有模型探测失败。展开详情查看每个模型的具体原因（最常见是 API Key 无权限或额度耗尽）。

**Q: 探测会影响服务商计费吗？**
每轮对每个模型发送一次 `max_tokens=1` 的最小请求，消耗极小。模型很多时可以把探测方式设为仅列表，或使用默认单轮上限 20 并开启轮询覆盖。

**Q: 通知收到了但钉钉提示 sign not match？**
「加签密钥 SECRET」与服务商机器人安全设置中的密钥不一致，或机器人实际使用的是关键词/IP 白名单校验却误填了密钥栏。两种校验方式二选一。

**Q: QQ 测试消息失败 retcode=xxx？**
确认 OneBot 实现的 HTTP 服务已开启且端口正确；`access_token` 两端一致；上报目标 QQ 号/群号正确且机器人有权限发送。

**Q: 通道已经启用了，为什么健康面板还显示「未使用」？**
面板按「开关 + 配置完整性」判定：开关打开但没填 Webhook / Token / 目标会显示「配置不完整」，配置完整但还没发过消息显示「已启用 · 待发送」。点该通道的「测试」按钮即可看到结果，成功后立刻变绿。

**Q: 关闭窗口后程序还在运行？**
默认行为——关闭隐藏到托盘，后台轮循继续。可在 设置 → 点击关闭按钮时 改为「退出程序」；随时可通过托盘菜单或 `Ctrl+Q` 退出。

**Q: 数据备份与迁移？**
复制 `%APPDATA%/ai-provider-monitor/` 整个目录（便携版为 exe 同级 `AIPM-Data/`），包含全部配置与日志。

---

## 友情链接

- [Linux.do](https://www.linux.do)

## 许可证

MIT
