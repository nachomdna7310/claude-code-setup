# claude-code-setup

Todo el setup de Claude Code: **27 plugins**, **190 skills** (184 en `skills/` + 6 que se clonan desde su repo) y **5 MCP servers**.

Actualizado: 2026-12-12.

## Instalación en 1 comando

```bash
git clone https://github.com/nachomdna7310/claude-code-setup.git
cd claude-code-setup
bash install.sh
```

Después reiniciá Claude Code.

Paso a paso, links y detalles: **[INSTALL.md](INSTALL.md)**
Prompt para pegarle a tu Claude: **[PROMPT.md](PROMPT.md)**

## Qué trae

- **Plugins oficiales**: superpowers, feature-dev, pr-review-toolkit, hookify, skill-creator, frontend-design, security-guidance, claude-md-management, commit-commands, session-report, claude-code-setup + 7 LSPs.
- **Plugins comunidad**: the-architect, ponytail, ui-ux-pro-max, ruflo-core, claude-mem, addy agent-skills, document-skills, **cloudflare** (skills oficiales de Cloudflare: Workers, Wrangler, Durable Objects, Zero Trust…).
- **184 skills** en `skills/`: game dev completo, diseño/animación (Emil Kowalski, taste-skill, huashu-design, scroll-craft), backend y testing por lenguaje, seguridad (strix, ECC, security-bounty-hunter, skill-inspector, production-audit), ingeniería inversa (reverse-engineer, REA), research, graphify.
- **6 skills como repos git** (gstack, humanizalo, claude-webkit, claude-banana, skill-vault, whatsapp-agentkit).
- **MCP**: chrome-devtools, playwright, context7, firecrawl (con tu key) y rea (opcional, ingeniería inversa).

## Notas

