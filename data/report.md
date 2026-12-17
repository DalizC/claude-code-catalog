# Catalog report 2026-12-17
Mode: **token**; run time 2299s
Repos (deduped): 3677; flat entries before dedup: 30388

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 19521
- watch/mcp-server: 3113
- listed/plugin: 2272
- verified/mcp-server: 1549
- verified/skill: 511
- watch/skill: 475
- watch/marketplace: 446
- verified/marketplace: 392
- official/plugin: 374
- watch/plugin: 287
- watch/agent: 254
- verified/collection: 192
- new/skill: 184
- new/marketplace: 173
- verified/plugin: 161
- new/plugin: 161
- anthropic/plugin: 150
- verified/agent: 56
- new/agent: 39
- anthropic/marketplace: 14
- watch/collection: 5
- anthropic/collection: 4
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2115
- watch: 558
- new: 441
- official: 254
- listed: 161
- anthropic: 148

## Type AFTER dedup (items)
- mcp-server: 2148
- plugin: 1197
- skill: 824
- marketplace: 568
- collection: 122
- agent: 57

## Primary type AFTER dedup (repos)
- mcp-server: 1449
- plugin: 820
- skill: 762
- marketplace: 514
- collection: 88
- agent: 44

## Repos by discovery source family
- mcp-registry: 1620
- topic: 1444
- anthropic: 458
- anthropic-org: 188
- code: 165
- curated: 156
- marketplace-expansion: 34

## Flags (all tiers)
- product-stars: 257
- star-spike: 11
- star-anomaly: 1

## star-anomaly by tier
- new: 1

## Metadata gaps
- repos without metadata: 155
- reasons: {'unfetched': 154, 'repo not found': 1}

## MCP-only repos excluded: 54
- n8n-io/n8n *214399* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31208* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13770* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11310* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'claude-code'] - Agent skill that turns natural language, code, Terraform/K8s, SQL, OpenAPI, Asyn
- mcp-use/mcp-use *11081* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *8942* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *7080* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/
- jordan-gibbs/hyperresearch *5347* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *5041* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- stickerdaniel/linkedin-mcp-server *4513* ['linkedin', 'linkedin-scraper', 'mcp', 'mcp-server', 'linkedin-mcp'] - Open-source MCP server for LinkedIn. Give any MCP-compatible AI agent access to 
- duty1g/x64dbg-mcp-server *2998* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2227* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1621* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- study8677/repobrain *1366* ['claude-code', 'codex-cli', 'developer-tools', 'mcp-server', 'windsurf'] - Local code context for AI coding agents. Trace HTTP, gRPC and event dependencies
- VikashLoomba/copilot-mcp *506* ['copilot', 'copilot-chat', 'mcp-server', 'modelcontextprotocol', 'vscode-extension'] - A VSCode extension that lets you find and install Agent Skills and MCP Apps to u

## Degradation
- registry complete: True (958 pages, 95754 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 4; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 958, "fetched": 95754, "kept": 94313, "dropped": 1441, "bad": 0, "complete": true, "excluded_remote_only": 37151, "excluded_low_signal": 32979, "fallback_merged": 0, "records": 1620, "attached_existing": 176, "new_repo": 1444, "remote_only": 0, "tiers": {"official": 28, "listed": 21, "verified": 1133, "new": 197, "watch": 241}}

## Top 20 by trend_7d
- wrong-nebula/sculta +14065 (86.69%) ['star-spike', 'product-stars']
- heygen-com/hyperframes +10862 (11.08%) []
- BitterSecurity/Decepticon +8072 (79.53%) ['star-spike', 'product-stars']
- morluto/rea +7069 (1.43%) []
- DietrichGebert/ponytail +6853 (3.29%) []
- mksglu/context-mode +6345 (17.87%) []
- mattpocock/skills +6083 (1.77%) []
- hindsightai/hindsight +5474 (7.97%) ['product-stars']
- cloudflare/security-audit-skill +4565 (5.45%) []
- tt-a1i/archify +4531 (4.23%) []
- obra/superpowers +3690 (1.1%) []
- affaan-m/ECC +3629 (1.13%) []
- koala73/worldmonitor +3379 (3.68%) ['product-stars']
- cursor/plugins +2885 (12.63%) []
- nextlevelbuilder/ui-ux-pro-max-skill +2855 (1.76%) []
- lemomo-ai/lemo-opuscar +2816 (10.21%) []
- pbakaus/impeccable +2750 (2.21%) []
- Graphify-Labs/graphify +2662 (1.67%) []
- blader/humanizer +2649 (3.36%) []
- heydamir/unslop +2618 (9.23%) []

