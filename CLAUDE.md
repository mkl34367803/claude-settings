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
- **无效 import（未使用/冗余 import 等 IDE 告警类清理）遇到即自动处理，不等用户提醒**：删除前必须 grep 确认全文件零引用（含 javadoc `{@link}` 引用——javadoc 引用也算使用，此时应改写文档而非删 import）；删除后随手编译验证，并作为独立小提交（或并入当前改动）一起提交。（2026-12-22 实测：ControlsStatService 早期方法签名重构后遗留未使用 import，用户要求以后自动清理。）
- 不想当然假设外部系统/工具的行为与格式（典型案例：认为 GitLab Personal Access Token 一定带 glpat- 前缀，而本机内网实例生成的 token 不带，导致把有效 token 误判为无效）：使用凭据、ID、格式、协议等约定内容前，先用实际样例直接验证（如以原样调用目标接口确认），验证失败时先怀疑自己的假设（如尝试加/去前缀等变体），再怀疑外部内容。（2026-12-14 补充案例：解析飞书 post 富文本时凭印象把元素判别字段写成 type 并自造同格式测试夹具，两头错误互相"验证通过"、57 测试全绿仍是错的，真实事件里字段是 tag——**解析外部载荷前先抓一条真实报文做夹具，自造夹具验证自造解析器是自我印证不是验证**。同日 JIRA 集成又踩同族坑三连：`X_CUSTOM_HEADERS: "Cookie=<名>=<值>"` 是 env 格式（Cookie= 是 header 名标记），而 HTTP 请求头是 `Cookie: <名>=<值>`（值里不带 Cookie=）——env 格式、curl 头、脚本自验三处混用同一个前缀导致反复 302/401，最终以"env 哈希诊断 + 真实凭据对照"定位。2026-12-17 补充案例：梳理接口出参时凭"DTO 声明了字段 + Service 里有赋值代码"断言 is_online 有值，未验证上游服务真实返回，实际下游从不返回该字段、出参恒 null 被客户端反馈"字段不存在"——**断言出参字段有值前，必须抓上游原始响应报文（外呼日志）或真实接口响应验证，代码链路存在 ≠ 字段有值**。）

# 飞书云文档偏好

- 创建或更新飞书云文档后，必须读取文档的实际元数据并检查标题是否正确，不能只依赖创建或更新接口返回的标题。
- 如果实际标题为空、为 `Untitled` 或与用户要求不一致，应立即重命名，并再次确认最终标题正确后再向用户返回文档链接。
- 通过飞书 MCP 工具（doc_append / doc_insert / doc_write 等）写入云文档时，markdown 必须用标准语法，否则对应内容会静默退化为普通文本段落（接口不报错、不返回 warnings，排版混乱）：
  - 标题必须带 `#` 标记：`##` 对应 heading2（如"## 九、xxx"）、`###` 对应 heading3，不能把"九、xxx"这类纯文字行当标题；
  - 表格必须写成管道表语法（表头 `| 列 | 列 |`、分隔行 `| --- | --- |`、数据行），不允许把单元格内容逐行罗列；
  - 列表用 `-` 或数字编号前缀，行内代码用反引号。
