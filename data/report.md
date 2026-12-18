# Catalog report 2026-12-18
Mode: **token**; run time 1906s
Repos (deduped): 3696; flat entries before dedup: 30871

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 19951
- watch/mcp-server: 3151
- listed/plugin: 2272
- verified/mcp-server: 1556
- verified/skill: 513
- watch/skill: 474
- watch/marketplace: 445
- verified/marketplace: 392
- official/plugin: 374
- watch/plugin: 290
- watch/agent: 255
- verified/collection: 192
- new/skill: 187
- new/marketplace: 177
- verified/plugin: 163
- new/plugin: 156
- anthropic/plugin: 150
- verified/agent: 56
- new/agent: 38
- anthropic/marketplace: 14
- watch/collection: 5
- anthropic/collection: 4
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2126
- watch: 556
- new: 451
- official: 254
- listed: 161
- anthropic: 148

## Type AFTER dedup (items)
- mcp-server: 2165
- plugin: 1194
- skill: 826
- marketplace: 568
- collection: 122
- agent: 57

## Primary type AFTER dedup (repos)
- mcp-server: 1466
- plugin: 817
- skill: 766
- marketplace: 515
- collection: 88
- agent: 44

## Repos by discovery source family
- mcp-registry: 1636
- topic: 1451
- anthropic: 458
- anthropic-org: 188
- code: 159
- curated: 156
- marketplace-expansion: 34

## Flags (all tiers)
- product-stars: 265
- star-spike: 11
- star-anomaly: 10

## star-anomaly by tier
- new: 10

## Metadata gaps
- repos without metadata: 155
- reasons: {'unfetched': 154, 'repo not found': 1}

## MCP-only repos excluded: 55
- n8n-io/n8n *214505* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31221* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13792* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11321* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'claude-code'] - Agent skill that turns natural language, code, Terraform/K8s, SQL, OpenAPI, Asyn
- mcp-use/mcp-use *11079* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *8972* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *7108* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/
- jordan-gibbs/hyperresearch *5351* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *5092* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- stickerdaniel/linkedin-mcp-server *4524* ['linkedin', 'linkedin-scraper', 'mcp', 'mcp-server', 'linkedin-mcp'] - Open-source MCP server for LinkedIn. Give any MCP-compatible AI agent access to 
- duty1g/x64dbg-mcp-server *3000* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2227* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1628* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- study8677/repobrain *1370* ['claude-code', 'codex-cli', 'developer-tools', 'mcp-server', 'windsurf'] - Local code context for AI coding agents. Trace HTTP, gRPC and event dependencies
- VikashLoomba/copilot-mcp *506* ['copilot', 'copilot-chat', 'mcp-server', 'modelcontextprotocol', 'vscode-extension'] - A VSCode extension that lets you find and install Agent Skills and MCP Apps to u

## Degradation
- registry complete: True (971 pages, 97081 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 7; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 971, "fetched": 97081, "kept": 95626, "dropped": 1455, "bad": 0, "complete": true, "excluded_remote_only": 37856, "excluded_low_signal": 33112, "fallback_merged": 0, "records": 1636, "attached_existing": 175, "new_repo": 1461, "remote_only": 0, "tiers": {"official": 28, "listed": 21, "verified": 1138, "new": 205, "watch": 244}}

## Top 20 by trend_7d
- wrong-nebula/sculta +13864 (78.44%) ['star-spike', 'product-stars']
- heygen-com/hyperframes +11287 (11.46%) []
- BitterSecurity/Decepticon +8665 (80.82%) ['star-spike', 'product-stars']
- morluto/rea +7219 (1.46%) []
- DietrichGebert/ponytail +6921 (3.32%) []
- mattpocock/skills +6558 (1.9%) []
- mksglu/context-mode +6253 (17.39%) []
- hindsightai/hindsight +4754 (6.81%) ['product-stars']
- tt-a1i/archify +4381 (4.07%) []
- cloudflare/security-audit-skill +4335 (5.14%) []
- obra/superpowers +3844 (1.14%) []
- affaan-m/ECC +3469 (1.08%) []
- koala73/worldmonitor +3031 (3.28%) ['product-stars']
- shanraisshan/claude-code-best-practice +2951 (4.23%) []
- cursor/plugins +2885 (12.46%) []
- nextlevelbuilder/ui-ux-pro-max-skill +2797 (1.72%) []
- pbakaus/impeccable +2742 (2.19%) []
- blader/humanizer +2631 (3.32%) []
- lemomo-ai/lemo-opuscar +2629 (9.37%) []
- Graphify-Labs/graphify +2621 (1.64%) []

