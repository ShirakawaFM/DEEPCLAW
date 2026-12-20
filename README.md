<div align="center">

<img src=".github/media/cover.svg" width="100%" alt="DEEPCLAW · Windows / Models / Interface" />

**面向 Windows 的 DeepSeek Harness 模型选择器扩展，移植自 dsh-connect-autoclaw。**

[项目简介](#项目简介)　 · 　[与上游的差异](#与上游的差异)　 · 　[权限与隐私](#权限与隐私)

[dsh-connect-autoclaw](https://github.com/Lumi-dev-i/dsh-connect-autoclaw) （上游） · 零配置 · token 只在宿主进程解密 · 附积分状态条

[![Version](https://img.shields.io/badge/version-0.3.0--win.2-5EEAD4?style=flat-square)](https://github.com/ShirakawaFM/DEEPCLAW/releases)
[![License](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square)](LICENSE)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?style=flat-square&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![AutoClaw2](https://img.shields.io/badge/AutoClaw2-%E5%B7%B2%E7%99%BB%E5%BD%95-ffd66e?style=flat-square)](https://autoglm.aminer.cn/)
[![DeepSeek Harness](https://img.shields.io/badge/DeepSeek%20Harness-0.2.x-4D6BFE?style=flat-square)](https://github.com/deepseek-ai/deepseek-harness)
[![Upstream](https://img.shields.io/badge/upstream-Lumi--dev--i-8b5cf6?style=flat-square)](https://github.com/Lumi-dev-i/dsh-connect-autoclaw)
[![Stars](https://img.shields.io/github/stars/ShirakawaFM/DEEPCLAW?style=social&label=Stars)](https://github.com/ShirakawaFM/DEEPCLAW/stargazers)

作者：**ShirakawaFM / 白川方明** · 上游：**Lumi-dev-i / miumiu**

</div>

> ⚠️ **非官方项目，与智谱（Z.ai / Zhipu）、DeepSeek、AutoClaw 没有任何隶属或背书关系。** 本插件复用你自己在 AutoClaw2 桌面端里的登录态去调用智谱官方网关，产生的用量计入你自己的账号额度。请遵守智谱的服务条款，不要转售或共享网关地址。
>
> **关于凭据，说清楚**：解密动作发生在 DSH 宿主进程里，密文是 AutoClaw2 自己落在 `%APPDATA%\Roaming\AutoClaw-official` 下的 `account-credentials.enc`。解出来的 access token **只在宿主进程内存中使用，不写日志、不写文件、不发给浏览器**；浏览器状态条拿到的只有打码后的手机号和积分数字。所有文件操作都在本机，没有任何上报。
>
> 解密依赖 Windows 当前用户的 DPAPI，所以只有登录同一个 Windows 账号的进程能读出 token——这恰好也是 AutoClaw2 自己保护凭据的边界。

---

## 目录

- [项目简介](#项目简介)
- [与上游的差异](#与上游的差异)
- [为什么不是 dsh-autoclaw-bridge](#为什么不是-dsh-autoclaw-bridge)
- [功能特性](#功能特性)
- [模型一览](#模型一览)
- [安装](#安装)
- [使用说明](#使用说明)
- [工作原理](#工作原理)
- [Windows 凭证层移植细节](#windows-凭证层移植细节)
- [权限与隐私](#权限与隐私)
- [兼容性与已知限制](#兼容性与已知限制)
- [常见问题 FAQ](#常见问题-faq)
- [开发与调试](#开发与调试)
- [致谢](#致谢)
- [许可证与免责声明](#许可证与免责声明)
- [English Summary](#english-summary)

---

## 项目简介

AutoClaw2（智谱 GLM 桌面 Agent）登录之后，本机其实已经有一个随时可用的模型网关：一个短期的 access token、一组带上下文窗口标注的模型目录、一条 OpenAI 兼容的 SSE 通道。对 DeepSeek Harness 的用户来说，缺的只是把它们翻译成 DSH 的 provider 契约。

**DEEPCLAW 是 [dsh-connect-autoclaw](https://github.com/Lumi-dev-i/dsh-connect-autoclaw) 的 Windows 移植版**，不是新写的轮子：上游把「直接读 AutoClaw2 落盘的加密凭据、解出 token、签名调网关」这条完整链路做成了零依赖的 DSH 插件，DEEPCLAW 保留它的全部架构，只把 macOS 专属的凭证层换成了 Windows 实现。在上面的链路上，我用真实网关验证过：凭证解出、对话流式返回、usage 统计齐活，宿主状态路由能拿到打码手机号和积分余额。

一个命名说明：**DEEPCLAW 是这个项目的名字**；插件的内部 id（package name、bundle id、状态路由路径）保持上游的 `dsh-connect-autoclaw` 不变——DSH 用 package name 做装载契约，改名意味着已装用户必须重装，不值得。模型下拉里的分组名也仍叫 **AutoClaw**，因为那组模型本来就属于 AutoClaw。

## 与上游的差异

完整、诚实的差异清单。除此之外的代码与上游 v0.3.0 逐行一致。

### 改了什么

| # | 文件 / 行为 | 上游 v0.3.0（macOS） | 本仓库（Windows） |
| --- | --- | --- | --- |
| 1 | **账号目录定位** | `~/Library/Application Support/AutoClaw*/accounts` | `%APPDATA%\Roaming\AutoClaw-official\accounts`（自动扫描 `AutoClaw*` 目录族） |
| 2 | **解密主密钥来源** | 钥匙串：`security find-generic-password -s "AutoClaw Safe Storage"` | `Local State → os_crypt.encrypted_key`（剥 `DPAPI` 前缀）→ Windows DPAPI `CryptUnprotectData` → 32 字节 masterKey |
| 3 | **密钥派生** | `pbkdf2Sync(password, "saltysalt", 1003, 16, "sha1")` | 无派生，DPAPI 解出的即是 32 字节 AES-256 key |
| 4 | **对称解密** | AES-128-CBC，IV = 16 个空格 | AES-256-GCM，12 字节 nonce + 16 字节 auth tag |
| 5 | **密文布局** | `"v10" + AES-128-CBC 密文` | `"v10" + 12B nonce + AES-256-GCM 密文 + 16B tag`（与 Chromium OSCrypt 的 Windows 方案一致） |
| 6 | **版本号读取** | PlistBuddy 读 `Info.plist`，兜底 `2.4.2` | 读 AutoClaw2 的 `resources\app\package.json`，兜底 `2.6.0` |
| 7 | **积分接口 `X-Tm` 头** | 硬编码 `"mac"` | 平台感知：win32 → `"win"`（gateway.js 原本就是平台感知的，这里对齐） |
| 8 | **平台判定** | 无分支，纯 mac 实现 | `src/credentials.js` 内按 `process.platform` 分支，mac 逻辑原样保留 |

### 新增了什么

| 文件 | 说明 |
| --- | --- |
| `assets/banner.svg` | 项目 banner（本 README 顶部） |
| `README.md` | 全文重写：Windows 安装路径、与上游的差异清单、与 dsh-autoclaw-bridge 的选型对比 |

### 什么没动

- `gateway.js`（网关签名头、SSE 解析）、`translate.js`（DSH ⇄ OpenAI 翻译）、`catalog.js`（模型目录）、`client.js`（积分状态条）、`index.js`（LlmAdapter 与路由注册）——**逐行与上游一致**；
- `cordis.patch.yml`、插件内部 id、状态路由路径 `/plugins/dsh-connect-autoclaw/status`——保持不变，已装用户的 profile 无需任何迁移；
- `LICENSE`（MIT，上游版权保留）、`.github` 下 CI / Release 工作流（build 与语法检查是平台无关的，照常工作）。

### 一个诚实的说明

`credentials.js` 在 Windows 上解一次 DPAPI 主密钥需要 spawn 系统自带的 `powershell.exe`（`CryptUnprotectData` 藏在 .NET 的 `ProtectedData` 里）。主密钥在进程内缓存，每个 DSH 进程只解一次；除此之外的解密全部是 Node 内置 crypto 的纯内存操作。

## 为什么不是 dsh-autoclaw-bridge

社区里另一个常见选择是 [zuig/dsh-autoclaw-bridge](https://github.com/zuig/dsh-autoclaw-bridge)，它起一个本地 bridge 进程，从 AutoClaw 的 `http://127.0.0.1:18432/get_token` 拿 token。这个方案在 AutoClaw2 上跑不通，原因写在它的 token 服务实现里：

| | dsh-autoclaw-bridge | 本插件 |
| --- | --- | --- |
| 取 token 方式 | 调 AutoClaw 的 `/get_token` 本地服务 | 直接解密 AutoClaw2 落盘的凭据文件 |
| AutoClaw2 的拦截 | token 服务校验调用进程族（netstat 反查 PID + 父进程链），只放行 Zwork / AutoClaw 家族进程，DSH 直接 `403 not_family_domain` | 不经过该服务，无此问题 |
| 额外进程 | 需要常驻一个 bridge（占用 8457 端口） | 无，全部在 DSH 宿主进程内完成 |
| 模型目录来源 | 插件内置写死 + 手动同步按钮 | 每次都读 AutoClaw2 自己刷新的 `remote-snapshot.json` |
| token 轮换 | bridge 拿到的是短期 token，过期需重启 | 每次请求都重读凭据文件，AutoClaw 刷新后自动跟上 |

一句话：AutoClaw2 把 `/get_token` 锁死给了自家进程，绕开它的合法方式就是别去要 token——用你自己账号已经落盘的那份。

## 功能特性

| 功能 | 说明 |
| --- | --- |
| **零配置 provider** | 装上即用，模型下拉多出 **AutoClaw** 分组，模型目录直读 AutoClaw2 自己刷新的快照 |
| **完整对话** | OpenAI 兼容 SSE，流式回复、推理档位（low / high / max）、多模态输入、token 用量统计 |
| **工具调用** | DSH 的工具协议与网关的 function calling 双向翻译，读文件、跑命令照常 |
| **积分状态条** | 选中 AutoClaw 模型时出现在模型选择器左侧，点开浮层看账户 / 总积分 / 即将到期 / 更新时间，支持手动刷新 |
| **门控省流量** | 状态条只在选中 AutoClaw 时出现且发起请求；切到其它 provider 立即消失且不再轮询 |
| **网关契约封装** | `appId/appKey` 签名头、`X-*` 全套头部、system 指纹文案都由插件组装，无需手工配置 |
| **跨平台凭证层** | macOS（钥匙串）与 Windows（DPAPI + AES-256-GCM）双实现，按平台自动选择 |
| **零运行时依赖** | 纯 ESM，`lib/` 由 `src/` 直接拷贝，无打包步骤；DPAPI 借用系统自带的 Windows PowerShell |

## 模型一览

模型目录直读 AutoClaw2 的 `runtime/model-catalog/remote-snapshot.json`，快照缺失时退回内置兜底。以 2.6.0 客户端实测为例：

| 模型 id | 显示名 | 上下文 | 最大输出 | 输入 | 推理档位 |
|---|---|---|---|---|---|
| `zai_auto` | Auto | 1,048,576 | 393,216 | 文本+图片 | low / high / max |
| `zai_auto-fast` | Auto-Fast | 1,048,576 | 131,072 | 文本+图片 | low / high / max |
| `zai_glm-x-preview` | GLM-5.4 | 1,048,576 | 307,200 | 文本+图片 | low / high / max |
| `zaicoding_glm-5.3` | GLM-5.3 | 1,048,576 | 307,200 | 文本 | low / high / max |
| `zai_glm-5.3-flash` | GLM-5.3-Flash | 1,048,576 | 131,072 | 文本+图片 | low / high / max |
| `zai_glm-5.3-flashx-legal` | GLM-5.3-FlashX-Legal | 307,200 | 131,072 | 文本+图片 | low / high / max |

> 日常建议用 `zai_glm-5.3-flash`（免费额度档）。`zaicoding_glm-5.3` 及以上需要相应的会员套餐，用量计入你自己的账号。实际可用模型以 AutoClaw2 的快照为准，随客户端版本可能变化。

## 安装

### 环境要求

- **Windows 10 / 11**（macOS 请直接用上游 Lumi-dev-i 版本，或本仓库保留的 mac 凭证逻辑也能跑）
- 本机已安装 **AutoClaw2 且已登录**（存在 `%APPDATA%\Roaming\AutoClaw-official\accounts\<key>\account-credentials.enc`）
- **DeepSeek Harness 0.2.x**（依赖 `@deepseek-ai/dsh-llm` 的 `LlmAdapter` 契约，DSH 自带）
- Windows PowerShell 5.1（系统自带，仅用于调 DPAPI 解一次主密钥，结果在进程内缓存）

### 方式一：DSH 插件管理器（推荐）

```powershell
git clone https://github.com/ShirakawaFM/DEEPCLAW.git dsh-connect-autoclaw
cd dsh-connect-autoclaw
node scripts/build.mjs   # src/ → lib/；仓库里已包含构建产物，可跳过
```

> 目录名保持 `dsh-connect-autoclaw` 即可，DSH 认的是 package name，不是目录名。

然后打开 DSH 的 **设置 → 插件 → 添加插件**，选择克隆出来的目录并启用，按提示重启 DSH。

### 方式二：从 Release 包安装

从 [Releases](https://github.com/ShirakawaFM/DEEPCLAW/releases) 下载 `dsh-connect-autoclaw-0.3.0.tgz`，解包到 profile 的 `node_modules/dsh-connect-autoclaw`，并在 profile 的 `package.json` 里确认 `dsh.profile.bundles` 含 `dsh-connect-autoclaw`，重启 DSH。

### 验证

装好后打开任意会话：

1. 模型下拉出现 **AutoClaw** 分组和上面表格里的模型；
2. 选 `zai_glm-5.3-flash` 发一句话 → 流式回复正常；
3. 带工具的请求（读文件、跑命令）→ 工具调用正常；
4. 选中 AutoClaw 时，输入区模型选择器左侧出现 `积分 xx,xxx ▾` 状态条，点开有账户浮层。

## 使用说明

- **推理档位**：在模型选择器上选 AutoClaw 模型后，会出现 `low / high / max` 三档，对应请求里的 `reasoning_effort`。
- **图片输入**：`zai_auto`、`zai_auto-fast`、`zai_glm-5.3-flash` 等支持图片的模型可直接拖图进对话。
- **积分状态条**：点 `积分 xx,xxx ▾` 展开浮层；`⟳ 刷新` 会带 `?refresh=1` 强制绕过宿主 60 秒快照缓存。每 2 分钟自动刷新，页签隐藏时暂停。
- **多账号**：插件取「`account-credentials.enc` 修改时间最新」的账号目录，AutoClaw2 里切换登录后无需动插件。

## 工作原理

```
DSH agent loop
  → ctx.llm.stream({ provider:"autoclaw", model:"zai_glm-5.3-flash" })
  → AutoClawAdapter.stream()
    1. 读 %APPDATA%\Roaming\AutoClaw-official\Local State → os_crypt.encrypted_key
       DPAPI(CryptUnprotectData) → 32 字节 AES-256 masterKey（进程内缓存）
    2. 读 account-credentials.enc
       "v10" | 12B nonce | AES-256-GCM 密文 | 16B tag → accessToken / refreshToken
    3. 读 runtime/model-catalog/remote-snapshot.json → 模型目录
    4. 组装网关签名头（X-Auth-Sign = md5(appId & ts & appKey)）与契约 system 指纹
    5. POST https://autoglm-acceleration-api.zhipuai.cn/autoclaw-proxy/proxy/autoclaw/chat/completions（SSE）
    6. OpenAI SSE → DSH chunk 协议（text / reasoning / tool-call / usage / finish）
```

浏览器侧的状态条走另一条路：`GET /plugins/dsh-connect-autoclaw/status` → 宿主校验 Host 与 Origin 都是本机回环 → `StatusService` 带 access token 调 `agent-assetmgr` 积分接口 → 60 秒缓存 → 只把脱敏 JSON 还给浏览器。

## Windows 凭证层移植细节

上游 `credentials.js` 的 macOS 逻辑与本仓库的 Windows 逻辑对照（完整差异清单见[与上游的差异](#与上游的差异)）：

| | macOS（上游） | Windows（本仓库） |
| --- | --- | --- |
| 主密钥来源 | 钥匙串 `"AutoClaw Safe Storage"` 条目 | `Local State → os_crypt.encrypted_key` → DPAPI |
| 派生方式 | PBKDF2(saltysalt, 1003, sha1) → 16 字节 | DPAPI 直接解出 32 字节，无派生 |
| 对称解密 | AES-128-CBC，IV = 16 个空格 | AES-256-GCM，12 字节 nonce + 16 字节 auth tag |
| 失败行为 | 报「无法读取钥匙串」 | auth tag 校验失败即抛错，不静默给错数据 |

两点实现说明：

1. **DPAPI 通过系统 PowerShell 调用**（`CryptUnprotectData` 在 .NET 的 `ProtectedData` 里），解出的 masterKey 在进程内缓存，每个 DSH 进程只解一次，之后解凭据文件就是纯内存 AES；
2. **GCM 校验是真实校验**——AutoClaw2 升级换密钥方案时会在这一步显式失败，而不是静默给出错数据。

## 权限与隐私

- **access token 不出宿主进程**：解密发生在 DSH 宿主进程内存里；不落盘、不写日志、不进配置。浏览器只拿到脱敏 JSON（手机号打码、无任何 token 字段）。
- **状态路由有回环守卫**：`/plugins/dsh-connect-autoclaw/status` 校验 Host 与 Origin 必须是本机回环地址，非本机来源直接 403。
- **网关只调官方域名**：`autoglm-acceleration-api.zhipuai.cn`，与 AutoClaw2 桌面端自己的出口一致；无任何第三方中转。
- **本插件不收集、不上传任何数据**；账号目录、凭据、日志全部留在本机。

## 兼容性与已知限制

- **需要 AutoClaw2 保持登录**。token 随凭据文件轮换——插件每次请求都重读文件，AutoClaw2 自己刷新后无需任何操作；但如果你在 AutoClaw2 里退出登录，凭据文件被删，插件会报 `MISSING_CREDENTIAL`。
- **网关 `appId/appKey` 是内置默认值**，随客户端版本可能变化；若某天签名失效，可在插件配置里用 `appId` / `appKey` 覆盖，不用改代码。
- **AutoClaw2 未运行也能聊天**：凭据是落盘的，插件不需要 AutoClaw2 进程活着；但模型快照不会更新、积分条会显示「缓存」。
- **`context-profile.enc`、`maas-access-token.enc` 等其它加密文件本插件不读取**，只碰 `account-credentials.enc` 这一个文件。
- **DPAPI 与 Windows 用户绑定**：换 Windows 账号（或以服务身份）运行 DSH 时解不开密钥，会显式报错。
- **上游更新合并**：`git pull upstream main` 即可同步上游改进；若上游后续自己支持 Windows，凭证层可能冲突，届时以能跑的为准。

## 常见问题 FAQ

**Q：和 zuig/dsh-autoclaw-bridge 比怎么选？**
A：AutoClaw2 上选本插件。bridge 方案的 token 服务被 AutoClaw2 的进程族白名单拦截（403 `not_family_domain`），装上也拿不到 token；本插件不依赖那个服务。

**Q：和上游 Lumi-dev-i/dsh-connect-autoclaw 怎么选？**
A：macOS 用户直接用上游；Windows 用户用本仓库。两者的 provider 契约、模型目录、网关行为完全一致，凭证层按平台各走各的。

**Q：会消耗我的 AutoClaw 会员/积分吗？**
A：会。走的就是你账号自己的额度，和你在 AutoClaw2 里对话等价。积分条上的数字就是同一份钱包数据。

**Q：模型下拉里没有 AutoClaw 分组？**
A：确认插件在 DSH 插件页处于启用状态、DSH 已重启；再确认 AutoClaw2 至少登录过一次（存在 `account-credentials.enc`）。

**Q：报 `DPAPI 解密钥失败`？**
A：确认 DSH 和 AutoClaw2 是在**同一个 Windows 用户**下运行的。DPAPI 的密钥按用户隔离，换用户或以服务身份运行解不开。

**Q：报 401 / 403 网关错误？**
A：大概率是 token 过期且 AutoClaw2 未在线刷新，打开 AutoClaw2 让它续一次 token 再试；也可能是上游改了签名参数，用插件配置覆盖 `appId` / `appKey`。

**Q：为什么不把插件 id 也改成 DEEPCLAW？**
A：DSH 用 package name 做装载契约，改名意味着所有已装用户必须卸载重装。DEEPCLAW 是项目名，`dsh-connect-autoclaw` 是插件 id——名字和 id 分离是刻意的。

## 开发与调试

```powershell
git clone https://github.com/ShirakawaFM/DEEPCLAW.git dsh-connect-autoclaw
cd dsh-connect-autoclaw
node scripts/build.mjs          # src/ → lib/（纯拷贝，无打包）
node --check lib\client.js      # 语法检查
```

模块契约（CI 里会跑）：`lib/index.js` 导出 `name = "dsh-connect-autoclaw"`、`inject = ["llm"]`、`apply(ctx, config)`；`lib/client.js` 是 `window.__ModuleLoader__.load(...)` 形态，`inject = ["slots"]`。

单测凭证层（不进 DSH 也能跑）：

```powershell
node --input-type=module -e "import('./lib/credentials.js').then(m=>console.log(m.readAutoClawCredentials().accessToken.slice(0,20)))"
```

会打印 token 前缀，验证解密链路是否健康；完整 token 不要粘贴到任何地方。

## 致谢

- [Lumi-dev-i/dsh-connect-autoclaw](https://github.com/Lumi-dev-i/dsh-connect-autoclaw)（MIT）：本仓库的上游。provider 架构、网关契约封装、SSE 翻译、积分状态条全部来自它，DEEPCLAW 的工作是把凭证层移植到 Windows。
- [zuig/dsh-autoclaw-bridge](https://github.com/zuig/dsh-autoclaw-bridge)：最早的 AutoClaw↔DSH 桥接尝试，本仓库 README 里关于 AutoClaw2 token 白名单的分析参考了它的踩坑。

## 许可证与免责声明

[MIT](LICENSE)。上游版权（c）2026 miumiu（github.com/Lumi-dev-i）保留；Windows 移植部分同样以 MIT 提供。

本插件与智谱（Z.ai / Zhipu）、DeepSeek、AutoClaw 无隶属或背书关系；AutoClaw2 的凭据文件格式与网关契约均无官方承诺，随客户端更新可能失效。使用产生的账号额度消耗与合规责任由使用者自负。

## English Summary

**DEEPCLAW** plugs your locally signed-in AutoClaw2 (Zhipu GLM desktop agent) into DeepSeek Harness as a first-class LLM provider — streaming chat, tool calling, reasoning effort levels, and a credits badge next to the model picker.

It is the **Windows port** of [Lumi-dev-i/dsh-connect-autoclaw](https://github.com/Lumi-dev-i/dsh-connect-autoclaw), which is macOS-only upstream. The credential layer is swapped: the 32-byte AES master key is DPAPI-unprotected from `Local State → os_crypt.encrypted_key`, and `account-credentials.enc` is decrypted with AES-256-GCM (`v10` prefix, 12-byte nonce, 16-byte tag) — replacing upstream's keychain + saltysalt PBKDF2 + AES-128-CBC scheme. The status route now also sends a platform-aware `X-Tm` header instead of a hardcoded `mac`.

Everything else — gateway signing, SSE translation, model catalog, tool calling, the credits badge, plugin ids and routes — is line-for-line upstream v0.3.0. See [Differences from upstream](#与上游的差异) for the full change list.

Requirements: Windows 10/11, AutoClaw2 installed and signed in, DeepSeek Harness 0.2.x. Install by cloning and adding the directory in DSH's plugin manager, then restart. MIT licensed; upstream copyright retained.

<img src=".github/media/signature.svg" width="100%" alt="ShirakawaFM" />