- 写入后必须验证块结构真正转换成功：用 doc_list_blocks 检查新增 block 类型（标题应为 block_type 4/5、表格应为 31），若退化为连续的 block_type 2 纯文本段落，删除该批 block 并用正确 markdown 重写后再交付。
- **标题的"数字."前缀会触发 docs_ai「自动编号标题」**（2026-12-15 实测两连坑）：`## 2. 本次范围` 这类数字开头的标题，创建时会命中编号标题逻辑——字面编号从文本剥掉、开启多级自动编号（目录/正文显示 1. / 2. / 2.1…）、且标题升一级（## → heading1、### → heading2）；编号状态在 API 里读不到（block JSON 与原始 docx API 均无字段）。**此时用 doc_update_block 把字面编号补回文本是错的**——会变成「1. 2. 本次范围」双重编号。正确做法：markdown 里转义数字后的点——章标题写 `# 2\. 本次范围`、节标题写 `## 3\.1 架构图`，编号按字面文本保留且不触发自动编号；无编号路径的标准层级映射：# → heading1、## → heading2、### → heading3。判定信号：编号路径会剥掉文本里的编号，**文本中编号完整保留 = 未触发**。存量修复：新标题 doc_insert 到旧标题的 after_block_id 之后，再 doc_delete_blocks_by_ids 批量删旧块（实测 11 个标题一次重建成功）。
- **中文数字"一、"+顿号的标题同样触发自动编号**（2026-12-16 实测）：`## 一、背景与需求` 这类中文数字+顿号前缀，字面编号同样被剥（"一、三、四…"被剥，"二、"幸存——剥除不完整恰证明是编号逻辑干的）、`##` 同样升为 heading1。阿拉伯数字的 `\.` 转义法对中文数字+顿号无效（顿号无对应转义实测路径）。规避：**章节标题一律不带任何编号前缀**（连"一、"也不用），顺序靠标题自然排列表达；标题文本中编号完整保留 = 未触发，写入后必须 doc_list_blocks 复验 block_type（## 应为 4、### 应为 5）。
- 操作云文档中的表格（doc_table_insert_row / 插行列 / 单元格更新）时，必须遵守以下流程，避免插错位置或覆盖原行内容（曾因 row_index 语义误解把空行插到表头后并覆盖原行，导致表格出现空白行且数据丢失）：
  - `doc_table_insert_row` 的 `row_index` 是插入行的**最终位置索引**（0-based，表头占 row 0；row_index=1 即"表头后第一行之前"，不是"在第一数据行之后"）；
  - sheet_ops（电子表格）的 `insert_rows`/`insert_cols` 索引是 **0-based**，而 `delete_rows`/`delete_cols` 实测按 **1-based** 执行（2026-12-17 实测：delete_rows(start=12,end=16) 删掉的是 0-based 11-14 行，把预期保留的边界行删掉了）——删除行后必须回读核对边界行与合并区是否如预期保留，发现多删立即 insert_rows 补回重写。
  - 插入前先用 doc_get_block 读取表格的 column_size/row_size/cells 数组，明确 cell 与行列的映射（cells 顺序为行优先）；插入后必须重新 doc_get_block 获取变化后的 cells 数组，核对每个新 cell 属于哪一行、原各行是否移位，再逐格填充；
  - 单元格填充：cell（block_type 32）→ 取其 children 的文本块 → doc_update_block 写**纯文本**（不要写 markdown 粗体 `**` 标记或表格管道符，会保留为字面量转义）；
  - 全部填充完成后，用 keyword/range 读取验证整张表格的内容与行序正确，才算完成。
- 在表格 cell 内插入图片：docx block API（`POST /docx/v1/documents/{doc}/blocks/{cell}/children`，block_type 27 image）实测报 1770001 invalid param，与父块类型无关（cell 插文本块成功、往文档根块插 image 也失败），index / width / height / revision 位置等变体均无效；descendant API 带 image token 同样 1770001。可行方案：feishu-mcp-pro `doc_insert`，`after_block_id` 指向 cell 内已有子块（如空文本块），markdown 写 `<image url="file:///C:/xxx.png"/>`（docs_ai 管线自动上传本地文件）；成功后 cell 内新增 block_type 27 图片块，`width` 属性会被忽略（按原图尺寸入库、列宽内自动缩放），插入后必须 doc_get_block 核对 cell children 与图片块类型。
- **docs_ai 图片上传限流（400）的自愈方案**：doc_insert 插入 `<image>` 的机制是"先建占位图块（block_type 27 且 token 为空）→ 内部 uploadAll → PATCH replace_image 回填 token"；限流期上传持续 400（会留下空 token 坏块），但**直接媒体 API upload_all（parent_node=文档 token）始终可用**。自愈路径：curl upload_all 拿 file_token → PATCH `/docx/v1/documents/{doc}/blocks/{占位块id}` body `{"replace_image":{"token":"<file_token>"}}` 回填，无需删除重插。已固化到周报机器人脚本（weekly_fill.js patchPlaceholderToken）。
- **doc_delete_blocks_by_ids 删除 cell 内子块不会误删表格行**（一次性测试文档实证 row_size 不变；源码按 parent 分组走 children batchDelete）。用于幂等清理旧图片块是安全的；但"先删旧图再插新图"的替换流程在插入失败时会丢内容，建议配自愈回填或先插后删。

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

