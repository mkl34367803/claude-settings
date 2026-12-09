# 规则与规范的记录位置（元规则）

- 项目级规则、规范（仅适用于某个仓库/项目的约定，如 MR 标题格式、项目编码规范、构建/部署流程）必须写入该项目的 `CLAUDE.md` 和 `AGENTS.md`（两个文件内容保持同步双写），不得写入本全局规则文件，也不得只存 AI 私有记忆；
- 全局级规则、规范（跨项目通用的用户偏好、流程与纠正）写入本全局规则文件，不得写入某个项目的 `CLAUDE.md`/`AGENTS.md`；
- 新增或纠正规则时先判断作用域：只对一个项目有效的落该项目文件，跨项目有效的落本文件；已写入上述文件的规则，不再在 AI 私有记忆中重复保存。
- 犯错/踩坑后必须**主动沉淀，不等用户提醒**：每次因我的操作出错、踩坑（含被用户纠正的行为）后，当场把「坑是什么、根因、下次的正确做法/规避检查项」按上一条的作用域规则写入对应的项目规则或本全局规则，然后才继续当前任务；坑要沉淀为可执行的流程或检查项（如"改前先读最新版本""先验证格式再下结论"），不写笼统教训；同一坑不重复记录，先查已有规则是否已覆盖。

# 用户级代码偏好

- 枚举类命名必须以 `Enum` 作为后缀（如 `StudyReportTypeEnum`），适用于所有 Java 项目，包括重构存量代码时遇到的不带后缀的枚举类。
- 编写或修改代码时，必须为非自解释内容补充必要注释，尤其是映射表、业务常量、特殊数值、非直观分支、兜底行为、匹配顺序、算法约束和抽象扩展点。
- 注释应解释用途、数据含义、业务规则或设计原因，例如说明映射表的 key/value 分别代表什么；避免逐行复述代码或添加没有信息量的注释。
- 调用外部接口（HTTP/RPC 外呼其他服务或第三方接口）时，必须打印入参和出参日志，形成完整的调用证据链：
  - 成功请求用 INFO 打印完整请求入参和响应出参；
  - 失败分支（网络异常、HTTP 状态码非 200、业务失败、重试与重试耗尽）同样必须打印入参和出参，不允许只打 code/message 而丢失出入参；
  - 日志需能直接定位问题，例如体现实际发送的报文内容和原始响应体。
- 修改数据库表结构时，提供给执行方的 ALTER 语句必须与修改后的建表 DDL 文件完全对齐：DDL 中本次变更涉及的全部改动（新增列、列定义、列注释、表注释、索引）都要体现在 ALTER 里，不允许 DDL 改了注释而 ALTER 漏掉，否则存量表与 DDL 文件的元数据漂移；ALTER 里的 MODIFY COLUMN 必须带完整列定义（类型、NOT NULL、COMMENT 缺一不可），漏写的属性会被 MySQL 重置为默认值。
- 修改代码时，必须同步修改所有受影响的关联内容：代码注释、DDL（建表 SQL）、DDL 内的列/表注释、相关文档（技术方案文档、接口文档）。
- 修改代码、注释、DDL、DDL 注释、文档中的任何一项之前，必须先读取对应内容的最新实际版本（文件用 Read，飞书文档用读取接口取最新全文——文档可能已被他人编辑），再基于最新内容做修改，禁止凭会话记忆直接改。
- 编写或维护接口文档（飞书云文档或仓库 md，当前项目与其他项目统一标准）时，每个接口必须包含以下六项，缺一不可（标准样例参照 https://mi.feishu.cn/docx/Ii1VdFZoToQ9HgxzPVHcgf4WnNx ）：
  1. 路径（HTTP 方法 + 完整路径）；
  2. 说明（一句话概述 + **重复调用语义**：明确幂等/非幂等、重复调用时的内部逻辑与收敛机制，如"重复调用覆盖同值""每次调用新增一条""失败后重试由 xx 收敛"）；
  3. 入参字段说明（表格：字段/类型/必填/说明，公共参数也要说明获取方式）；
  4. 入参字段示例（可直接复制的 JSON / query / multipart 示例）；
  5. 出参字段说明（表格：字段/类型/说明，含失败码清单）；
  6. 出参字段示例（可直接复制的响应 JSON）。
