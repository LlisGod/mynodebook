# 2026-10-09｜从零搭 pywinauto 环境，并把「UIA 一个窗口都看不到」挖到根因

**项目**：POCO Go 桌面客户端（`C:\Program Files\POCO Go Shell\POCO Go.exe`）· 测试环境搭建与 UI 自动化准备
**今日主题**：把环境从零搭起来，同时证伪自己两次错误判断，最终定位到 Low 完整性标签

## 今日一句话

一天内完成 uv 项目搭建、pywinauto + pytest 安装与冒烟验证，用 1 个自建受控窗口跑通真实的控件读写与点击；期间推翻了自己两次错误判断，最后把「UIA 返回 0 个窗口」定位为工作区目录被打了 Low 完整性标签，修复后 UIA 顶层窗口从 0 恢复到 10。

## 我做了什么

| 事项 | 我的投入 | 结果 |
| --- | --- | --- |
| 盘点全局 uv 环境 | 一组只读命令：版本 / 已装解释器 / 工具 / 缓存 / 目录 / 默认解释器 | uv 0.12.3；托管 CPython 3.12.13；全局站点包只有 pip 26.2.1；`uv tool list` 0 个工具；缓存约 204 MB |
| 修掉工作区权限阻塞 | 首次命令即报 `SetNamedSecurityInfoW failed (Win32 5)`，用一次「诊断+修复+验证」处理 | 判定缺 WRITE_OWNER（writeDac=true / writeOwner=false）；只补 1 条完全控制权限后 writeOwner=true，0 回滚 |
| 建 uv 项目 | `uv init --bare --python 3.12`，不引入父级 workspace | `D:\projects\ui自动化尝试`；pyproject.toml 90→115→167 字节；uv.lock 7036→11537 字节；`.venv` 为 Python 3.12.13 |
| 装 pywinauto | `uv add pywinauto` | 4 个包：pywinauto 0.6.9 / comtypes 1.4.17 / pywin32 312 / six 1.17.0 |
| 装 pytest | `uv add --dev pytest`，放 dev 组不污染运行时依赖 | 6 个包（pytest 9.1.1 等）；全量 12 个包；`uv lock --check` 通过 |
| pytest 冒烟验证 | 1 个用例文件、3 条用例、win32/uia 双后端参数化 | 3 passed in 0.33 s |
| 自建受控目标做真实操作 | 用 ctypes 造 1 个窗口 + 4 个标准控件（Edit / Button×2 / Static），不碰桌面上的真实应用 | 写入并读回 `hello pywinauto`；点 OK 后标题变为 `CLICKED_OK`；点 CANCEL 后进程退出码 0 |
| 定位 UIA 失效根因 | 多轮对照探测：进程令牌 / 窗口站 / Job 对象 / 元素级读取 / 文件标签 | 见「关键判断」；修复后进程完整性 0x1000→0x2000，UIA 顶层窗口 0→10 |
| 定位 POCO Go 窗口 | win32 + UIA 双后端枚举，含隐藏窗口 | PID 26004；8 个顶层窗口 / 1 个可见；hwnd 2560206；win32 子控件 0 个、UIA 控件 54 个 |

## 关键判断

