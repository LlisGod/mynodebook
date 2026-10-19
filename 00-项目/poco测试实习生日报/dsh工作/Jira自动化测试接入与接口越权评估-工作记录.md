# 2026-09-15｜Jira 自动化测试接入与接口越权评估

**项目**：Poco 测试团队 · Jira（jira.pocolab.com，自建 Server/DC）缺陷流程自动化预研
**今日主题**：把 Jira 从「手工提 Bug 的网站」拆成可编程对象，收尾时又给自己的方案踩了一脚越权刹车

## 今日一句话

我用一个晚上把 Jira 的接入路径从「听说要买插件」一路拆到「字段 ID 和 XSRF 令牌」这一层，确认了我的实例是自建 Server/DC、落地只能走 `/rest/api/2/issue`；而真正让我警觉的不是接口怎么写，是收尾自查时发现——**会让我这套东西越权的不是 Jira，是"谁在执行这条查询"**。

## 我做了什么

| 事项 | 我的投入 | 结果 |
| --- | --- | --- |
| 接入路线选型 | 横向对比 3 条路线：原生 REST API / 测试管理插件（Xray、Zephyr）/ Jira Automation 无代码 | 定下「插件回传结果 + 原生 API 建缺陷」组合，理由是缺陷落库规则（去重、标签、必填字段）必须自己控 |
| 结果回传口径 | 梳理 JUnit XML 的上传方式 | 拿到 Xray 的两条路径（`import/execution/junit`、`/cucumber`）与 Zephyr Scale 的 `automations/executions/junit`；抓到关键约束：**用例必须带 `TEST-` 前缀 key，否则只会变成匿名新用例** |
| 定位 REST 入口 | 从「找不到接口」到自己能拼出 URL | 归纳出「`/rest/api/<版本>/` + 站点 context path」的拼法，并整理出 6 类互相独立的 API 前缀（platform v2/v3、agile 1.0、servicedeskapi、builds 0.1、deployments 0.1） |
| 反查接口的四种手段 | 逐个验证可用性 | 定下优先级：DevTools 抓 XHR ＞ `serverInfo` 定类型 ＞ `createmeta` 定字段 ＞ OpenAPI（`swagger-v3.v3.json`）导 Postman（该地址实测返回 200 JSON） |
| 翻译真实抓包 | 拆解自己从 `QuickCreateIssue.jspa` 抓到的一份表单 | 17 个键归并为 **13 个 issue 字段 + 2 个 XSRF 令牌 + 2 个前端字段**，逐条映射成 `/rest/api/2/issue` 的 JSON（见附录） |
| 标注未决项 | 逐字段核类型 | 圈出 **3 个必须实测才能定的点**：两个 customfield 的字段类型、`assignee=-1` 的处理方式 |
| 越权自查 | 对着自己的方案反查缺陷面 | 查到 2 个与本次场景直接相关的历史 CVE，并把「先查版本、再写代码」定成顺序 |

## 关键判断

| 发现 | 判断 | 改变 |
| --- | --- | --- |
| 抓包里带 `atl_token` 和 `formToken` | 这是 XSRF 令牌，一次性且绑会话；重放表单要先取页面拿 token、再带 Cookie 回投，任一环变了就断，且 JSPA 属内部实现、无兼容承诺 | 放弃「重放表单」，改走 `/rest/api/2/issue` 契约接口；**把这份抓包降级为"字段清单"用**，不再当接口地址 |
| 表单里 `customfield_10219=10300`、`customfield_10503=10206` 都是纯数字 | 数字 ID 大概率是单选列表，但级联选择 / 数字字段 / 用户选择器的格式完全不同，硬套 `{"id":...}` 有 400 风险 | 把 `createmeta` 的 `schema.type` 勘察提为**动手前置动作**：先拿类型和 allowedValues，再写 body，不猜 |
| `assignee` 传的是 `-1` | `-1` 是 JSP 的「自动分配」哨兵值，REST 里没有这个值；照抄会出错 | 改成**整个字段省略**，让 Jira 走项目默认经办人 |
| 一直在纠结「这条 JQL 会不会越权」 | JQL 只是过滤器：`ORDER BY`、`startIndex`、`layoutKey`、`columnConfig` 都是查询/展示层参数，Jira 在服务端会强制注入权限子句，无权项目返回 0 条 | 把问题从「payload 干不干净」改问成「**这条查询是以谁的身份执行**」——身份才是边界 |
| 顺着版本线查到 CVE-2021-39127（匿名可访问 QueryComponent JQL 端点，影响 `<8.5.10` 与 `8.6.0~<8.13.1`）和 CVE-2020-14179 | 我的实例若落在这两个区间且没打补丁，「越不越权」就不取决于我怎么写，而取决于补丁 | 定死顺序：**先 `serverInfo` 查版本，再谈接口设计**；并把「绝不用管理员 token 代用户执行 JQL」写成本方案红线 |
| 从外网访问 `jira.pocolab.com` 解析到内网地址 | 我这边**无法替自己验证**任何一条命令，全部实测都得在内网做；且内网常见自签证书会干扰脚本 | 交付物从「我跑通的结果」改为「待我执行的命令清单 + 已预埋编码/证书/429 处理的脚本」，并明确标注未闭环项 |

## 今日成长