- No hay ninguna API key en este repo. Firecrawl necesita la tuya (https://firecrawl.dev).
- De ruflo instalar **solo `ruflo-core`**: los sub-plugins de trading ejecutan operaciones financieras reales.
- `reverse-engineer` y `reverse-engineer-anything` son para analizar software propio o con permiso escrito del dueño.
- `install.sh` copia las skills con `cp -Rn`: no pisa las que ya tengas.

## Skills incluidas (`skills/`)

| Skill | Qué hace |
|---|---|
| a11y-debugging | Uses Chrome DevTools MCP for accessibility (a11y) debugging and auditing based on web.dev guidelines. Use when testing semantic HTML, ARIA labels, focus stat… |
| adopt | Brownfield onboarding — audits existing project artifacts for template format compliance (not just existence), classifies gaps by impact, and produces a numb… |
| agent-reach | MUST USE when user wants to 调研/research/搜索/search/查/找/look up anything on the internet — e.g. 全网调研 X / 帮我调研一下 X / 查一下 X / 搜搜 X / 看看大家怎么评价 X / X 上有什么讨论 / rese… |
| animate | Build an animation from scratch, making the decisions in the order that determines whether it feels right — should it animate at all, what purpose, which too… |
| animate-expo | Build animations in React Native and Expo, making the decisions in the order that determines whether they feel right — should it animate, which thread it run… |
| animation-vocabulary | Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover opens" → Pop… |
| api-design | 生产级 API 的 REST API 设计模式，包括资源命名、状态码、分页、过滤、错误响应、版本控制和速率限制。 |
| apple-design | Apple's approach to interface design and fluid, physical motion, translated for the web. Use when building or reviewing gesture-driven UI, spring animations,… |
| architecture-decision | Creates an Architecture Decision Record (ADR) documenting a significant technical decision, its context, alternatives considered, and consequences. Every maj… |
| architecture-review | Validates completeness and consistency of the project architecture against all GDDs. Builds a traceability matrix mapping every GDD technical requirement to… |
| art-bible | Guided, section-by-section Art Bible authoring. Creates the visual identity specification that gates all asset production. Run after /brainstorm is approved… |
| article-writing | 编写文章、指南、博客帖子、教程、新闻通讯（newsletter）以及其他长篇内容。这些内容具有从提供的示例或品牌指南中提取出的独特语气。当用户需要比段落更长的精美文案，且对语气一致性、结构和可信度有要求时，请使用此技能（Skill）。 |
| ask-sonner | Guide to Sonner, the React toast library — install and wire up the Toaster, pick the right toast() call, promise and loading toasts, updating, dismissing and… |
| asset-audit | Audits game assets for compliance with naming conventions, file size budgets, format standards, and pipeline requirements. Identifies orphaned assets, missin… |
| asset-spec | Generate per-asset visual specifications and AI generation prompts from GDDs, level docs, or character profiles. Produces structured spec files and updates t… |
| autonomous-loops | 自主运行 Claude Code 循环的模式与架构 —— 从简单的顺序流水线到 RFC 驱动的多智能体 DAG 系统。 |
| backend-patterns | 后端架构模式、API 设计、数据库优化以及针对 Node.js、Express 和 Next.js API 路由的服务端最佳实践。 |
| balance-check | Analyzes game balance data files, formulas, and configuration to identify outliers, broken progressions, degenerate strategies, and economy imbalances. Use a… |
| brainstorm | Guided game concept ideation — from zero idea to a structured game concept document. Uses professional studio ideation techniques, player psychology framewor… |
| brutalist-skill | Raw mechanical interfaces fusing Swiss typographic print with military terminal aesthetics. Rigid grids, extreme type scale contrast, utilitarian color, anal… |
| bug-report | Creates a structured bug report from a description, or analyzes code to identify potential bugs. Ensures every bug report has full reproduction steps, severi… |
| bug-triage | Read all open bugs in production/qa/bugs/, re-evaluate priority vs. severity, assign to sprints, surface systemic trends, and produce a triage report. Run at… |
| building-components | Guide for building modern, accessible, and composable UI components. Use when building new components, implementing accessibility, creating composable APIs,… |
| changelog | Auto-generates a changelog from git commits, sprint data, and design documents. Produces both internal and player-facing versions. |
| chrome-bridge-automation | Vision-driven browser automation using Midscene Bridge mode. Operates entirely from screenshots — no DOM or accessibility labels required. Can interact with… |
| chrome-devtools | Uses Chrome DevTools via MCP for efficient debugging, troubleshooting and browser automation. Use when debugging web pages, automating browser interactions,… |
| chrome-devtools-cli | Use this skill to write shell scripts or run shell commands to automate tasks in the browser or otherwise use Chrome DevTools via CLI. |
| ci-security-scanning-with-strix | Add security scanning to CI/CD with Strix — GitHub Actions, GitLab CI, or any pipeline — so every pull request gets a diff-scoped AI pentest that blocks vuln… |
| clickhouse-io | ClickHouse 数据库模式、查询优化、分析以及高性能分析负载的数据工程最佳实践。 |
| code-review | Performs an architectural and quality code review on a specified file or set of files. Checks for coding standard compliance, architectural pattern adherence… |
| coding-standards | 适用于 TypeScript、JavaScript、React 和 Node.js 开发的通用编码标准、最佳实践和模式。 |
| configure-ecc | Everything Claude Code 的交互式安装程序 —— 引导用户选择并将技能（Skills）和规则（Rules）安装到用户级或项目级目录，验证路径，并可选地优化已安装的文件。 |
| consistency-check | Scan all GDDs against the entity registry to detect cross-document inconsistencies: same entity with different stats, same item with different values, same f… |
| content-audit | Audit GDD-specified content counts against implemented content. Identifies what's planned vs built. |
| content-engine | 为 X、LinkedIn、TikTok、YouTube、时事通讯（Newsletters）以及跨平台重用活动创建平台原生（platform-native）的内容系统。当用户需要社交帖子、推文串（threads）、脚本、内容日历，或将单一资源资产清晰地适配到多个平台时使用。 |
| content-hash-cache-pattern | 使用 SHA-256 内容哈希缓存高昂的文件处理结果 —— 与路径无关、自动失效且服务层分离。 |
| context7-cli | Use the ctx7 CLI to fetch library documentation, manage AI coding skills, and configure Context7 MCP. Activate when the user mentions "ctx7" or "context7", n… |
| context7-mcp | This skill should be used when the user asks about libraries, frameworks, API references, or needs code examples. Activates for setup questions, code generat… |
| continuous-learning | Automatically extract reusable patterns from Claude Code sessions and save them as learned skills for future use. |
| continuous-learning-v2 | 基于本能（Instinct）的学习系统，通过钩子（hooks）观察会话，创建带有置信度评分的原子本能，并将其演化为技能（Skills）、命令（Commands）或智能体（Agents）。v2.1 版本增加了项目作用域（project-scoped）的本能，以防止跨项目污染。 |
| cost-aware-llm-pipeline | LLM API 使用成本优化模式——基于任务复杂度的模型路由、预算跟踪、重试逻辑和提示词缓存。 |
| cpp-coding-standards | 基于 C++ 核心指南 (isocpp.github.io) 的 C++ 编码规范。在编写、评审或重构 C++ 代码时使用，以强制执行现代、安全且地道的实践。 |
| cpp-testing | 仅在编写/更新/修复 C++ 测试、配置 GoogleTest/CTest、诊断失败或不稳定的测试、或添加覆盖率/检测器（Sanitizers）时使用。 |
| create-architecture | Guided, section-by-section authoring of the master architecture document for the game. Reads all GDDs, the systems index, existing ADRs, and the engine refer… |
| create-control-manifest | After architecture is complete, produces a flat actionable rules sheet for programmers — what you must do, what you must never do, per system and per layer.… |
| create-epics | Translate approved GDDs + architecture into epics — one epic per architectural module. Defines scope, governing ADRs, engine risk, and untraced requirements.… |
| create-stories | Break a single epic into implementable story files. Reads the epic, its GDD, governing ADRs, and control manifest. Each story embeds its GDD requirement TR-I… |
| database-migrations | 跨 PostgreSQL、MySQL 及常用 ORM（Prisma、Drizzle、Django、TypeORM、golang-migrate）的模式变更（schema changes）、数据迁移、回滚及零停机部署（zero-downtime deployments）的数据库迁移最佳实践。 |
| day-one-patch | Prepare a day-one patch for a game launch. Scopes, prioritises, implements, and QA-gates a focused patch addressing known issues discovered after gold master… |
| debug-optimize-lcp | Guides debugging and optimizing Largest Contentful Paint (LCP) using Chrome DevTools MCP tools. Use this skill whenever the user asks about LCP performance,… |
| deep-research | Use this skill instead of WebSearch for ANY question requiring web research. Trigger on queries like "what is X", "explain X", "compare X and Y", "research X… |
| deployment-patterns | Deployment workflows, CI/CD pipeline patterns, Docker containerization, health checks, rollback strategies, and production readiness checklists for web appli… |
| design-review | Reviews a game design document for completeness, internal consistency, implementability, and adherence to project design standards. Run this before handing a… |
| design-system | Guided, section-by-section GDD authoring for a single game system. Gathers context from existing docs, walks through each required section collaboratively, c… |
| dev-story | Read a story file and implement it. Loads the full context (story, GDD requirement, ADR guidelines, control manifest), routes to the right programmer agent f… |
| django-patterns | Django 架构模式、使用 DRF 的 REST API 设计、ORM 最佳实践、缓存、信号（Signals）、中间件（Middleware）以及生产级 Django 应用。 |
| django-security | Django 安全最佳实践，涵盖身份验证、授权、CSRF 防护、SQL 注入预防、XSS 预防以及安全部署配置。 |
| django-tdd | 使用 pytest-django 进行 Django 测试的策略、TDD 方法论、factory_boy、Mock 模拟、测试覆盖率以及测试 Django REST Framework API。 |
| django-verification | 针对 Django 项目的验证循环：包含数据库迁移、代码检查、带覆盖率的测试、安全扫描，以及在发布或 PR 前的部署就绪检查。 |
| docker-patterns | 用于本地开发、容器安全、网络、卷策略和多服务编排的 Docker 与 Docker Compose 模式。 |
| e2e-testing | Playwright E2E 测试模式、页面对象模型 (Page Object Model)、配置、CI/CD 集成、产物管理以及不稳定测试 (Flaky Test) 策略。 |
| emil-design-eng | This skill encodes Emil Kowalski's philosophy on UI polish, component design, animation decisions, and the invisible details that make software feel great. |
| estimate | Estimates task effort by analyzing complexity, dependencies, historical velocity, and risk factors. Produces a structured estimate with confidence levels. |
| eval-harness | 为 Claude Code 会话提供的正式评测框架，实现了评测驱动开发（EDD）原则 |
| find-animation-opportunities | Search a codebase or UI for places that don't animate but should, and reject everything that shouldn't. Read-only; it proposes motion with exact values, it d… |
| find-docs | Retrieves up-to-date documentation, API references, and code examples for any developer technology. Use this skill whenever the user asks about a specific li… |
| fix-security-vulnerabilities-with-strix | Fix security vulnerabilities found by a Strix pentest (open-source CLI or app.strix.ai cloud) — triage by severity, patch the root cause rather than the symp… |
| foundation-models-on-device | Apple FoundationModels 框架，用于设备端大语言模型（LLM）—— iOS 26+ 中的文本生成、配合 @Generable 的引导式生成、工具调用以及快照流式传输。 |
| frontend-patterns | 针对 React、Next.js、状态管理、性能优化及 UI 最佳实践的前端开发模式。 |
| frontend-slides | 从头开始创建令人惊叹、动画丰富的 HTML 演示文稿，或通过转换 PowerPoint 文件生成。当用户想要构建演示文稿、将 PPT/PPTX 转换为网页版，或为演讲/路演创建幻灯片时使用。帮助非设计师通过视觉探索而非抽象选择来发现他们的审美。 |
| gate-check | Validate readiness to advance between development phases. Produces a PASS/CONCERNS/FAIL verdict with specific blockers and required artifacts. Use when user… |
| golang-patterns | 编写稳健、高效且易于维护的 Go 应用程序的惯用模式、最佳实践和约定。 |
| golang-testing | Go 测试模式，包括表格驱动测试、子测试、基准测试、模糊测试和测试覆盖率。遵循具有惯用 Go 实践的 TDD 方法论。 |
| graphify | Use for any question about a codebase, its architecture, file relationships, or project content — especially when graphify-out/ exists, where the question sh… |
| help | Analyzes what is done and the users query and offers advice on what to do next. Use if user says what should I do next or what do I do now or I'm stuck or I… |
| hotfix | Emergency fix workflow that bypasses normal sprint processes with a full audit trail. Creates hotfix branch, tracks approvals, and ensures the fix is backpor… |
| huashu-design | 花叔Design——用HTML做高保真原型、幻灯片、动画、可视化与专家评审。任何新设计100%先出三个方向初稿给用户选（指定风格/品牌也不豁免），选定后才执行。触发词：做原型、PPT、幻灯片、动画、设计风格、评审、做个HTML页面、UI mockup、导出MP4/GIF、做个好看的。生产级Web App/需后端的… |
| humanizer | Remove signs of AI-generated writing from text. Use when editing or reviewing text to make it sound more natural and human-written. Based on Wikipedia's comp… |
| image-to-code-skill | Elite website image-to-code skill for Codex. For visually important web tasks, it must first generate the design image(s) itself, deeply analyze them, then i… |
| impeccable | Use when the user wants to design, redesign, shape, critique, audit, polish, clarify, distill, harden, optimize, adapt, animate, colorize, extract, or otherw… |
| improve-animations | Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation plans for other… |
| investment-analysis | Multi-agent investment research and analysis system by Tododeia. Use when the user wants market analysis, investment research, or a summary of current opport… |
| investor-materials | 创建并更新路演 PPT（Pitch Decks）、一页纸简介（One-pagers）、投资备忘录（Investor Memos）、加速器申请（Accelerator Applications）、财务模型（Financial Models）以及融资材料。当用户需要面向投资者的文档、预测、资金用途表（Use-of-f… |
| investor-outreach | Draft cold emails, warm intro blurbs, follow-ups, update emails, and investor communications for fundraising. Use when the user wants outreach to angels, VCs… |
| iterative-retrieval | 逐步优化上下文检索以解决子智能体（subagent）上下文问题的模式。 |
| java-coding-standards | Spring Boot 服务的 Java 编码规范：命名、不可变性、Optional 使用、流（streams）、异常、泛型以及项目布局。 |
| jpa-patterns | JPA/Hibernate 模式，涵盖 Spring Boot 中的实体设计、关系、查询优化、事务、审计、索引、分页和连接池。 |
| karpathy-guidelines | Behavioral guidelines to reduce common LLM coding mistakes. Use when writing, reviewing, or refactoring code to avoid overcomplication, make surgical changes… |
| launch-checklist | Complete launch readiness validation covering every department: code, content, store, marketing, community, infrastructure, legal, and go/no-go sign-offs. |
| liquid-glass-design | iOS 26 灵动玻璃（Liquid Glass）设计系统 — 适用于 SwiftUI、UIKit 和 WidgetKit 的具有模糊、反射和交互式变形效果的动态玻璃材质。 |
| localize | Full localization pipeline: scan for hardcoded strings, extract and manage string tables, validate translations, generate translator briefings, run cultural/… |
| managed-pentesting-with-strix | Run a managed pentest of a web app or API through the app.strix.ai REST API — no local Docker, LLM key, or install needed. Create an API token, register doma… |
| map-systems | Decompose a game concept into individual systems, map dependencies, prioritize design order, and create the systems index. |
| market-research | 执行市场研究（market research）、竞争分析、投资者尽职调查和行业情报，提供来源引用及面向决策的摘要。当用户需要市场规模估算、竞品对比、基金研究、技术扫描或为业务决策提供支持的研究时，请使用此技能。 |
| memory-leak-debugging | Diagnoses and resolves memory leaks in JavaScript/Node.js applications. Use when a user reports high memory usage, OOM errors, or wants to capture, compare,… |
| milestone-review | Generates a comprehensive milestone progress review including feature completeness, quality metrics, risk assessment, and go/no-go recommendation. Use at mil… |
| minimalist-skill | Clean editorial-style interfaces. Warm monochrome palette, typographic contrast, flat bento grids, muted pastels. No gradients, no heavy shadows. |
| nutrient-document-processing | 使用 Nutrient DWS API 处理、转换、OCR、提取、脱敏、签名和填充文档。支持 PDF、DOCX、XLSX、PPTX、HTML 和图像。 |
| onboard | Generates a contextual onboarding document for a new contributor or agent joining the project. Summarizes project state, architecture, conventions, and curre… |
| output-skill | Overrides default LLM truncation behavior. Enforces complete code generation, bans placeholder patterns, and handles token-limit splits cleanly. Apply to any… |
| patch-notes | Generate player-facing patch notes from git history, sprint data, and internal changelogs. Translates developer language into clear, engaging player communic… |
| penetration-testing-with-strix | Pentest a web app, API, codebase, repository, URL, domain, or IP with Strix — autonomous AI penetration testing that exploits and proves vulnerabilities (OWA… |
| perf-profile | Structured performance profiling workflow. Identifies bottlenecks, measures against budgets, and generates optimization recommendations with priority rankings. |
| pick-ui-library | Pick the right library for a given frontend task from a curated, opinionated list — numbers, OTP inputs, charts, command menus, virtualization, drag and drop… |
| plankton-code-quality | 使用 Plankton 实现编写时代码质量强制执行 —— 通过钩子在每次文件编辑时进行自动格式化、代码检查，并由 Claude 驱动自动修复。 |
| playtest-report | Generates a structured playtest report template or analyzes existing playtest notes into a structured format. Use this to standardize playtest feedback colle… |
| playwright-cli | Automates browser interactions for web testing, form filling, screenshots, and data extraction. Use when the user needs to navigate websites, interact with w… |
| postgres-patterns | PostgreSQL 数据库模式，用于查询优化、架构设计、索引和安全性。基于 Supabase 最佳实践。 |
| production-audit | Local-evidence production readiness audit for shipped apps, pre-launch reviews, post-merge checks, and "what breaks in prod?" questions without sending repo… |
| project-guidelines-example | 基于真实生产应用程序的项目特定技能（Skill）模板示例。 |
| project-stage-detect | Automatically analyze project state, detect stage, identify gaps, and recommend next steps based on existing artifacts. Use when user asks 'where are we in d… |
| propagate-design-change | When a GDD is revised, scans all ADRs and the traceability index to identify which architectural decisions are now potentially stale. Produces a change impac… |
| prototype | Build multiple genuinely different versions of a UI piece you describe, rendered behind a visual picker so you can flip through them live and promote the one… |
| python-patterns | 构建健壮、高效且易于维护的 Python 应用程序的 Python 惯用法（Pythonic idioms）、PEP 8 标准、类型提示（Type hints）以及最佳实践。 |
| python-testing | 使用 pytest、TDD 方法论、测试夹具（Fixtures）、模拟（Mocking）、参数化（Parametrization）以及覆盖率要求的 Python 测试策略。 |
| quick-design | Lightweight design spec for small changes — tuning adjustments, minor mechanics, balance tweaks. Skips full GDD authoring when a system GDD already exists or… |
| redesign-skill | Upgrades existing websites and apps to premium quality. Audits current design, identifies generic AI patterns, and applies high-end design standards without… |
| regex-vs-llm-structured-text | 在解析结构化文本时，用于在正则表达式（Regex）和大型语言模型（LLM）之间进行选择的决策框架——优先使用正则表达式，仅针对低置信度的边界情况引入 LLM。 |
| regression-suite | Map test coverage to GDD critical paths, identify fixed bugs without regression tests, flag coverage drift from new features, and maintain tests/regression-s… |
| release-checklist | Generates a comprehensive pre-release validation checklist covering build verification, certification requirements, store metadata, and launch readiness. |
| retrospective | Generates a sprint or milestone retrospective by analyzing completed work, velocity, blockers, and patterns. Produces actionable insights for the next iterat… |
| reverse-document | Generate design or architecture documents from existing implementation. Works backwards from code/prototypes to create missing planning docs. |
| reverse-engineer | Expert reverse engineer specializing in binary analysis, disassembly, decompilation, and software analysis. Masters IDA Pro, Ghidra, radare2, x64dbg, and mod… |
| reverse-engineer-anything | Reverse engineer native, managed, Electron/JavaScript, packaged, firmware, and browser targets with REA. Use shipped-artifact or requested runtime evidence t… |
| review-all-gdds | Holistic cross-GDD consistency and game design review. Reads all system GDDs simultaneously and checks for contradictions between them, stale references, own… |
| review-animations | Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. Default to flagging; approval is earned. |
| scope-check | Analyze a feature or sprint for scope creep by comparing current scope against the original plan. Flags additions, quantifies bloat, and recommends cuts. Use… |
| scroll-craft | Build premium scroll-driven landing pages for service, product, food, and drink brands. Plan the visitor journey, page grammar, emotional peak, and bespoke s… |
| search-first | Research-before-coding workflow. Search for existing tools, libraries, and patterns before writing custom code. Invokes the researcher agent. |
| security-audit | Audit the game for security vulnerabilities: save tampering, cheat vectors, network exploits, data exposure, and input validation gaps. Produces a prioritise… |
| security-bounty-hunter | Hunt for exploitable, bounty-worthy security issues in repositories. Focuses on remotely reachable vulnerabilities that qualify for real reports instead of n… |
| security-review | Use this skill when adding authentication, handling user input, working with secrets, creating API endpoints, or implementing payment/sensitive features. Pro… |
| security-scan | Scan your Claude Code configuration (.claude/ directory) for security vulnerabilities, misconfigurations, and injection risks using AgentShield. Checks CLAUD… |
| seo-audit | When the user wants to audit, review, or diagnose SEO issues on their site. Also use when the user mentions "SEO audit," "technical SEO," "why am I not ranki… |
| setup-engine | Configure the project's game engine and version. Pins the engine in CLAUDE.md, detects knowledge gaps, and populates engine reference docs via WebSearch when… |
| shadcn-ui | shadcn/ui component library for React with Tailwind CSS - copy-paste accessible components with full code ownership |
| skill-improve | Improve a skill using a test-fix-retest loop. Runs static checks, proposes targeted fixes, rewrites the skill, re-tests, and keeps or reverts based on score… |
| skill-inspector | Review AI agent skills before installation using NVIDIA SkillSpector and source-aware semantic review. Use when asked whether a skill or downloaded skill fol… |
| skill-stocktake | 用于对 Claude 技能（Skills）和命令进行质量审计。支持快速扫描（Quick Scan，仅针对变更的技能）和全面盘点（Full Stocktake）模式，并通过子智能体（subagent）进行顺序批处理评估。 |
| skill-test | Validate skill files for structural compliance and behavioral correctness. Three modes: static (linter), spec (behavioral), audit (coverage report). |
| smoke-check | Run the critical path smoke test gate before QA hand-off. Executes the automated test suite, verifies core functionality, and produces a PASS/FAIL report. Ru… |
| soak-test | Generate a soak test protocol for extended play sessions. Defines what to observe, measure, and log during long play sessions to surface slow leaks, fatigue… |
| soft-skill | Teaches the AI to design like a high-end agency. Defines the exact fonts, spacing, shadows, card structures, and animations that make a website feel expensiv… |
| springboot-patterns | Spring Boot 架构模式、REST API 设计、分层服务、数据访问、缓存、异步处理和日志记录。适用于 Java Spring Boot 后端开发。 |
| springboot-security | Spring Boot 服务的身份验证/授权、校验、CSRF、机密管理、响应头、速率限制及依赖安全的 Spring Security 最佳实践。 |
| springboot-tdd | 使用 JUnit 5、Mockito、MockMvc、Testcontainers 和 JaCoCo 进行 Spring Boot 的测试驱动开发 (TDD)。在添加功能、修复 Bug 或进行重构时使用。 |
| springboot-verification | Spring Boot 项目验证循环：包含构建、静态分析、带覆盖率的测试、安全扫描，以及发布或 PR 前的差异审查。 |
| sprint-plan | Generates a new sprint plan or updates an existing one based on the current milestone, completed work, and available capacity. Pulls context from production… |
| sprint-status | Fast sprint status check. Reads the current sprint plan, scans story files for status, and produces a concise progress snapshot with burndown assessment and… |
| start | First-time onboarding — asks where you are, then guides you to the right workflow. No assumptions. |
| story-done | End-of-story completion review. Reads the story file, verifies each acceptance criterion against the implementation, checks for GDD/ADR deviations, prompts c… |
| story-readiness | Validate that a story file is implementation-ready. Checks for embedded GDD requirements, ADR references, engine notes, clear acceptance criteria, and no ope… |
| strategic-compact | Suggests manual context compaction at logical intervals to preserve context through task phases rather than arbitrary auto-compaction. |
| swift-actor-persistence | Swift 中使用 actor 实现的线程安全数据持久化 —— 结合内存缓存与文件存储，从设计上消除数据竞争。 |
| swift-concurrency-6-2 | Swift 6.2 易用的并发（Approachable Concurrency）—— 默认单线程，使用 @concurrent 进行显式后台卸载，针对主执行角色（Main Actor）类型的隔离一致性。 |
| swift-protocol-di-testing | 基于协议的依赖注入（Protocol-based Dependency Injection），通过精简的协议和 Swift 测试框架（Swift Testing）来模拟文件系统、网络和外部 API，编写可测试的 Swift 代码。 |
| swiftui-patterns | SwiftUI 架构模式，使用 @Observable 进行状态管理，视图组合、导航、性能优化以及现代 iOS/macOS UI 最佳实践。 |
| taste-skill | Anti-slop frontend skill for landing pages, portfolios, and redesigns. The agent reads the brief, infers the right design direction, and ships interfaces tha… |
| tdd-workflow | 在编写新功能、修复 Bug 或重构代码时使用此技能。强制执行测试驱动开发（TDD），包括单元测试、集成测试和 E2E 测试，且覆盖率需达到 80% 以上。 |
| team-audio | Orchestrate audio team: audio-director + sound-designer + technical-artist + gameplay-programmer for full audio pipeline from direction to implementation. |
| team-combat | Orchestrate the combat team: coordinates game-designer, gameplay-programmer, ai-programmer, technical-artist, sound-designer, and qa-tester to design, implem… |
| team-level | Orchestrate level design team: level-designer + narrative-director + world-builder + art-director + systems-designer + qa-tester for complete area/level crea… |
| team-live-ops | Orchestrate the live-ops team for post-launch content planning: coordinates live-ops-designer, economy-designer, analytics-engineer, community-manager, write… |
| team-narrative | Orchestrate the narrative team: coordinates narrative-director, writer, world-builder, and level-designer to create cohesive story content, world lore, and n… |
| team-polish | Orchestrate the polish team: coordinates performance-analyst, technical-artist, sound-designer, and qa-tester to optimize, polish, and harden a feature or ar… |
| team-qa | Orchestrate the QA team through a full testing cycle. Coordinates qa-lead (strategy + test plan) and qa-tester (test case writing + bug reporting) to produce… |
| team-release | Orchestrate the release team: coordinates release-manager, qa-lead, devops-engineer, and producer to execute a release from candidate to deployment. |
| team-ui | Orchestrate the UI team through the full UX pipeline: from UX spec authoring through visual design, implementation, review, and polish. Integrates with /ux-d… |
| tech-debt | Track, categorize, and prioritize technical debt across the codebase. Scans for debt indicators, maintains a debt register, and recommends repayment scheduling. |
| test-evidence-review | Quality review of test files and manual evidence documents. Goes beyond existence checks — evaluates assertion coverage, edge case handling, naming conventio… |
| test-flakiness | Detect non-deterministic (flaky) tests by reading CI run logs or test result history. Aggregates pass rates per test, identifies intermittent failures, recom… |
| test-helpers | Generate engine-specific test helper libraries for the project's test suite. Reads existing test patterns and produces tests/helpers/ with assertion utilitie… |
| test-setup | Scaffold the test framework and CI/CD pipeline for the project's engine. Creates the tests/ directory structure, engine-specific test runner configuration, a… |
| troubleshooting | Uses Chrome DevTools MCP and documentation to troubleshoot connection and target issues. Trigger this skill when list_pages, new_page, or navigate_page fail,… |
| ux-design | Guided, section-by-section UX spec authoring for a screen, flow, or HUD. Reads game concept, player journey, and relevant GDDs to provide context-aware desig… |
| ux-review | Validates a UX spec, HUD design, or interaction pattern library for completeness, accessibility compliance, GDD alignment, and implementation readiness. Prod… |
| vercel-deploy | Deploy applications and websites to Vercel. Use when the user requests deployment actions like "deploy my app", "deploy and give me the link", "push this liv… |
| vercel-react-best-practices | React and Next.js performance optimization guidelines from Vercel Engineering. This skill should be used when writing, reviewing, or refactoring React/Next.j… |
| verification-loop | Claude Code 会话的全方位验证系统。 |
| vertical-slice | Pre-Production validation — build a production-quality end-to-end build to confirm the full game loop is achievable before committing to Production. Run afte… |
| visa-doc-translate | 将签证申请文件（图像）翻译成英文，并创建包含原文和译文的双语 PDF。 |
| web-design-guidelines | Review UI code for Web Interface Guidelines compliance. Use when asked to "review my UI", "check accessibility", "audit design", "review UX", or "check my si… |
| web-reader | Implement web page content extraction capabilities using the z-ai-web-dev-sdk. Use this skill when the user needs to scrape web pages, extract article conten… |
| write-swift | How to write modern Swift well — modeling with value types, Swift 6 data-race safety and approachable concurrency (@concurrent, main-actor-by-default, actors… |

## Skills que se instalan clonando su repo

| Skill | Qué hace |
|---|---|
| claude-banana | Escribe el prompt ideal para generar la imagen que pides (repo git). |
| claude-webkit | Kit web de Hainrixz: crea y mejora sitios con Claude Code (repo git). |
| gstack | Router for the gstack skill suite. (gstack) |
| humanizalo | Detects and eliminates 40 AI writing tells across vocabulary, structure, formatting, content inflation, and communication artifacts. Includes personality inj… |
| skill-vault | Biblioteca personal para organizar y buscar skills de Claude Code (repo git). |
| whatsapp-agentkit | Arma un agente de WhatsApp con IA paso a paso (repo git). |

## Origen y licencias

Origen de las skills sumadas o corregidas en la actualización de diciembre de 2026 (todas con licencia que permite redistribuirlas); el crédito es de sus autores:

| Skills | Origen | Licencia |
|---|---|---|
| animate, animate-expo, animation-vocabulary, apple-design, ask-sonner, emil-design-eng, find-animation-opportunities, improve-animations, pick-ui-library, prototype, review-animations, write-swift | https://github.com/emilkowalski/skills | MIT |
| taste-skill, soft-skill, minimalist-skill, brutalist-skill, redesign-skill, output-skill, image-to-code-skill | https://github.com/Leonxlnx/taste-skill | MIT |
| huashu-design | https://github.com/alchaincyf/huashu-design | MIT (trae su `LICENSE`) |
| scroll-craft | https://github.com/nateherkai/scroll-craft | MIT |
| reverse-engineer | https://github.com/sickn33/antigravity-awesome-skills | MIT |
| reverse-engineer-anything | https://github.com/morluto/rea (`rea-agents` en npm) | MIT |
| skill-inspector | https://github.com/NVIDIA/SkillSpector | Apache-2.0 |
| investment-analysis | https://github.com/Hainrixz/maia-skill | MIT |
| security-review, security-scan, production-audit, security-bounty-hunter (`origin: ECC`) | https://github.com/affaan-m/ECC | MIT |
| gstack, humanizalo, claude-webkit, claude-banana, skill-vault, whatsapp-agentkit | se clonan desde su repo (ver `install.sh`) | MIT |
| Plugin cloudflare | https://github.com/cloudflare/skills | Apache-2.0 |