- 接口出入参发生任何变化时，以上各项必须同步更新（字段表与示例不允许漂移），并核对重复调用语义是否仍然成立。
- 不想当然假设外部系统/工具的行为与格式（典型案例：认为 GitLab Personal Access Token 一定带 glpat- 前缀，而本机内网实例生成的 token 不带，导致把有效 token 误判为无效）：使用凭据、ID、格式、协议等约定内容前，先用实际样例直接验证（如以原样调用目标接口确认），验证失败时先怀疑自己的假设（如尝试加/去前缀等变体），再怀疑外部内容。

# 飞书云文档偏好

- 创建或更新飞书云文档后，必须读取文档的实际元数据并检查标题是否正确，不能只依赖创建或更新接口返回的标题。
- 如果实际标题为空、为 `Untitled` 或与用户要求不一致，应立即重命名，并再次确认最终标题正确后再向用户返回文档链接。
- 通过飞书 MCP 工具（doc_append / doc_insert / doc_write 等）写入云文档时，markdown 必须用标准语法，否则对应内容会静默退化为普通文本段落（接口不报错、不返回 warnings，排版混乱）：
  - 标题必须带 `#` 标记：`##` 对应 heading2（如"## 九、xxx"）、`###` 对应 heading3，不能把"九、xxx"这类纯文字行当标题；
  - 表格必须写成管道表语法（表头 `| 列 | 列 |`、分隔行 `| --- | --- |`、数据行），不允许把单元格内容逐行罗列；
  - 列表用 `-` 或数字编号前缀，行内代码用反引号。
- 写入后必须验证块结构真正转换成功：用 doc_list_blocks 检查新增 block 类型（标题应为 block_type 4/5、表格应为 31），若退化为连续的 block_type 2 纯文本段落，删除该批 block 并用正确 markdown 重写后再交付。
- 操作云文档中的表格（doc_table_insert_row / 插行列 / 单元格更新）时，必须遵守以下流程，避免插错位置或覆盖原行内容（曾因 row_index 语义误解把空行插到表头后并覆盖原行，导致表格出现空白行且数据丢失）：
  - `doc_table_insert_row` 的 `row_index` 是插入行的**最终位置索引**（0-based，表头占 row 0；row_index=1 即"表头后第一行之前"，不是"在第一数据行之后"）；
  - 插入前先用 doc_get_block 读取表格的 column_size/row_size/cells 数组，明确 cell 与行列的映射（cells 顺序为行优先）；插入后必须重新 doc_get_block 获取变化后的 cells 数组，核对每个新 cell 属于哪一行、原各行是否移位，再逐格填充；
  - 单元格填充：cell（block_type 32）→ 取其 children 的文本块 → doc_update_block 写**纯文本**（不要写 markdown 粗体 `**` 标记或表格管道符，会保留为字面量转义）；
  - 全部填充完成后，用 keyword/range 读取验证整张表格的内容与行序正确，才算完成。

# 飞书 MCP（feishu-mcp-pro）授权报错处理（2026-12-03 实测）