**合并解决冲突后、push 前必须先编译验证**（2026-12-17 踩坑：合并残留重复常量直接把 staging 部署打挂）：冲突解决只保证文本层面正确，不保证语义层面正确（残留重复定义、漏删半边代码都不报冲突标记）。Java 项目在 push 前必须 `mvn clean compile`（clean 防增量编译卡旧状态）通过后才允许 push/触发部署；编译不过不 push。

# Git 拉新分支流程

每次从某个源分支拉出新分支前，**必须先把源分支更新到远程最新再拉**（`git fetch origin` → `git checkout <源分支> && git pull origin <源分支>` → `git checkout -b <新分支>`），避免基于过时引用创建分支（与合并流程同理）。

- **拉新分支命名：个人开发分支以 feat_yq 作为前缀**（yq 是用户姓名 yuan qiao 的首字母缩写，如 feat_yq_wxsync_screenlock_disable_time），适用于所有项目；这是用户个人习惯不是项目级规则，不要写入具体仓库的 CLAUDE.md/AGENTS.md。

# Git 新文件入库检查

新增文件预期随分支入库（提交/推送/在远程或 IDE 提交历史里可见）时，**必须先核实 git 的真实跟踪状态，不允许默认"写进工作区=会进提交"**：
- `git status` 确认新文件出现在未跟踪（`??`）清单；
- 文件没出现在 status 里时，用 `git check-ignore -v <路径>` 排查是否被 .gitignore 忽略；
- 警惕"目录整体被 ignore、但历史文件仍被跟踪"的不一致状态（gitignore 只影响新文件，已跟踪文件照常提交，容易误以为目录整体正常）——曾因 openspec/ 目录被 .gitignore 忽略，导致新建的提案文件不在任何分支上。

解决冲突时的硬性要求（曾因只替换冲突内容行、残留标记导致冲突未真正解决）：
- 必须用**一次 Edit 整体替换整个冲突块**（从 `<<<<<<<` 到 `>>>>>>>` 三类标记全部包含在 old_str 里），禁止只替换内容行；
- 每个文件解决后必须验证标记清零再 `git add`：`grep -c '<<<<<<<\|^=======\|>>>>>>>' <文件>` 结果为 0，且 `git diff --check` 无告警；
- AGENTS.md 与 CLAUDE.md 双写的仓库：合并后必须核对两文件 diff 为空（曾发现源分支上两者已漂移，自动合并把漂移带进结果），不一致时以较新演进的 CLAUDE.md 为准同步 AGENTS.md。

# Git 大量数据推送（2026-12-21 实测沉淀）

- **git.n.xiaomi.com（内网 GitLab）单次 push pack 上限 4 GiB**：报 `remote: fatal: pack exceeds maximum allowed size (4.00 GiB)`。把超过一个 4GiB 的提交拆成多个增量提交逐个 push（每个 push 只携带该提交对象包）；rar/视频等不可压缩大文件单文件 3.5GB 可以过，但不要再与其它大文件同批。
- **push 被拒报 `GitLab: LFS objects are missing` 时，先查内容里是否混入了 LFS 指针存根文件**（~130 字节文本：`version https://git-lfs.github.com/spec/v1` + `oid sha256:...`）：从 GitLab 下载的仓库归档（zip/tar）解包后，LFS 管理的文件是这种存根而非真文件；存根随 push 上传时 pre-receive hook 校验对象不存在即拒收，且会连带拒绝整个提交。排查法：只扫描目录下 <2KB 的小文件找 `git-lfs` 关键字（全文 grep 13GB 会超时）；处理：存根指向的是外部 LFS 对象（真实文件拿不到），确认本地无对应真文件后加入 .gitignore + `git rm --cached`，真文件（如另一份完整导出的 PDF）正常提交即可。
- **大文件大目录上传到 git 仓库前先算体量再动手**：先按目录/扩展名统计大小分布（安装包 .exe/.zip/.hprof、构建产物 .jar 不进库，浏览器 Profile、堆转储等运行时状态也排除），向用户汇报"总量 X GB、排除后 Y GB"并让用户定范围，不要默认全量 `git add`。