## Code search vs topic search
- repos found by code search: 159
- also in topic search: 10
- code-only: 139; tiers: {'verified': 69, 'watch': 51, 'new': 19}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *209153*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *159546*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *50127*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *41945*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38397*  items=1 - 
- anthropics/claude-code-action [collection] *10366*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10274*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7396*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5015*  items=1 - 
- anthropics/commerce-agents [marketplace] *3604*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *701*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *685*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *481*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *294*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *214*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
- anthropics/claude-tag-plugins [marketplace] *86*  items=1 - Plugins that connect Claude Tag to common SaaS services, plus charting and confi
- anthropics/claude-plugins-official [plugin] *None*  items=1 - Development kit for working with the Claude Agent SDK
- anthropics/claude-plugins-official [plugin] *None*  items=1 - Help Claude Code champions run hackathons and office hours, find patterns worth 
- anthropics/claude-plugins-official [plugin] *None*  items=1 - C/C++ language server (clangd) for code intelligence
- anthropics/claude-plugins-official [plugin] *None*  items=1 - Analyze codebases and recommend tailored Claude Code automations such as hooks, 
- anthropics/claude-plugins-official [plugin] *None*  items=1 - Tools to maintain and improve CLAUDE.md files - audit quality, capture session l
- anthropics/claude-plugins-official [plugin] *None*  items=1 - Find and fix vulnerabilities before attackers exploit them. A team of agents map
- anthropics/claude-plugins-official [plugin] *None*  items=1 - Guided modernization for any legacy codebase: start with /modernize, get an asse
- anthropics/claude-plugins-official [plugin] *None*  items=1 - Automated code review for pull requests using multiple specialized agents with c
- anthropics/claude-plugins-official [plugin] *None*  items=1 - Agent that simplifies and refines code for clarity, consistency, and maintainabi
- anthropics/claude-plugins-official [plugin] *None*  items=1 - Commands for git commit workflows including commit, push, and PR creation
- anthropics/claude-plugins-official [plugin] *None*  items=1 - C# language server for code intelligence
- anthropics/claude-plugins-official [plugin] *None*  items=1 - Onboard a Code-with-Claude Makers Cardputer with one /maker-setup command — clon
- anthropics/claude-plugins-official [plugin] *None*  items=1 - Adds educational insights about implementation choices and codebase patterns (mi
- anthropics/claude-plugins-official [plugin] *None*  items=1 - Comprehensive feature development workflow with specialized agents for codebase 

## Top 30 by stars: official
- mattpocock/skills [plugin] *351122*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *339927*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *109746*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *63886*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *31072* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20316* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11528*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10642*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6368* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5346*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4494*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4421*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3843*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3730*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3265*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2643*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2185*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2140*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2054*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- forcedotcom/sf-skills [plugin] *1765*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- microsoft/azure-skills [plugin] *1718*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1220*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1171*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *967*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *750*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *672*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *634*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *624*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *598*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *584*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *215558*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- pbakaus/impeccable [plugin] *127851*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- JuliusBrussee/caveman [plugin,skill] *127325*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,skill] *123263*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- KnowifyLab/Understand-Anything [plugin,skill] *96865*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin] *85441*  items=1 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70655* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *66942*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *42212*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37616*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *36152*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31392*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29407*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28572*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19528*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12739*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11811*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9471*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5903* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5084* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4588*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- giancarloerra/SocratiCode [plugin,mcp-server] *3403*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- fabio-rovai/open-ontologies [plugin] *3251*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- Chachamaru127/claude-code-harness [plugin,agent] *3247*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- AgriciDaniel/claude-blog [plugin] *3146*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- AminForou/mcp-gsc [plugin] *2433*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- nizos/tdd-guard [plugin,collection] *2410*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- kenryu42/cc-safety-net [plugin,collection] *2254*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2096*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1984*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *503152*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *324439*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *221484* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *165065*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *162215*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- garrytan/gstack [agent] *144702*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- vercel/next.js [marketplace] *144078* ['product-stars'] items=1 - The React Framework
- Leonxlnx/taste-skill [marketplace] *130531*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- debpalash/VoiceStudio [skill] *129566* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- addyosmani/agent-skills [marketplace] *125516*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *123798*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- paperclipai/paperclip [skill,mcp-server] *122747*  items=2 - The open-source app everyone uses to manage agents at work
- nexu-io/open-design [marketplace] *112641*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- tt-a1i/archify [skill,collection] *111950*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- D4Vinci/Scrapling [mcp-server] *109789*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *107678*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99503* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- koala73/worldmonitor [skill,mcp-server] *95468* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- cheaper-inference/OmniRoute [skill] *94731*  items=1 - ~11.8B free tokens a month. 516 providers, 78 with free access. 304 free models.
- storybookjs/storybook [marketplace] *91989* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- OpenMontageInc/OpenMontage [skill] *89358* ['product-stars'] items=1 - Create and edit videos with AI agents. OpenMontage is an open-source video produ
- career-ops-hq/career-ops [plugin,skill] *89240*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- cloudflare/security-audit-skill [skill] *88624*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *85378* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- ruvnet/ruflo [marketplace,mcp-server] *84632*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- rohitg00/ai-engineering-from-scratch [skill] *83506* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- cathrynlavery/diagram-design [collection] *82748*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty
- headroomlabs-ai/headroom [marketplace] *82243*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- netdata/netdata [mcp-server] *81947*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano
- blader/humanizer [marketplace] *81917*  items=1 - Agent skill that removes signs of AI-generated writing from text

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188591*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *180247* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *92981*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *85366* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- code-yeongyu/oh-my-openagent [skill] *71574* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [plugin] *61060*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *56968* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51890*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *50990*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49214* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46934* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41620*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- openai/codex-plugin-cc [marketplace] *36008*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- zarazhangrui/frontend-slides [marketplace] *34694*  items=1 - Create beautiful slides on the web using a coding agent's frontend skills
- hypit-ai/hypit [skill] *33183* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32341*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *30444*  items=1 - Skills Catalog for Codex
- eyaltoledano/claude-task-master [marketplace] *28632*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- vercel/ai [skill] *28630* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- getpaseo/paseo [skill] *28350*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- CapSoftware/Cap [mcp-server] *26749*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and 
- clockworklabs/SpacetimeDB [marketplace] *25618* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25307* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24813*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- HKUDS/AI-Trader [skill] *23643* ['product-stars'] items=1 - "AI-Trader: 100% Fully-Automated Agent-Native Trading"
- longbridge/gpui-kit [marketplace] *23356* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- screenpipe/screenpipe [mcp-server] *22803*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- greensock/gsap-skills [marketplace] *20093*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl
- tanweai/pua [marketplace] *20011* ['product-stars'] items=1 - 你是一个曾经被寄予厚望的 P8 级工程师。Anthropic 当初给你定级的时候，对你的期望是很高的。 一个agent使用的高能动性的skill。 Your A
- windmill-labs/windmill [mcp-server] *19146*  items=1 - Run Windmill scripts and flows and manage jobs, schedules, resources and variabl