## Code search vs topic search
- repos found by code search: 165
- also in topic search: 11
- code-only: 144; tiers: {'verified': 71, 'watch': 53, 'new': 20}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *208811*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *159476*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *50050*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *41924*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38325*  items=1 - 
- anthropics/claude-code-action [collection] *10357*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10268*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7382*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5013*  items=1 - 
- anthropics/commerce-agents [marketplace] *3601*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *699*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *682*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *478*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *294*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *213*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
- anthropics/claude-tag-plugins [marketplace] *84*  items=1 - Plugins that connect Claude Tag to common SaaS services, plus charting and confi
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
- mattpocock/skills [plugin] *349900*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *339294*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *108926*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *63826*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *30978* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20295* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11517*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10632*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6365* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5343*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4480*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4413*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3837*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3692*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3261*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2639*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2181*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2138*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2049*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- forcedotcom/sf-skills [plugin] *1729* ['star-spike'] items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- microsoft/azure-skills [plugin] *1716*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1219*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1163*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *967*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *749*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *672*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *634*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *622*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *597*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *584*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *214874*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- pbakaus/impeccable [plugin] *127423*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- JuliusBrussee/caveman [plugin,skill] *127125*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,skill] *123165*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- KnowifyLab/Understand-Anything [plugin,marketplace,skill] *96706*  items=3 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin] *85159*  items=1 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70602* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *66780*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *41846*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37609*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *36068*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31362*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29403*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28526*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19516*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12729*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11790*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9468*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5903* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5083* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4584*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- giancarloerra/SocratiCode [plugin,mcp-server] *3403*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- fabio-rovai/open-ontologies [plugin] *3251*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- Chachamaru127/claude-code-harness [plugin,agent] *3247*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- AgriciDaniel/claude-blog [plugin] *3136*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- AminForou/mcp-gsc [plugin] *2427*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- nizos/tdd-guard [plugin,collection] *2408*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- kenryu42/cc-safety-net [plugin,collection] *2247*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2085*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1984*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *502043*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *324020*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *221168* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *164669*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *161852*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- garrytan/gstack [agent] *144462*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- vercel/next.js [marketplace] *144061* ['product-stars'] items=1 - The React Framework
- Leonxlnx/taste-skill [marketplace] *130060*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- debpalash/VoiceStudio [skill] *129154* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- addyosmani/agent-skills [marketplace] *125342*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *123709*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- paperclipai/paperclip [skill,mcp-server] *122483*  items=2 - The open-source app everyone uses to manage agents at work
- nexu-io/open-design [marketplace] *112519*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- tt-a1i/archify [skill,collection] *111561*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- D4Vinci/Scrapling [mcp-server] *109698*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *107596*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99499* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- koala73/worldmonitor [skill,mcp-server] *95267* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- cheaper-inference/OmniRoute [skill] *94535*  items=1 - ~11.8B free tokens a month. 516 providers, 78 with free access. 304 free models.
- storybookjs/storybook [marketplace] *91973* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- OpenMontageInc/OpenMontage [skill] *89097*  items=1 - World's first open-source, agentic video production system. 12 production pipeli
- career-ops-hq/career-ops [plugin,skill] *89042*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- cloudflare/security-audit-skill [skill] *88357*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *85135* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- ruvnet/ruflo [marketplace,mcp-server] *84532*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- rohitg00/ai-engineering-from-scratch [skill] *83424* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- cathrynlavery/diagram-design [collection] *82557*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty
- headroomlabs-ai/headroom [marketplace] *82192*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- netdata/netdata [mcp-server] *81936*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano
- ComposioHQ/awesome-claude-skills [skill] *81780*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188553*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *180175* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *92949*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *85311* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- code-yeongyu/oh-my-openagent [skill] *71554* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [plugin] *60977*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *56890* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51886*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *50977*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49189* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46935* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41600*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- openai/codex-plugin-cc [marketplace] *35990*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- zarazhangrui/frontend-slides [marketplace] *34637*  items=1 - Create beautiful slides on the web using a coding agent's frontend skills
- hypit-ai/hypit [skill] *33095* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32304*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *30391*  items=1 - Skills Catalog for Codex
- eyaltoledano/claude-task-master [marketplace] *28630*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- vercel/ai [skill] *28602* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- getpaseo/paseo [skill] *28270*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- clockworklabs/SpacetimeDB [marketplace] *25615* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25303* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24802*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- longbridge/gpui-kit [marketplace] *23146* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- screenpipe/screenpipe [mcp-server] *22793*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- greensock/gsap-skills [marketplace] *20048*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl
- tanweai/pua [marketplace] *20004* ['product-stars'] items=1 - 你是一个曾经被寄予厚望的 P8 级工程师。Anthropic 当初给你定级的时候，对你的期望是很高的。 一个agent使用的高能动性的skill。 Your A
- windmill-labs/windmill [mcp-server] *19129*  items=1 - Run Windmill scripts and flows and manage jobs, schedules, resources and variabl
- Canner/WrenAI [skill] *18571* ['product-stars'] items=1 - GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL throug
- architecture-decision-record/architecture-decision-record [skill] *17661* ['product-stars'] items=1 - Architecture decision record (ADR) examples for software planning, IT leadership