# PowerShell 5.1 写文件编码（2026-12-21 实测踩坑）

- **PowerShell 5.1 的 `Add-Content`/`Set-Content`/`Out-File` 默认编码不是 UTF-8**（Add-Content/Set-Content 是 ANSI，> 重定向是带 BOM 的 UTF-16）：向 git 仓库里的 .gitignore 等需要 UTF-8 的文件追加含中文的内容时，中文会被写成乱码字节，git 路径匹配失效（`git check-ignore` 对比 `git status` 真实路径必现差异）。规避：**写 UTF-8 文件一律用 .NET API 并显式编码**——`[System.IO.File]::WriteAllText($p, $content, (New-Object System.Text.UTF8Encoding($false)))`（无 BOM）或 UTF8Encoding($true)（BOM）；写完必须用 `git check-ignore` 或实际读取验证，不能只看写入成功。
- **Write/Edit 工具读到非 UTF-8 文件会拒绝编辑**（混合编码文件必须整体用 .NET API 重写重建），所以从一开始就要用正确编码写。
- **PowerShell 5.1 把无 BOM 的 .ps1 按 ANSI 读取**：含中文的脚本文件用 Write 工具写成无 BOM UTF-8 后运行会报 "string is missing the terminator"（中文 UTF-8 尾字节被 GBK 解读吞掉引号）。含中文的 .ps1 必须先转成带 BOM 的 UTF-8 再运行（字节级读取 → UTF8 解码 → WriteAllText 加 BOM），或脚本纯 ASCII 化。

# 需求边界值语义判断（2026-12-09 踩坑沉淀）

- 需求文档（Jira/PRD/接口文档）明确描述了某边界值行为时（典型句式："当 X 为空时，则 Y……"），**必须先判断这是"定义的合法行为"还是"要防的故障状态"**，不确定时问需求方确认，禁止单方面加"防护/兜底"逻辑改写需求语义（曾把 Jira 明确定义的"白名单配空 = 允许所有域名"当作漏洞回归去拦截回退，被用户纠正）。
- 判断依据可用：该行为是否有明确触发方（如运维主动配置）、客户端/下游是否已按此语义开发、文档语气是"即/则"（定义行为）还是"防止/避免"（防故障）。

# 分析断言验证（2026-12-09 踩坑沉淀）

- **对不等式/守卫条件做概率或行为分析时，心算把"通过集"算反了**（把 `len < 16 → continue` 即"len≥16 通过 ≈99.995%"误判成"恰好 16 位才通过 ≈0.049%"），导致"接口自上线基本不可用"这一核心叙事完全反向，并写进了 MR 描述、设计文档、spec、飞书文档多处，直到 MR 评审人跑了 200 万次模拟才被纠正。
- 根因：直接对复合条件心算概率，没有把条件改写成显式的通过集/拒绝集，也没有用模拟验证就下了"历史事故级"强断言。
- 规避检查项（涉及"条件+概率+影响面"的结论，尤其要写进文档或评审的）：
  1. 先显式列出通过集/拒绝集边界（"len<16 拒绝；len≥16 通过"），逐段核对不等号方向，再算概率；
  2. 用独立小脚本（纯 stdlib 即可）模拟/采样百万级样本核对比例，模拟通过才允许落笔；
  3. "某接口历史上不可用/出过事故"类断言必须有监控或日志证据支撑，纯代码推导只能标注为"待验证假设"；
  4. 强断言被多处引用时（MR/文档/沟通），修正时要列出所有引用点逐一改，不允许只改源头。

# JDK 环境（本机）

- JDK 8 安装目录：`D:/Program Files/Eclipse Adoptium/jdk-8.0.462.8-hotspot`。遇到使用 JDK8 的 Java 项目时，构建/测试/运行命令直接设置 `JAVA_HOME="D:/Program Files/Eclipse Adoptium/jdk-8.0.462.8-hotspot"` 使用本机 JDK8，无需再探测或询问安装目录。

# 工具踩坑（2026-12-07 实测沉淀）