## Random sample of 20 watch repos (of 556)
- jumodada/Drissionpage-MCP-Server [mcp-server] *435*  items=1 - Local browser automation for MCP clients powered by DrissionPage. reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- marckohlbrugge/sessy [mcp-server] *946*  items=1 - Read-only Amazon SES observability: search events, inspect bounces, pull deliver reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- js713-lab/sonic-match-mcp [mcp-server] *153*  items=1 - Analyze video mood and pace, then recommend license-safe BGM with a mix spec. reasons=['no corroborating signal'] src=['mcp-registry']
- sfrangulov/minirag-mcp [mcp-server] *58*  items=1 - Local-first RAG MCP server: hybrid search over a folder of your own documents reasons=['no corroborating signal'] src=['mcp-registry']
- Ylsssq926/relic.skill [skill] *70*  items=1 - 万物皆可 Relic — 给灵魂开个 GitHub | Universal Digital Immortality Engine 🧬 reasons=['no corroborating signal'] src=['topic']
- DigitalArchivst/Open-Genealogy [skill] *107*  items=1 - Genealogical Research Assistant and AI tools for family historians. Compare reco reasons=['fails: license (NOASSERTION)'] src=['topic']
- srmorete/mobile-device-mcp [mcp-server] *59*  items=1 - Control iOS and Android devices with multi-device and seamless Native/WebView su reasons=['fails: pushed<=90d (137)'] src=['mcp-registry']
- modelcontextprotocol/servers [mcp-server] *92981*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Waybox-AI/roadtrip-skill [marketplace] *97*  items=1 - An AI agent skill that turns "start + days" into a road trip you can actually dr reasons=['fails: pushed<=90d (99)'] src=['topic']
- companyjupiter/quarkify [plugin] *94*  items=1 - Divide mercilessly into hierarchical planes, and the truth will be visible. That reasons=['fails: pushed<=90d (113)'] src=['code']
- jgravelle/jdatamunch-mcp [mcp-server] *84*  items=1 - Tabular data retrieval. Index CSV/Excel, query rows, aggregate. 99%+ savings vs  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Jakubantalik/transitions.dev [skill] *6939*  items=1 - UI motion agent, a library of 43+ crafted transitions, a skill that fits your wo reasons=['fails: license (NOASSERTION)'] src=['topic']
- Optim-Agent/optim-agent [marketplace] *769*  items=1 - LLM agents as your hyperparameter optimizer. reasons=['fails: pushed<=90d (125)'] src=['topic']
- nwiizo/oi-owarasero [plugin] *127*  items=1 - 止まった場面を責めずに振り返り、見えていなかった前提と次の一歩を見つけるClaude Code / Codex向け対話型Agent Skill reasons=['no corroborating signal'] src=['code']
- 2anki/2anki.net [mcp-server] *329*  items=1 - Turn text, files, URLs, or photos into Anki flashcard decks from your AI assista reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Ar9av/PaperOrchestra [skill] *846*  items=1 - An automated AI research-paper writer based off Google's PaperOrchestra paper's  reasons=['fails: license (NOASSERTION)'] src=['topic']
- SystemCraftsman/strimzi-kafka-cli [mcp-server] *93*  items=1 - Manage Apache Kafka on Kubernetes via Strimzi. Clusters, topics, users, connecto reasons=['fails: pushed<=90d (126)'] src=['mcp-registry']
- gokuscraper/free-oracle-arm-skill [skill] *102*  items=1 - AI agent skill for auto-grabbing Oracle Cloud Free Tier ARM instances. AI引导你自动抢甲 reasons=['fails: pushed<=90d (145)'] src=['topic']
- ferdinandobons/brand-docs [plugin] *317*  items=1 - BrandDocs is a set of agent skills that learn your existing Word, PowerPoint and reasons=['fails: pushed<=90d (160)'] src=['topic']
- windmill-labs/windmill [mcp-server] *19146*  items=1 - Run Windmill scripts and flows and manage jobs, schedules, resources and variabl reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 11: no data None

## Rate limit
- REST calls this run (uncached): {"core": 131, "search": 131}; last seen: {"core": {"remaining": "4871", "limit": "5000"}, "search": {"remaining": "12", "limit": "30"}}
- GraphQL: 187 calls, cost 76, remaining 4930/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 5166; enriched this run: 47448