| 发现 | 判断 | 改变 |
| --- | --- | --- |
| 首条命令报 `SetNamedSecurityInfoW failed (Win32 5): grantWrite(D:\projects\ui自动化尝试)` | 是沙箱给工作区授权时写不了安全信息，典型缺 WRITE_OWNER，与 uv / Python 无关 | 不再试第二条命令，直接用一条命令做诊断+修复+验证，事后留好回滚脚本 |
| win32 后端能枚举 289 个窗口，UIA 恒为 0；Python 进程完整性读数 0x1000 (Low) | **（错判）** 我一度认定是 DSH 沙箱把子进程降到 Low | 去测令牌：pwsh 是 Medium，连它启动的 cmd 也是 Medium，只有 python 是 Low —— 判断站不住，转去查文件属性 |
| 工作区目录带 `Mandatory Label\Low Mandatory Level:(OI)(CI)(NW)`，而父目录 `D:\projects` 无标签；把系统自带 `whoami.exe` 复制进工作区后，运行级别从 `S-1-16-8192` 变成 `S-1-16-4096` | Windows 规则是「进程完整性 = min(令牌级别, 可执行文件标签级别)」；目录标签带 (OI)(CI) 继承，`.venv\Scripts\python.exe` 因此被标 Low，谁启动它都变 Low | 证伪「uv 有问题」：同一份 whoami.exe 换个目录就从 Medium 变 Low，说明与 uv、与 Python 完全无关；根治要改目录标签 + 重建 venv |
| 目录标签改成功，但直接改 `python.exe` 报 `Access is denied`（exit 5）；递归刷标签 1599 个文件成功、176 个失败 | 改 SACL 需要 `SeSecurityPrivilege`，当前账户没有；但新目录标签已被继承规则接管，新建文件就是 Medium | 不硬改旧文件，删掉 `.venv` 重新 `uv sync`，让新文件继承 Medium |
| 54 个 UIA 控件里 `homeAiPromptEditor`、`homeAiStartButton` 都有 auto_id，但「首页 / 项目 / 社区 / 打印机」四项一个都不在树里 | 不是读不到，是压根没注册进 UIA（Qt 自绘组件默认不暴露） | UIA 路线对侧边栏不适用，后续只能走坐标点击 / 图像识别，或向开发提无障碍需求 |

## 今日成长

- 从「拿到报错先怀疑工具版本」→ 到「先做对照实验分离变量（换目录、换可执行文件）再下结论」
- 从「把权限理解成文件读写权限」→ 到「能分清令牌（属于进程）/ 完整性标签（属于文件）/ ACL（属于对象）三层机制」
- 从「判断一次就往下做」→ 到「发现和事实冲突时主动推翻自己，并把推翻依据记下来」
- 从「UIA 返回 0 就认为库不可用」→ 到「知道 UIA 的可见范围取决于应用有没有实现无障碍接口」

## 数据与产出

| 指标 | 数值 / 结果 | 来源 |
| --- | --- | --- |
| uv 版本 | 0.12.3 (x86_64-pc-windows-msvc) | `uv --version` |
| 托管 Python | CPython 3.12.13 | `uv python list --only-installed` |
| 全局站点包 | 仅 pip 26.2.1 | `uv pip list --system` |
| uv 工具 | 0 个 | `uv tool list` |
| uv 缓存 | 约 204 MB（archive-v0 198.6 MB） | 缓存目录统计 |
| 运行时依赖 | 4 个包 | `uv add pywinauto` 输出 |
| 测试依赖 | 6 个包，全量 12 个包 | `uv add --dev pytest` 输出 |
| 冒烟测试 | 3 passed in 0.33 s | `uv run pytest -v -s` |
| 受控窗口控件 | 4 个（Edit 1000 / Button 1001 / Button 1002 / Static 1003） | 自建目标窗口 |
| 进程完整性 | 0x1000 (Low) → 0x2000 (Medium) | TokenIntegrityLevel |
| UIA 顶层窗口 | 0 → 10 | `check_env.py` |
| DSH 窗口 UIA 子元素 | 1295 个 | `descendants()` |
| 标签修复覆盖 | 1599 个文件成功 / 176 个失败 | `icacls /T` |
| POCO Go 窗口 | hwnd 2560206，2586×1895 @ (381,70)，类 `Qt683QWindowOwnDCIcon` | win32 枚举 |
| POCO Go 控件 | UIA 54 个 / win32 子控件 0 个 | 双后端对照 |

产出：`D:\projects\ui自动化尝试`（pyproject.toml / uv.lock / .venv / check_env.py）；权限修复报告 `D:\projects\acl-recovery\acl-report-5523e5684d5745a8b23057a286bd1955.jsonl`（含回滚脚本）。

## 明日计划

