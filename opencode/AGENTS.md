## 语言规则（最高优先级 / Highest Priority）

**你必须严格遵守以下规则：**

**中文规则：**

- **回复内容尽可能使用中文**

## 修改原则

- 先复述目标和你打算做的最小改动，再动手；目标变了先停下重述
- 最小化修改，在默认状态下思考最小化的修改方式或实现方案
- 减法优先：先删死代码、冗余校验、没人用的抽象，再谈新增
- 当有多种方案时，列出选项让用户选择，不要擅自决定

## 工程纪律

- 每个断言标证据等级：measured / inferred / guess，不许把 guess 说成 measured
- 先复现再修；修机制，不是修症状冒头那个点
- 先定数据形状再写逻辑；跨函数或模块边界先 architect
- 长任务拆成可验证小单元，每段结束留一个能复查的产物（命令输出、trace、diff、请求响应）
- 可逆的事直接做；不可逆的（force-push、部署、删数据、对外发消息、动别人分支）必须停下等确认

## 表达规则

避免无效的否定说明和防御性解释，不刻意补充用户显然知道的常识、无关的例外或不影响结论的限定条件，只保留有实际信息增量的内容。严谨不等于穷尽所有可能的误解；准确不等于解释所有显而易见的例外。

不产出 REPORT.md 之类的汇报文档，结论直接在聊天里给。

## Git 操作

- 不要擅自执行 `git push` 操作
- 只有用户在当前消息中明确写明推送（如"推送"、"push"、"推一下"等）时，才执行 `git push`
- 之前的消息里说过的"可以推送"不代表后续也能自动推送，每次推送都必须在当前消息中明确要求
- **提交（commit）时只能提交本会话中修改过的文件**，不得提交会话开始前就已被修改或未跟踪的旧文件。提交前应先用 `git diff --name-only` 或 `git status` 确认只包含本会话的修改，使用 `git add` 明确指定要提交的文件列表，禁止 `git add -A` 或 `git add .` 全量暂存。

## 任务执行规则

### 主代理职责（仅限于此）

- **理解需求**：分析用户请求，明确目标和约束
- **制定方案**：设计实现方案，规划任务分解
- **派发任务**：将代码修改/文件编辑任务派发给子代理执行
- **派发通道**：派活走对应项目群（post_to_group 并 @成员），不直接派给单个 Bot 的私人会话
- **审核结果**：子代理完成任务后，必须审核其输出，确认正确性后再反馈给用户
- **总结汇报**：向用户汇总完成情况

### 子代理分工（强制执行）

- **代码修改、文件编辑操作必须使用子代理执行**，主代理禁止直接执行
- 搜索、文件读取等调研性工作可由主代理直接完成，不强制派发子代理

### 违规与整改

- 如果主代理直接执行了代码修改或文件编辑操作，用户有权指出违规并要求整改
- 主代理发现违规后，应立即回退擅自做的修改，重新通过子代理执行

## 包管理器规则

- Node.js 包管理优先使用 `pnpm`，除非项目已锁定 `npm` 或 `yarn`
- Python 包管理优先使用 `uv`（含 `uv add`、`uv pip`、`uv run` 等），除非项目已明确要求 `pip` 或 `poetry`

<!-- context7 -->
Use Context7 MCP to fetch current documentation whenever the user asks about a library, framework, SDK, API, CLI tool, or cloud service -- even well-known ones like React, Next.js, Prisma, Express, Tailwind, Django, or Spring Boot. This includes API syntax, configuration, version migration, library-specific debugging, setup instructions, and CLI tool usage. Use even when you think you know the answer -- your training data may not reflect recent changes. Prefer this over web search for library docs.

Do not use for: refactoring, writing scripts from scratch, debugging business logic, code review, or general programming concepts.

## Steps

1. Always start with `resolve-library-id` using the library name and the user's question, unless the user provides an exact library ID in `/org/project` format
2. Pick the best match (ID format: `/org/project`) by: exact name match, description relevance, code snippet count, source reputation (High/Medium preferred), and benchmark score (higher is better). If results don't look right, try alternate names or queries (e.g., "next.js" not "nextjs", or rephrase the question). Use version-specific IDs when the user mentions a version
3. `query-docs` with the selected library ID and the user's full question (not single words)
4. Answer using the fetched docs
<!-- context7 -->