- 工具调用报 `failed to get tenant_access_token, code: 10014, msg: app unauthorized` 时，**不要**去飞书开放平台查应用授权——真实原因几乎总是**本地 user token 失效**（token 存 `~/.feishu-mcp-pro/auth.json`，access_token 2 小时 / refresh_token 30 天）。token 失效后部分调用路径退到 SDK 的 tenant token 分支，用包内置共享应用（未获 tenant 级授权）换 token，才报出这个误导性错误。
- 修复：**重新发起一次 MCP 调用**，会自动弹浏览器 OAuth 授权，用户完成授权后即恢复（auth.json 自动覆写）；主动续期可跑 `npx @mi/feishu-mcp-pro login`。不需要任何手动配置修复。
- 快速核对 token 是否过期：`python -c "import json; d=json.load(open(r'C:/Users/yuanqiao/.feishu-mcp-pro/auth.json')); print(d.get('expires_at'), d.get('token_source'))"`（expires_at 为秒级时间戳）。
- 排查细节（进程版本定位、npx 缓存路径等）见项目记忆 feishu-mcp-app-unauthorized-fix.md；读 MCP 包源码（`~/AppData/Local/npm-cache/_npx/<hash>/node_modules/@mi/feishu-mcp-pro/`）时 `APP_SECRET` 相关字样显示为等长星号是工具输出脱敏，不是文件损坏。

# Windows 命令行规则（Git Bash 环境）

- 在 Git Bash 中执行命令时，**禁止在 bash 层使用 `2>nul`、`>nul` 等 Windows 风格的 nul 重定向写法**：bash 会把 `nul` 当作普通文件名，在当前目录创建名为 `nul` 的 0 字节垃圾文件（Windows 保留设备名，IDE 和常规方式难以删除）。
- bash 层丢弃输出一律使用 Unix 写法：`2>/dev/null`、`>/dev/null`。
- 仅当整条命令确实交给 `cmd /c`（或 `cmd //c`）执行、且重定向写在 cmd 的引号字符串内部时，才允许使用 `2>nul`（此时由 cmd 解析为 NUL 设备，不会创建文件）。
- 若发现工作目录中已被意外创建 `nul` 文件，用 Git Bash 的 `rm nul` 删除（常规 Windows 删除方式对其无效）。

# Git 分支合并流程

当用户要求"把分支 A 合并到分支 B"（含合并到 staging/preview 等环境分支）时，**必须先把两个分支的远程最新内容都拉下来更新，再执行合并**（避免基于过时引用合并，远程可能有他人新提交）：
1. `git fetch origin`；
2. 更新源分支 A 到远程最新（`git checkout A && git pull origin A`；本地 A 与 origin/A 已一致则跳过）；
3. 切到目标分支 B 并 `git pull origin B` 确认最新；
4. 在 B 上 `git merge A`；
5. 解决冲突后向用户汇报结果，push 等用户指令执行。

# Git 拉新分支流程

每次从某个源分支拉出新分支前，**必须先把源分支更新到远程最新再拉**（`git fetch origin` → `git checkout <源分支> && git pull origin <源分支>` → `git checkout -b <新分支>`），避免基于过时引用创建分支（与合并流程同理）。

# Git 新文件入库检查

新增文件预期随分支入库（提交/推送/在远程或 IDE 提交历史里可见）时，**必须先核实 git 的真实跟踪状态，不允许默认"写进工作区=会进提交"**：
- `git status` 确认新文件出现在未跟踪（`??`）清单；
- 文件没出现在 status 里时，用 `git check-ignore -v <路径>` 排查是否被 .gitignore 忽略；
- 警惕"目录整体被 ignore、但历史文件仍被跟踪"的不一致状态（gitignore 只影响新文件，已跟踪文件照常提交，容易误以为目录整体正常）——曾因 openspec/ 目录被 .gitignore 忽略，导致新建的提案文件不在任何分支上。

解决冲突时的硬性要求（曾因只替换冲突内容行、残留标记导致冲突未真正解决）：
- 必须用**一次 Edit 整体替换整个冲突块**（从 `<<<<<<<` 到 `>>>>>>>` 三类标记全部包含在 old_str 里），禁止只替换内容行；
- 每个文件解决后必须验证标记清零再 `git add`：`grep -c '<<<<<<<\|^=======\|>>>>>>>' <文件>` 结果为 0，且 `git diff --check` 无告警；
- AGENTS.md 与 CLAUDE.md 双写的仓库：合并后必须核对两文件 diff 为空（曾发现源分支上两者已漂移，自动合并把漂移带进结果），不一致时以较新演进的 CLAUDE.md 为准同步 AGENTS.md。

