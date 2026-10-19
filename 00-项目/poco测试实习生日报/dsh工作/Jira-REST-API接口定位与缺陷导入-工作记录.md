# 2026-10-18｜Jira REST API 的接口定位与缺陷导入

**项目**：Poco 测试 · Jira 自动化测试接入与缺陷导入
**今日主题**：把「Jira 怎么做自动化测试和缺陷导入」从方案层面一路追到接口层面——先给路径，再定位入口，最后拿真实抓包翻译成能直接发的请求

## 今日一句话

4 轮问答里，我把一个模糊的「怎么做」拆成了三层：3 条接入路径 → 自建实例的 base URL 怎么拼 → 一份真实 `QuickCreateIssue.jspa` 抓包的 15 行字段翻译，最终收敛到「不重放 Web 表单、改走 `POST /rest/api/2/issue`」这一个可执行结论。

## 我做了什么

| 事项 | 我的投入 | 结果 |
| --- | --- | --- |
| 提出并收敛问题 | 先问「Jira 怎么做自动化测试和缺陷导入」，答完再补问「我的意思是我要怎么找到 Jira REST API」 | 确认真正卡点在**接口入口**，不在方案选型；把讨论从「写脚本」拉回「URL 怎么拼」 |
| 对比接入路径 | 拆原生 REST API / 测试管理插件（Xray、Zephyr）/ Jira Automation 三条路 | **3 条**路径的适用边界各 1 条结论，含代价对比 |
| 拉缺陷导入接口链路 | 建单、查重、批量、附件、关联父级逐个定位 method + path | **5 个**核心接口 + **3 个**必须提前探明的字段坑（ADF、customfield ID、issuetype 名称） |
| 定位实例 base URL | 从 `serverInfo` 探 deploymentType，再按「站点根路径 + `/rest/api/2/`」拼 | **1 套** URL 拼装规则 + **6 个**路径族 + **4 种**反查接口的办法 |
| 拆解真实表单抓包 | 把 `jira.pocolab.com` 的 `QuickCreateIssue.jspa` 负载逐字段翻译成 REST JSON | **15 行**字段映射表：13 个 issue 字段 + 2 类非业务条目 |
| 判断表单能否重放 | 识别 `atl_token` / `formToken` 的性质与生命周期 | 结论：**不重放**，抓包降级为「字段清单」 |
| 提出越权质疑 | 针对 issue navigator 的 `jql=` query string 参数，追问权限校验发生在哪一层 | **1 个**待实测假设 + **1 套**「减法 / 加法」判断标准 |
| 整理成可落地产物 | create.json 骨架 + PowerShell / curl 两种调用写法 | **1 份**请求体 + **2 种**调用方式 + **2 个**中文编码坑 |
| 归档 | 把整轮对话整理成本记录 | 工作记录 **1 份** |

## 关键判断

| 发现 | 判断 | 改变 |
| --- | --- | --- |
| 第一轮我拿到的是「3 条实现路径 + 完整脚本」，但追问是「怎么找到 REST API」 | 卡点不在方案选型，在**入口**——不知道 base URL 怎么拼、有哪些路径族，再完整的脚本也落不了地 | 回答重心从「写什么代码」整体移到「URL 怎么来」：`serverInfo` 探类型 → 拼 base URL → 认路径族 → 用 `/myself` 验证认证 |
| 抓到的请求是 `QuickCreateIssue.jspa`，带 `atl_token` 和 `formToken` | 这是 **UI 传输层**，令牌与会话绑定且一次性，重放要同时维护 Cookie + 令牌 + 302 跳转，升级或换主题就可能失效；REST 才有契约和结构化错误码 | 不重放 JSPA。把这份抓包**降级为字段清单**，改走 `POST /rest/api/2/issue` |
| `customfield_10219=10300`、`customfield_10503=10206` 是裸数字，且表单里显示的是字段 ID 不是中文名 | 很可能是 select 的 option id，但数字字段 / 级联选择 / 用户选择器的 JSON 形态完全不同，猜错必 400 | 先跑 `createmeta` 拿 `schema.type` 和 `allowedValues`，再定 body 形态；不靠猜 |
| `assignee = -1` | 这是 JSP 侧「自动分配」的**哨兵值**，REST 里没有这个枚举 | 整个字段**省略**（不传即默认经办人），而不是原样传 -1 |
| `description` 里是 `*【前置条件】*` 这种 wiki 标记 | Server/DC 的 `/rest/api/2` 收的是 wiki 纯文本，转 HTML 或 ADF 反而会坏——这也反证不该套用 Cloud v3 的写法 | 原样搬，只把中间的不间断空格规整成 `\n\n` |
| `?jql=project = "STUD" ORDER BY created DESC` 整串参数客户端可任意改 | JQL 是**过滤条件**不是授权决策：权限在搜索执行层强制，参数只能做**减法**（缩小结果集），不能做**加法**（突破权限）。真正的风险不在参数本身，而在 ① 权限方案 / 问题安全级别配置过宽 ② JQL 进 query string 后落在访问日志、Referer、浏览器历史造成信息泄露 | 验证方式定为**低权限账号对比测试**：同一 JQL 分别打有权限 / 无权限项目，期望后者返回 0 条——而不是靠读代码推理 |

## 今日成长

- 从「把'找 API'当成要翻文档或找人要的事」→ 到「知道它是『站点根路径 + `/rest/api/2/` + 资源』的固定拼装，一条 `serverInfo` 就能同时确认实例类型和 baseUrl」
- 从「抓到什么请求就想复用什么请求」→ 到「能区分 Web UI 传输层与契约化 REST 层，并判断 `atl_token`、`fieldsToRetain`、`dnd-dropzone` 这些参数根本不属于业务字段」
- 从「看到数字 ID 直接往 body 里填」→ 到「先 `createmeta` 勘察 `schema.type` 与 `allowedValues`，再决定用 `{"id":...}` 还是字符串」
- 从「把'参数可篡改'直接等同于'越权'」→ 到「按『权限在哪一层强制、参数只能做减法还是加法』来判断，并意识到日志层面的信息泄露是独立风险」