- **满屏 "cannot find symbol: variable log"/getter 缺失 ≠ Lombok 挂了或依赖问题**（2026-12-17 实测沉淀，CI 编译 100 errors 级联）：javac 在 enter 阶段遇到真实错误（如 `variable X is already defined`）后**停用注解处理**，整个模块的 Lombok 生成全部失效，报错被放大成满屏级联假错误，掩盖真正的病根。正确排查顺序：先在报错列表里找**非 "cannot find symbol log/getter" 的第一批真实错误**（重复定义、语法错误等），修掉它再重编——级联错误会随之消失，不要去折腾 Lombok 版本/依赖。
- **Bash 工具里用 heredoc 写含反斜杠转义的脚本会被吞转义**：`cat > x.py << 'EOF'` 中即使引号包裹 EOF，内容里的 `\\n`、`\\"`、`'\\\\'` 等转义序列也会被调用链破坏（实测出现 `'\\\\'` 变 `'\'` 导致 Python 语法错误）。正确做法：含转义序列的脚本一律用 Write 工具写成文件再执行，不要用 heredoc 内联。
- **feishu-mcp-pro bitable_ops 的 search_records 过滤"人员（User）字段"**：字符串 filters 写 `姓名=袁巧` 会报 InvalidFilter（code 1254018）。正确做法：先从任意 mention/cite 里拿到该用户的 open_id（形如 `ou_xxx`），用 filter_json：`{"conjunction":"and","conditions":[{"field_name":"姓名","operator":"is","value":["ou_xxx"]}]}`。
- **腾讯文档（docs.qq.com sheet）与飞书项目（project.f.mioffice.cn）无法程序化读取**：两者均为 JS 渲染 SPA 且需 SSO 登录，WebFetch 只能拿到空壳；飞书文档里嵌入的飞书项目视图（block_type 54）API 也只能读到组件引用读不出内容。需要数据时直接请用户**导出 xlsx / 复制为文本粘贴**，然后用 openpyxl 解析（本机 openpyxl 需先 `pip install openpyxl`，2026-12-07 时未预装）。
- **PowerShell 5.1 的 ConvertFrom-Json 解析不了大的 `~/.claude.json`**（240KB+ 即报 Invalid object passed in）。查看/校验该文件内容改用 node：`node -e "const c=require(process.env.USERPROFILE+'/.claude.json'); ..."`。修改 MCP 配置优先用 `claude mcp add-json` 命令，不要手编大 JSON。此外 `Get-Content` 读含中文的 UTF-8 JSON 会因默认编码乱码（中文吃掉引号），同样导致 ConvertFrom-Json 报错——脚本里解析 JSON 状态文件一律用 node（`require`/`JSON.parse`），不走 PowerShell 管道。
- **含字面 `\u0001` 等转义文本的凭据（如公司 CAS JWT）写入 JSON 配置时的转义坑**：这类 token 原文里反斜杠是字面字符，手写进 JSON 或经 bash heredoc 传递都会转义出错。正确流程：① 用 Write 工具把 token 原文写成临时文件（Write 不解释转义）；② 用 node 脚本读文件原文、组好配置对象后 `JSON.stringify` 输出（自动完成 `\` → `\\` 转义）；③ `claude mcp add-json <name> "$(cat 生成的.json)"` 写入配置；④ 用完后删除含 token 的临时文件。
- **浏览器自动化等待登录回跳时，禁止对整条 URL 做目标域名的正则匹配**：SSO 登录页 URL 的 service/followup 参数里编码了目标域名（如 `service=https%3A%2F%2Ffalcon.mioffice.cn%2F...`），对整条 URL 匹配 `/falcon\.mioffice\.cn/` 会把登录页误判为"已回跳成功"。判断必须基于解析后的 hostname：playwright 用 `page.waitForURL(u => u.hostname === 'falcon.mioffice.cn')`。
- **需要用户登录态截内网监控/SSO 页面时，直接走"新起独立浏览器窗口让用户登录一次"的路径**：playwright-core `launchPersistentContext` + 独立 profile 目录 + headed 模式，用户在弹出窗口完成登录后脚本自动继续（登录态保留在独立 profile 供后续复用）；不要读取/复制用户浏览器配置文件里的 cookie 数据库——会被权限分类器拦截（凭据库属敏感数据），也不应绕道提取。
- **手动 `new ObjectMapper()` 默认对未知字段抛异常，与 Spring 容器托管的不同**（2026-12-11 实测沉淀，飞书 agent 项目 LLM 响应解析被误标"网络异常"）：DTO 注释声称"多余字段由 Jackson 忽略"时，必须显式 `.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false)` 或在 DTO 上加 `@JsonIgnoreProperties(ignoreUnknown = true)`；Spring Boot 自动配置的 ObjectMapper 才默认关闭该开关。排查对接类"网络异常"时先看完整堆栈确认异常类型，不要只看日志归类字段。

# 研发效能 cicd-mcp 使用边界（2026-12-09 实测沉淀）

- **Matrix 的 `matrix_fast_deploy` 仅允许发布测试（staging）环境的部署空间**：preview/production 环境调用会被服务端直接拒绝（报错"环境 'preview' 的部署空间不允许通过 MCP 工具发布，仅允许操作测试环境"），不会产生任何变更。生产/预发的发布必须由用户走 DevX 研发平台前端页面。替用户执行发布前，先用 `get_deploy_space_by_app_id` 确认目标空间 env 字段，env 非 staging 时不要发起发布调用，直接告知用户走 DevX 前端。
- **部署动作即使已获用户对话确认，仍会被 Claude Code 权限分类器拦截复核**（集群名含 prod 等敏感字样时）：拦截后应把完整部署计划（空间、环境、集群、Tag、比例）列表呈现并请用户显式确认后再重试，不要绕过。

# AI 编辑文件连续失败时的操作纪律（2026-12-14 踩坑沉淀）

- **连续 2 次 Edit 失败或工具调用报"无法解析 JSON"（输出被污染）时，立即停止在同一状态上叠加补丁**：本次在重构 AgentService 时连续把占位词/乱码写进 old_string 与 Write 内容，导致构造器签名被误删、测试文件混入垃圾行、一次 106KB 的损坏 payload 被工具拒收。根因：长文本复现时输出通道劣化，old_string 越长越容易混入杂质，且失败后继续叠加补丁会把文件越改越乱。
- 规避检查项：
  1. Edit 失败 2 次后，禁止第 3 次同方式重试：先 Read 文件最新实际内容，再改用「最短唯一锚点（1-2 行）」小步编辑；
  2. 生成"新内容"（新文件/新代码）比复现"已有文本"稳定得多：需要大改时优先用 Write 整文件重写，而不是复现大段 old_string；
  3. 每次 Edit/Write 后看 IDE 诊断或编译结果，发现坏行立即用最小编辑删除，不带着损坏继续下一步；
  4. 最终以构建结果为准（如 mvn test 全绿），不凭"看起来改完了"下结论。

# Windows 后台启动 Java 应用（2026-12-14 实测沉淀）

- **嵌套 PowerShell 启动会拆坏含点的原生命令参数**：用 `Start-Process powershell -File xx.ps1`（隐藏窗口+重定向）间接启动，脚本内 `& java -Dfile.encoding=UTF-8 -jar xx.jar` 的 `-Dfile.encoding=UTF-8` 被在第一个点处拆成 `-Dfile` + `.encoding=UTF-8`，java 报"找不到或无法加载主类 .encoding=UTF-8"（同样命令在用户手工终端里跑是正常的）。拆分机制未逐一验证，但现象已两次复现于嵌套场景。
- 规避：后台拉起 Java 进程时**跳过包装脚本，直接 `Start-Process -FilePath <java.exe 绝对路径> -ArgumentList '-Dfile.encoding=UTF-8','-jar','<jar 绝对路径>' -WorkingDirectory <项目目录> -RedirectStandardOutput/-RedirectStandardError <日志> -WindowStyle Hidden`**（Start-Process 的 ArgumentList 原样拼接、不经 PowerShell 二次解析，可直接启动 java）。注意：这会绕过脚本里的 .env 加载逻辑，若依赖 .env 需先手动把变量注入子进程环境或改用其他方式。
- 验证启动成功：轮询 `Get-CimInstance Win32_Process -Filter "Name='java.exe'"` 的 CommandLine 匹配 + 看应用日志的启动完成/长连接建立标志。
- **PowerShell 工具调用之间 shell 状态不保留（2026-12-14 实测踩坑）**：把 `$env:XX=...` 设环境变量和 `Start-Process` 拉起进程分在两次工具调用执行，第二次调用里环境变量已丢失，进程带着空凭据启动（表现为运行时才报"未配置令牌"）。需要注入环境变量的启动，**设变量与 Start-Process 必须在同一次调用内**完成。
- **代码变更后重启必须先重编译（2026-12-14 实测踩坑，一天两次）**：改完代码只 commit/重启进程、不 `mvn clean package`，跑的还是旧 jar——表现为"修复已推送但问题依旧"。规避：把「mvn clean package → 停旧进程 → 启动新 jar」固化为一个原子动作序列，禁止在中间插入其他步骤；重启后可用解包（`unzip -p xx.jar BOOT-INF/classes/...`）抽查关键配置/类确认新代码已进包。
- **Maven 增量编译卡旧状态 + IDE 污染 target（2026-12-14 实测踩坑）**：测试类改了但 `mvn test` 报 "Nothing to compile - all classes are up to date"，跑的是旧 .class（测试数悄悄变少、新测试没执行）；且 GoLand（ECJ）会往 target/test-classes 写含 "Unresolved compilation problem" 存根的坏类，Maven 又误判 up-to-date 直接复用。症状：测试计数突然变少/新测试没跑/报错信息含 "Unresolved compilation"。**规避：看到这类症状立即 `mvn clean test` 强制全量重编**；置信度要求高的验证一律用 clean（会与运行中 jar 的文件锁冲突时先停服务）。

# Jira MCP 认证与 Cookie 定时刷新（2026-12-16 实测沉淀）

- **两个 Jira 生产实例相互独立**：jira.n.xiaomi.com（Jira.N）与 jira-phone.mioffice.cn（Jira-phone）用户库独立，**PAT 不通用**，需各自在对应实例的 Personal Access Tokens 页面创建。
- **认证是双层结构**：CAS Cookie 过网关 + PAT（Bearer）过 Jira 应用层，缺一不可（实测：纯 Cookie 401，纯 PAT 被 302 到 CAS 登录页）。**网关 CAS Cookie 名会变更**（jira-phone 已从 `_aegis_cas_p` 变为 `_aegis_cas`，jira.n 现为 `_aegis_cas_p`）——配置前必须从浏览器 DevTools 或 playwright 实测确认当前 Cookie 名，不要沿用历史名字；Cookie 有效期 48h。
- **MCP 配置（用户级两个 server）**：`mcp-atlassian`（JIRA_URL=jira-phone.mioffice.cn）与 `mcp-atlassian-jiran`（JIRA_URL=jira.n.xiaomi.com），env 里 `JIRA_CUSTOM_HEADERS` 为 env 格式 `"Cookie=<名>=<值>"`。参考文档：https://mi.feishu.cn/wiki/P2YVw0QNBiyRJzkDydDctHlCnQc
- **Cookie 定时自动刷新**：Windows 计划任务 `JiraCookieRefresh`（每日 09:00，Register-ScheduledTask 注册）无头运行 `~/.claude/tools/jira-cookie/refresh.js`——复用该目录 profile 里 CAS SSO 会话自动续两域 Cookie，REST 校验 200 后经 claude mcp CLI 更新两个 server 配置；日志 `refresh.log`。CAS SSO 会话本身失效时无头刷新会 FAIL，需人工 `node jira-login.js`（有头）登录一次。
- **工具踩坑**：① `claude mcp add-json` 对已存在的同名 server **不会覆盖**（报 already exists 跳过），更新配置必须 remove 后再 add；② PowerShell 5.1 给 `schtasks /tr` 传内嵌引号会被吃掉（任务参数损坏），改用 `New-ScheduledTaskAction` + `Register-ScheduledTask`；③ node 里给 CLI 传含引号/特殊字符（`%`、`&` 等）的 JSON 必须用 `spawnSync` argv 数组，不能 `execSync` 拼 shell 字符串。