- 从「Jira 就是一个提 Bug 的网页」→ 到「知道它至少分 6 层 API，且 Cloud 与 Server 的路径、认证方式、description 格式（ADF vs 纯文本）全不一样」
- 从「找接口靠翻文档碰运气」→ 到「有固定四步：DevTools 抓请求 → `serverInfo` 定类型 → `createmeta` 定字段 → OpenAPI 导 Postman」
- 从「抓包就是拿来照抄的」→ 到「能把一份表单抓包拆成字段清单，再按 REST 契约重写」
- 从「能跑通就行」→ 到「先问三句：这条查询以谁的身份执行？我的实例版本有没有已知洞？中间层会不会放大权限？」
- 从「越权 = payload 有漏洞」→ 到「越权 = 身份错配，最常见的是后端拿高权限账号代查」

## 数据与产出

| 指标 | 数值 | 说明 |
| --- | --- | --- |
| 接入路线对比 | **3 条** | 原生 REST / 测试管理插件 / Jira Automation |
| 结果回传接口梳理 | **3 条** | Xray junit、Xray cucumber、Zephyr Scale junit |
| 独立 API 前缀 | **6 类** | platform v2/v3、agile 1.0、servicedeskapi、builds 0.1、deployments 0.1 |
| 抓包字段拆解 | **17 个键** | 13 个 issue 字段 + 2 个 XSRF 令牌 + 2 个前端字段 |
| 已确定的字段映射 | **11 个** | project / issuetype / summary / components / versions / priority / 2 个 customfield / description，另加「省略 assignee」 |
| 未决待实测项 | **3 个** | `customfield_10219` 类型、`customfield_10503` 类型、`pid`/`issuetype` 对应名称 |
| 关联历史 CVE | **2 个** | CVE-2021-39127、CVE-2020-14179 |
| 可直接复用的命令块 | **9 段** | Python 建单闭环 1、PowerShell 2、curl 4、jq 勘察 1、越权实测 2 |
| 对实例的实际操作 | **0 次** | 内网不可达，全部命令待我在内网执行 |

**说明**：本篇标题日期取会话最后一轮的记录时间 **2026-09-15 20:00（Asia/Shanghai）**；前 3 轮的具体时刻未单独记录，按同一会话处理（待核）。以上数字均可回溯至本次对话原文；本次未对 `jira.pocolab.com` 执行任何请求，属调研与方案设计阶段，不含实测结论。

## 明日计划

- 在内网执行 `GET /rest/api/2/serverInfo`，拿 `version` / `deploymentType`，对照 CVE-2021-39127（`<8.5.10`、`8.6.0~<8.13.1`）与 CVE-2020-14179（修复于 8.5.8 / 8.11.1 / 8.12.0 / 8.13.0 / 8.15.0）判断是否要走补丁流程
- 用一个低权限账号跑 `jql=project=STUD`，确认 `total=0`；若不为 0，先查 `Browse Projects` 是不是给了「Any logged in user」
- 跑 `createmeta`，锁定 `customfield_10219` / `customfield_10503` 的 `schema.type` 与 `allowedValues`
- 用最小 body（project + issuetype + summary）先发通一次建单，再逐字段叠加、每次回读验证
- 把字段映射固化成 `create.json` 模板 + 指纹去重（`fp-<sha1 前 12 位>`）脚本，接入 CI

---

## 附：抓包字段 → REST JSON 映射表

| 表单字段 | 值 | REST 写法 | 处理 |
| --- | --- | --- | --- |
| `pid` | xxx | `"project": {"id": "xxx"}` | 建议换成 `{"key": "项目KEY"}` 更可读 |
| `issuetype` | xxx | `"issuetype": {"id": "xxx"}` | 待确认对应类型名 |
| `summary` | 测试-即时删除 | `"summary": "测试-即时删除"` | 直接搬 |
| `components` | 10203 | `"components": [{"id": "10203"}]` | 数组，单值也要包一层 |
| `versions` | 10401 | `"versions": [{"id": "10401"}]` | 同上 |
| `customfield_10219` | 10300 | `"customfield_10219": {"id": "10300"}` | ⚠️ 类型待 `createmeta` 确认 |
| `priority` | 2 | `"priority": {"id": "2"}` | 直接搬 |
| `customfield_10503` | 10206 | `"customfield_10503": {"id": "10206"}` | ⚠️ 类型待 `createmeta` 确认 |
| `customfield_10109` | （空） | —— | 省略，不传空串 |
| `description` | `*【前置条件】*…` | `"description": "…"` | Server 侧 `/rest/api/2` 收 wiki 标记纯文本，星号加粗原样传，不转 HTML |
| `assignee` | -1 | —— | 省略；`-1` 是 JSP 哨兵值，REST 无此值 |
| `labels` | （空） | —— | 省略 |
| `issuelinks` | relates to | `"update": {"issuelinks": [{"add": {"type": {"name": "Relates"}, "outwardIssue": {"key": "ABC-123"}}}]}` | 表单里只有关联类型下拉、没选目标 issue，实际为空 |
| `atl_token` / `formToken` | xxx | —— | **XSRF 令牌，绝不可传**；REST 用 PAT 认证 |
| `fieldsToRetain` / `dnd-dropzone` | —— | —— | 纯前端 UX 字段，忽略 |

**三个必须先实测的检查点**

1. `customfield_10219` / `customfield_10503` 的 `schema.type` 是 `option`、`number` 还是 `cascadingselect`——决定值该写成 `{"id":...}`、数字还是嵌套对象。
2. `-1` 不能照抄；`assignee` 省略即可走默认经办人。
3. 中文编码：PowerShell 5.1 传字符串会按 ISO-8859-1 编码导致乱码，须用 `[Text.Encoding]::UTF8.GetBytes()`；curl 用 `--data-binary @file` 最稳。