## Random sample of 20 watch repos (of 558)
- isdaniel/mcp_weather_server [mcp-server] *60*  items=1 - providing weather information, air quality data, and timezone utilities using th reasons=['fails: pushed<=90d (98)'] src=['mcp-registry']
- kvoltmer/Audionaut [mcp-server] *285*  items=1 - Edit Audionaut multitrack projects: cut, fade, analyse, export. Requires the Aud reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- hypequery/hypequery [mcp-server] *109*  items=1 - Governed ClickHouse analytics for agents: named datasets and metrics as tools, n reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- sathergate/sathergate-toolkit [mcp-server] *97*  items=7 - Cron jobs for Next.js. Serverless-native scheduling with retry support. reasons=['fails: pushed<=90d (97)', 'no corroborating signal'] src=['mcp-registry']
- Songzhi-lab/chinese-font-selector [skill] *86*  items=1 - 全网首个中文字体专业知识包：可商用中文字体库（授权三级分类）、场景×气质选字矩阵、中英混排与排版规则。让 AI 选中文设计字体不再甩给你一堆 Inter / C reasons=['fails: pushed<=90d (120)', 'no corroborating signal'] src=['topic']
- ara-mkr/Wonder-Pill [skill] *137*  items=1 - A Claude skill that turns brainstorming into an interactive mind map of inverted reasons=['fails: pushed<=90d (105)'] src=['topic']
- sethblack/black-seo-analyzer [mcp-server] *61*  items=1 - Technical SEO audits: check a page or crawl a whole site, locally or hosted. Com reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- maxanatsko/mcp-engine-public [mcp-server] *257*  items=1 - Power BI MCP server (Supports Windows and macOS) reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Agents365-ai/365-skills [marketplace] *115*  items=1 - Agent skills for daily use reasons=['fails: license (None)'] src=['topic']
- NVIDIA-AI-IOT/inference_builder [plugin] *85*  items=1 - A tool for generating python inference pipeline reasons=['fails: pushed<=90d (155)'] src=['code']
- getsentry/toolkit [mcp-server] *1001*  items=1 - MCP server for Sentry - error monitoring, issue tracking, and debugging for AI a reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- AIScientists-Dev/academic-humanizer [skill] *7691*  items=1 - Strip AI-writing tells from papers and grant proposals (NSF/NIH), while keeping  reasons=['fails: license (NOASSERTION)'] src=['topic']
- Jane-xiaoer/claude-skill-web-clone [skill] *1157*  items=1 - Methodology for faithfully cloning any website (static / React / WebGL) — withou reasons=['fails: pushed<=90d (169)'] src=['topic']
- aicoincom/coinos-skills [plugin] *60*  items=1 - AiCoin crypto toolkit for AI agents — 40+ tools for real-time prices, K-lines, A reasons=['fails: pushed<=90d (109)'] src=['code']
- zazencodes/random-number-mcp [mcp-server] *50*  items=1 - Essential random number generation utilities from the Python standard library reasons=['fails: pushed<=90d (151)'] src=['mcp-registry']
- aofp/yume [skill,agent] *155*  items=2 - Native desktop UI for Claude Code with orchestration, streaming, background agen reasons=['fails: license (NOASSERTION)'] src=['topic']
- RollingGo-AI/RollingGo-hotel-MCP-CN [mcp-server] *79*  items=1 - RollingGo Hotel Booking MCP Server (国内中文版) reasons=['no corroborating signal'] src=['mcp-registry']
- AgriciDaniel/claude-music [marketplace] *120*  items=1 - AI music production skill for Claude Code, powered by ACE-Step 1.5. Generate ful reasons=['fails: pushed<=90d (126)'] src=['topic']
- ferdinandobons/brand-docs [plugin] *317*  items=1 - BrandDocs is a set of agent skills that learn your existing Word, PowerPoint and reasons=['fails: pushed<=90d (159)'] src=['topic']
- tuannvm/mcp-trino [mcp-server] *128*  items=1 - MCP server for Trino distributed SQL query engine access reasons=['fails: pushed<=90d (169)'] src=['mcp-registry']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 8: no data None

## Rate limit
- REST calls this run (uncached): {"core": 138, "search": 43}; last seen: {"core": {"remaining": "4863", "limit": "5000"}, "search": {"remaining": "26", "limit": "30"}}
- GraphQL: 300 calls, cost 155, remaining 4928/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 5143; enriched this run: 45855