## 数据与产出

| 指标 | 数值 | 说明 |
| --- | --- | --- |
| 对话轮次 | **4 轮问答** | 方案 / 入口 / 真实抓包 / 越权质疑各 1 轮 |
| 接入路径对比 | **3 条** | 原生 REST、Xray / Zephyr、Jira Automation |
| 实例路径族 | **6 个** | `/rest/api/3`、`/rest/api/2`、`/rest/agile/1.0`、`/rest/servicedeskapi`、`/rest/builds/0.1`、`/rest/deployments/0.1` |
| 缺陷导入核心接口 | **5 个** | 建单、JQL 查重、批量、附件、关联父级 |
| 接口反查办法 | **4 种** | DevTools Network、官方文档、实例内置 restbrowser、OpenAPI 导入 Postman |
| 表单字段映射 | **15 行** | 13 个 issue 字段 + 2 类非业务条目 |
| 自定义字段 | **3 个** | `customfield_10219` / `10503` / `10109`，前 2 个类型待确认 |
| 剔除的非业务条目 | **2 类** | `atl_token`/`formToken`（XSRF）、`fieldsToRetain`/`dnd-dropzone`（纯前端） |
| 字段勘察命令 | **3 组** | project、createmeta、components+versions |
| 中文编码坑 | **2 个** | PowerShell 需 `UTF8.GetBytes()`、curl 用 `--data-binary @file` |
| 落地清单 | **7 条** | 字段探明、指纹去重、限流重试、降级不阻断、密钥管理、责任边界、失败分类 |
| 交付文件 | **1 份** | 本工作记录 |

**说明**：以上数字均可回溯至本次对话原文；对话本身未出现日期，标题日期按本次归档时间 2026-10-18 标注（待核）。

## 明日计划

- 在能访问内网的机器上跑 `GET /rest/api/2/serverInfo`，确认实例版本与 baseUrl（重点看有没有 context path，如 `/jira/rest/api/2/...`）
- 跑 `createmeta`（`projectIds` + `issuetypeIds` + `expand`），锁定 `customfield_10219` / `10503` 的 `schema.type` 与 `allowedValues`
- 用最小 body（project + issuetype + summary）先发通一次建单，再逐字段补齐，每加一个字段回读一次校验
- 申请低权限测试账号，做 JQL 越权对比验证；同时查 `mypermissions` 确认项目级权限边界
- 把 create.json 参数化抽成脚本，接进缺陷自动导入流程
- **遗留**：核对本次讨论的实际发生日期，若早于 10-18 则调整标题日期

---

## 附：本次对话形成的可复用产物

### 1. 表单字段 → REST 字段映射（15 行）

| 表单字段 | 值示例 | REST JSON | 处理 |
| --- | --- | --- | --- |
| `pid` | xxx | `"project": {"id": "xxx"}` | 建议换成 `{"key": "ABC"}` 更可读 |
| `issuetype` | xxx | `"issuetype": {"id": "xxx"}` | 直搬 |
| `summary` | 测试-即时删除 | `"summary": "..."` | 直搬 |
| `components` | 10203 | `"components": [{"id": "10203"}]` | 数组，单值也要包 |
| `versions` | 10401 | `"versions": [{"id": "10401"}]` | 数组 |
| `customfield_10219` | 10300 | `"customfield_10219": {"id": "10300"}` | 类型待确认 |
| `priority` | 2 | `"priority": {"id": "2"}` | 直搬 |
| `customfield_10503` | 10206 | `"customfield_10503": {"id": "10206"}` | 类型待确认 |
| `customfield_10109` | （空） | — | 省略 |
| `description` | `*【前置条件】*...` | `"description": "..."` | 原样搬 wiki 标记 |
| `assignee` | -1 | — | **省略**，不传即自动分配 |
| `labels` | （空） | — | 省略 |
| `issuelinks` | relates to | `"update": {"issuelinks": [...]}` | 表里未选目标 issue，实际为空 |
| `atl_token` / `formToken` | xxx | — | **剔除**，REST 用 PAT |
| `fieldsToRetain` / `dnd-dropzone` | — | — | **剔除**，纯前端 |

### 2. create.json 骨架

```json
{
  "fields": {
    "project":   { "id": "<pid>" },
    "issuetype": { "id": "<issuetype>" },
    "summary":   "测试-即时删除",
    "components": [ { "id": "10203" } ],
    "versions":   [ { "id": "10401" } ],
    "priority":   { "id": "2" },
    "customfield_10219": { "id": "10300" },
    "customfield_10503": { "id": "10206" },
    "description": "*【前置条件】*\n\n*【测试步骤】*\n1、\n\n*【测试结果】*\n\n*【预期结果】*\n\n*【样机编号】*"
  }
}
```

调用：`POST /rest/api/2/issue`，`Authorization: Bearer <PAT>`，`Content-Type: application/json; charset=utf-8`。

### 3. 接口定位四步

1. **探类型**：`GET /rest/api/2/serverInfo` → 看 `deploymentType` 与 `baseUrl`
2. **拼路径**：站点根路径（含 context path）+ `/rest/api/2/` + 资源
3. **验认证**：`GET /rest/api/2/myself` → 返回用户信息即通
4. **查方言**：`/project`、`/field`、`/createmeta`、`/project/{key}/components|versions` 把实例的真实配置导成配置表