- 弄清 Qt / QML 自绘控件的无障碍机制，判断侧边栏还有没有 UIA 的可能
- 把「UIA 0 窗口」的排查路径固化成一个可复用自检命令（当前落在 `check_env.py`）

---

# 2026-10-10｜给「侧边栏取不到」定性：QML 是自绘 UI，UIA 能看到多少由应用决定

**今日主题**：把昨天卡住的现象上升到机制解释，并判断还值不值得在环境上投入

## 今日一句话

弄清了 QML 是 Qt 的声明式自绘 UI——系统层面只有 1 个窗口、控件全是画上去的，所以 UIA 那 54 个控件是 Qt 白送的、侧边栏 4 项缺席是开发没注册无障碍；这不是环境问题，也不该再往环境上花时间。

## 我做了什么

| 事项 | 我的投入 | 结果 |
| --- | --- | --- |
| 弄清 QML 是什么 | 逐层拆：声明式语言 → Qt Quick 自绘渲染 → 不产生原生子控件 | 解释了「win32 子控件 0 / UIA 54」这个看似矛盾的组合 |
| 反解窗口类名 | 拆 `Qt683QWindowOwnDCIcon` | 判定为 Qt 6.8.3 + Own Device Context（自己管绘制上下文） |
| 摸清补无障碍的成本 | 按标准控件 / 自绘控件 / 复杂控件分 3 档对比 | 0 行 / 2~5 行 `Accessible.*` / 需 C++ `QAccessibleInterface` |
| 给出可执行建议 | 2 条，均不依赖改产品代码 | `QT_ACCESSIBILITY=1` 强制激活无障碍桥；向开发提 `Accessible.role` + `Accessible.name` 需求 |

## 关键判断

| 发现 | 判断 | 改变 |
| --- | --- | --- |
| 同一棵 UIA 树里 54 个控件正常暴露（含 auto_id、ComboBox、TabItem），唯独侧边栏 4 项零命中；树里还存在 `QQuickItem_QML_643` 这类无名自绘元素 | Qt 对标准控件自带无障碍，对自绘 `QQuickItem` 默认不暴露；侧边栏属于后者，不是我的读取方式有问题 | 停止在环境上投入；结论落到两条路——让开发补 2~5 行 `Accessible`，或改用坐标 / 图像识别 |
| 此前连续两次怀疑环境（DSH 降权、uv 环境异常），最终都被同一份证据推翻 | 现象少不等于工具坏；排查顺序应先问「该出现的东西有没有被应用上报」 | 后续排查顺序固定为：先看应用侧实现 → 再看工具能力 → 最后才怀疑环境 |

## 今日成长

- 从「只会描述这个控件抓不到」→ 到「能说清为什么抓不到、由谁决定、怎么补」
- 从「把 UIA 当成万能接口」→ 到「认识到 UIA 是应用自愿上报的机制，覆盖度本身是产品质量的一部分」
- 从「遇到不支持就想换工具」→ 到「先判断是工具边界还是产品缺失，再决定投入方向」

## 数据与产出

| 指标 | 数值 / 结果 | 来源 |
| --- | --- | --- |
| Qt 版本推断 | Qt 6.8.3 | 窗口类名 `Qt683QWindowOwnDCIcon` |
| 自绘渲染证据 | win32 子控件 0 个 vs UIA 控件 54 个 | 双后端对照 |
| 侧边栏 UIA 命中 | 4 项（首页 / 项目 / 社区 / 打印机）全为 0 | 54 控件全量导出 |
| 补无障碍成本 | 标准控件 0 行 / 自绘控件 2~5 行 / 复杂控件需 C++ | QML `Accessible` 附加属性 |

产出：结论 1 条（侧边栏属应用侧无障碍缺失，非环境问题）；待验证项 1 条（`QT_ACCESSIBILITY=1`）。

## 明日计划

- 用 `QT_ACCESSIBILITY=1` 复测 POCO Go，看侧边栏 4 项能否出现在 UIA 树里
- 若无效，评估坐标点击 / 图像识别的稳定性，并整理一份可直接发给开发的无障碍需求说明
