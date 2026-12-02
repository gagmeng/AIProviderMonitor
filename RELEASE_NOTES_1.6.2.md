# AI Provider Monitor v1.6.2

v1.6.2 修复检测错误判定的两处边界：上游风控封禁被误报为 API Key 失效，以及上游错误详情中的凭据回显；同时修复服务商表单「清除已保存」状态下重新输入新值被丢弃的问题。正式发布版本、应用内版本、安装包和标签统一为 **1.6.2**。

本版不含新功能与界面改版；应用外观和操作方式与 v1.6.1 一致，升级无需迁移配置或历史。

## 缺陷修复

### 检测判定

- **上游风控封禁不再误报密钥失效**：模型列表返回 403、且响应包含 `bulk probe guard`、`distinct models in Ns`、IP 封禁等上游防护特征时，直接判定为离线并提示「上游防护拦截」，不再进入鉴权失败分支，也不再对该结果做无意义的重试。单模型探测阶段命中同类响应时，该模型标注「上游防护拦截」并保留上游原文，服务商状态按现有规则聚合为异常（degraded），错误信息提示降低单轮探测数/探测频率或等待解封。真实 401/403 鉴权错误仍然判定为鉴权失败（authfail）。
- **错误详情可读且脱敏**：非 2xx 响应现在把上游错误正文压缩为单行（优先取 JSON 的 `error.message` / `message`，否则取原始文本），截断 180 字后拼入错误信息，AI 网关和兼容站返回的具体原因不再只剩「HTTP 403」。写入状态、历史与告警前，正文中的 `sk-` / `rk-` / `pk-` 密钥、`Bearer` / `Basic` 凭据和 AK 形态串统一替换为 `***`，避免上游回显的凭据出现在界面、历史记录和通知中。

### 服务商表单

- **清除已保存后重新输入即视为替换**：API Key、自定义请求头和专用代理在「保存时将清除」状态下输入非空值时，自动撤销清除意图、恢复按钮与提示占位，保存时写入新值。修复原先「点击清除后粘贴新 Key，保存却清空旧值并丢弃新值」的问题。

## 验证

| 项目 | 命令 | 结果 |
| --- | --- | --- |
| 模块冒烟 | `npm test` | 35 通过 / 0 失败 |
| 单元逻辑 | `npm run test:unit` | 31 通过 / 0 失败 |
| 缺陷回归 | `npm run test:regression` | 39 通过 / 0 失败（新增 4 项本轮缺陷场景） |
| 真实主进程集成 | `npm run test:integration` | 22 项通过（含清除后重输密钥与请求头） |
| UI 布局与交互 | `npm run ui-check` | 七页、多宽度、浅深色、中英文与表单检查通过 |
| 应用/渲染自检 | `npm run app-test` / `npm run renderer-test` | 通过，无运行错误或 CSP 拦截 |
| 规范与翻译 | `npm run lint` / `npm run i18n-check` / `git diff --check` | 通过；237 个扫描翻译键无缺失 |
| 包内容与启动 | `npm run test:package -- dist-v1.6.2` | 通过；37 份源码/资源一致，解包版与 Portable 的启动、IPC、主要功能与正常退出验证 |

测试使用临时数据目录、本地 HTTP fixture 与隐藏窗口，凭据均为虚构值。

## 下载

- `AIProviderMonitor-1.6.2.exe`：Windows x64 NSIS 安装包。
- `AIProviderMonitor-Portable-1.6.2.exe`：Windows x64 免安装便携版。
- `latest.yml` / `AIProviderMonitor-1.6.2.exe.blockmap`：自动更新元数据。
- `SHA256SUMS-1.6.2.txt`：安装产物校验值。

安装包未配置代码签名证书。

构建完成时间：2026-12-02 11:28（UTC+8）。安装版 126,322,924 字节，Portable 112,897,495 字节；`latest.yml` 的版本、安装包大小和 SHA-512 与文件匹配。

## 升级说明

- 从 v1.6.1 退出托盘程序后覆盖安装；配置、历史和告警状态可继续使用，无需手动迁移。
- 若此前把上游风控封禁误判为密钥失效，升级后对应服务商的错误信息会显示为「上游防护拦截」，建议按提示降低单轮探测数或探测频率。
- Portable 数据位于 EXE 同级 `AIPM-Data/`；迁移便携版时保留该目录。

## SHA-256

```text
f64d0f4faab95ef7c35b47ef3ae04ae24e7d01fa1569626069bd7b95e1baeff5  AIProviderMonitor-1.6.2.exe
6959d06f676b2fa9c4c3680245f9b4266f0975668128c8d5b882f2f95030b0fb  AIProviderMonitor-Portable-1.6.2.exe
```

**完整变更**：[v1.6.1...v1.6.2](https://github.com/gagmeng/AIProviderMonitor/compare/v1.6.1...v1.6.2)