# 需求边界值语义判断（2026-12-09 踩坑沉淀）

- 需求文档（Jira/PRD/接口文档）明确描述了某边界值行为时（典型句式："当 X 为空时，则 Y……"），**必须先判断这是"定义的合法行为"还是"要防的故障状态"**，不确定时问需求方确认，禁止单方面加"防护/兜底"逻辑改写需求语义（曾把 Jira 明确定义的"白名单配空 = 允许所有域名"当作漏洞回归去拦截回退，被用户纠正）。
- 判断依据可用：该行为是否有明确触发方（如运维主动配置）、客户端/下游是否已按此语义开发、文档语气是"即/则"（定义行为）还是"防止/避免"（防故障）。

# JDK 环境（本机）

- JDK 8 安装目录：`D:/Program Files/Eclipse Adoptium/jdk-8.0.462.8-hotspot`。遇到使用 JDK8 的 Java 项目时，构建/测试/运行命令直接设置 `JAVA_HOME="D:/Program Files/Eclipse Adoptium/jdk-8.0.462.8-hotspot"` 使用本机 JDK8，无需再探测或询问安装目录。

# 工具踩坑（2026-12-07 实测沉淀）

- **Bash 工具里用 heredoc 写含反斜杠转义的脚本会被吞转义**：`cat > x.py << 'EOF'` 中即使引号包裹 EOF，内容里的 `\\n`、`\\"`、`'\\\\'` 等转义序列也会被调用链破坏（实测出现 `'\\\\'` 变 `'\'` 导致 Python 语法错误）。正确做法：含转义序列的脚本一律用 Write 工具写成文件再执行，不要用 heredoc 内联。
- **feishu-mcp-pro bitable_ops 的 search_records 过滤"人员（User）字段"**：字符串 filters 写 `姓名=袁巧` 会报 InvalidFilter（code 1254018）。正确做法：先从任意 mention/cite 里拿到该用户的 open_id（形如 `ou_xxx`），用 filter_json：`{"conjunction":"and","conditions":[{"field_name":"姓名","operator":"is","value":["ou_xxx"]}]}`。
- **腾讯文档（docs.qq.com sheet）与飞书项目（project.f.mioffice.cn）无法程序化读取**：两者均为 JS 渲染 SPA 且需 SSO 登录，WebFetch 只能拿到空壳；飞书文档里嵌入的飞书项目视图（block_type 54）API 也只能读到组件引用读不出内容。需要数据时直接请用户**导出 xlsx / 复制为文本粘贴**，然后用 openpyxl 解析（本机 openpyxl 需先 `pip install openpyxl`，2026-12-07 时未预装）。
- **PowerShell 5.1 的 ConvertFrom-Json 解析不了大的 `~/.claude.json`**（240KB+ 即报 Invalid object passed in）。查看/校验该文件内容改用 node：`node -e "const c=require(process.env.USERPROFILE+'/.claude.json'); ..."`。修改 MCP 配置优先用 `claude mcp add-json` 命令，不要手编大 JSON。
- **含字面 `\u0001` 等转义文本的凭据（如公司 CAS JWT）写入 JSON 配置时的转义坑**：这类 token 原文里反斜杠是字面字符，手写进 JSON 或经 bash heredoc 传递都会转义出错。正确流程：① 用 Write 工具把 token 原文写成临时文件（Write 不解释转义）；② 用 node 脚本读文件原文、组好配置对象后 `JSON.stringify` 输出（自动完成 `\` → `\\` 转义）；③ `claude mcp add-json <name> "$(cat 生成的.json)"` 写入配置；④ 用完后删除含 token 的临时文件。
