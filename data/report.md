# Catalog report 2026-12-23
Mode: **token**; run time 1788s
Repos (deduped): 3742; flat entries before dedup: 32538

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 21561
- watch/mcp-server: 3208
- listed/plugin: 2272
- verified/mcp-server: 1606
- verified/skill: 509
- watch/skill: 484
- watch/marketplace: 458
- verified/marketplace: 401
- official/plugin: 374
- watch/plugin: 283
- watch/agent: 216
- new/skill: 184
- verified/collection: 179
- new/marketplace: 176
- new/plugin: 163
- verified/plugin: 159
- anthropic/plugin: 151
- verified/agent: 51
- new/agent: 28
- anthropic/marketplace: 15
- anthropic/collection: 4
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2169
- watch: 552
- new: 457
- official: 254
- listed: 161
- anthropic: 149

## Type AFTER dedup (items)
- mcp-server: 2221
- plugin: 1189
- skill: 820
- marketplace: 580
- collection: 120
- agent: 53

## Primary type AFTER dedup (repos)
- mcp-server: 1513
- plugin: 815
- skill: 759
- marketplace: 530
- collection: 85
- agent: 40

## Repos by discovery source family
- mcp-registry: 1690
- topic: 1461
- anthropic: 458
- anthropic-org: 189
- curated: 154
- code: 148
- marketplace-expansion: 32

## Flags (all tiers)
- product-stars: 264
- star-spike: 16

## star-anomaly by tier
- none: 0

## Metadata gaps
- repos without metadata: 157
- reasons: {'unfetched': 155, 'repo not found': 2}

## MCP-only repos excluded: 55
- n8n-io/n8n *215016* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31293* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13840* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11446* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'flowchart'] - Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI
- mcp-use/mcp-use *11095* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *9148* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *7200* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/
- darkzOGx/youtube-automation-agent *5786* ['ai-agents', 'content-automation', 'content-creation', 'nodejs', 'video-generation'] - 🎬 Open-source, self-hosted AI agent that runs a YouTube channel end to end: rese
- jordan-gibbs/hyperresearch *5452* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *5251* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- duty1g/x64dbg-mcp-server *3035* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2227* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1681* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- chen9965/shift *1408* ['agent-harness', 'ai-agents', 'claude-code', 'codex', 'coding-agent'] - Open-source coding agent harness. Run competing patches in parallel, design test
- VikashLoomba/copilot-mcp *507* ['copilot', 'copilot-chat', 'mcp-server', 'modelcontextprotocol', 'vscode-extension'] - A VSCode extension that lets you find and install Agent Skills and MCP Apps to u

## Degradation
- registry complete: True (1032 pages, 103137 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 7; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 1032, "fetched": 103137, "kept": 101563, "dropped": 1574, "bad": 0, "complete": true, "excluded_remote_only": 40883, "excluded_low_signal": 34305, "fallback_merged": 0, "records": 1690, "attached_existing": 183, "new_repo": 1507, "remote_only": 0, "tiers": {"official": 28, "listed": 21, "verified": 1184, "new": 216, "watch": 241}}

## Top 20 by trend_7d
- Leonxlnx/cinetic +8814 (463.89%) ['star-spike']
- wrong-nebula/sculta +7589 (26.45%) ['star-spike', 'product-stars']
- morluto/rea +7284 (1.45%) []
- mattpocock/skills +7059 (2.03%) []
- BitterSecurity/Decepticon +6215 (37.57%) ['star-spike', 'product-stars']
- debpalash/VoiceStudio +5710 (4.44%) ['product-stars']
- heygen-com/hyperframes +5193 (4.85%) []
- shanraisshan/claude-code-best-practice +4689 (6.65%) []
- DietrichGebert/ponytail +4349 (2.03%) []
- obra/superpowers +3806 (1.12%) []
- doorlessai/explainer-video +3514 (177.74%) ['star-spike']
- affaan-m/ECC +3419 (1.06%) []
- nextlevelbuilder/ui-ux-pro-max-skill +3368 (2.05%) []
- fastrepl/anarlog +3200 (31.43%) ['star-spike', 'product-stars']
- pbakaus/impeccable +2814 (2.22%) []
- Leonxlnx/taste-skill +2814 (2.17%) []
- sickn33/agentic-awesome-skills +2736 (5.31%) []
- Graphify-Labs/graphify +2647 (1.64%) []
- mksglu/context-mode +2637 (6.38%) []
- kalil0321/reverse-api-engineer +2539 (45.29%) ['star-spike']

## Code search vs topic search
- repos found by code search: 148
- also in topic search: 8
- code-only: 131; tiers: {'anthropic': 1, 'verified': 65, 'watch': 48, 'new': 17}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *211019*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *160167*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *50453*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *42173*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38553*  items=1 - 
- anthropics/claude-code-action [collection] *10409*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10302*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7440*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5020*  items=1 - 
- anthropics/commerce-agents [marketplace] *3621*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *708*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *697*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *493*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *295*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *224*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
- anthropics/claude-tag-plugins [marketplace] *88*  items=1 - Plugins that connect Claude Tag to common SaaS services, plus charting and confi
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
- mattpocock/skills [plugin] *355615*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *342485*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *112354*  items=4 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *64103*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *31425* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20425* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11553*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10679*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6375* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5363*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4594*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4442*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3860*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3763*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3279*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2652*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2222*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2156*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2064*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- forcedotcom/sf-skills [plugin] *1792*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- microsoft/azure-skills [plugin] *1728*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1223*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1191*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *971*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *761*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *677*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *634*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *631*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *607*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *588*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *218435*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- pbakaus/impeccable [plugin] *129832*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- JuliusBrussee/caveman [plugin,skill] *128314*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,skill] *123887*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- KnowifyLab/Understand-Anything [plugin,skill] *97419*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin,skill] *86887*  items=3 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70857* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *67884*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *43984*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37670*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *36633*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31558*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29434*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28750*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19569*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12772*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11882*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9482*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5908* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5086* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4604*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- fabio-rovai/open-ontologies [plugin] *3549*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- giancarloerra/SocratiCode [plugin,mcp-server] *3401*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,agent] *3251*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- AgriciDaniel/claude-blog [plugin] *3191*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- AminForou/mcp-gsc [plugin] *2475*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- nizos/tdd-guard [plugin,collection] *2411*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- kenryu42/cc-safety-net [plugin,collection] *2279*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2133*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1986*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *508117*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *327013*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *223198* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *167591*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *164105*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- garrytan/gstack [agent] *145460*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- vercel/next.js [marketplace] *144144* ['product-stars'] items=1 - The React Framework
- debpalash/VoiceStudio [skill] *134291* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- Leonxlnx/taste-skill [marketplace] *132555*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- addyosmani/agent-skills [marketplace] *126324*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *124149*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- paperclipai/paperclip [skill,mcp-server] *123802*  items=2 - The open-source app everyone uses to manage agents at work
- tt-a1i/archify [skill,collection] *113468*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- nexu-io/open-design [marketplace] *113154*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *110300*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *109815*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99551* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- koala73/worldmonitor [skill,mcp-server] *96054* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- cheaper-inference/OmniRoute [skill] *95757*  items=1 - ~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models.
- storybookjs/storybook [marketplace] *92072* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- OpenMontageInc/OpenMontage [skill] *90505* ['product-stars'] items=1 - Create and edit videos with AI agents. OpenMontage is an open-source video produ
- career-ops-hq/career-ops [plugin,skill] *90140*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- cloudflare/security-audit-skill [skill] *89701*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *86356* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- ruvnet/ruflo [marketplace,mcp-server] *84988*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- rohitg00/ai-engineering-from-scratch [skill] *83924* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- blader/humanizer [marketplace] *83659*  items=1 - Agent skill that removes signs of AI-generated writing from text
- cathrynlavery/diagram-design [collection] *83656*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty
- headroomlabs-ai/headroom [marketplace] *82485*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- netdata/netdata [mcp-server] *82021*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188682*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *180601* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *93102*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *85587* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- ComposioHQ/awesome-claude-skills [skill] *82097*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- code-yeongyu/oh-my-openagent [skill] *71629* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *61534*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *57222* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51942*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *51092*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49285* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46932* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41736*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- Yeachan-Heo/oh-my-claudecode [marketplace] *41413*  items=1 - Teams-first Multi-agent orchestration for Claude Code
- openai/codex-plugin-cc [marketplace] *36128*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- hypit-ai/hypit [skill] *33436* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32465*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *30719*  items=1 - Skills Catalog for Codex
- vercel/ai [skill] *28701* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- getpaseo/paseo [skill] *28681*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- eyaltoledano/claude-task-master [marketplace] *28647*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- CapSoftware/Cap [mcp-server] *27004*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and 
- clockworklabs/SpacetimeDB [marketplace] *25621* ['product-stars'] items=1 - Development at the speed of light
- op7418/Humanizer-zh [skill] *25435*  items=1 - Humanizer 的汉化版本，Claude Code Skills，旨在消除文本中 AI 生成的痕迹。
- nocobase/nocobase [skill] *25346* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24860*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- longbridge/gpui-kit [marketplace] *23756* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- HKUDS/AI-Trader [skill] *23705* ['product-stars'] items=1 - "AI-Trader: 100% Fully-Automated Agent-Native Trading"
- screenpipe/screenpipe [mcp-server] *22841*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- greensock/gsap-skills [marketplace] *20337*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl

## Random sample of 20 watch repos (of 552)
- kvoltmer/Audionaut [mcp-server] *288*  items=1 - Edit Audionaut multitrack projects: cut, fade, analyse, export. Requires the Aud reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- mcpware/instagram-mcp [mcp-server] *112*  items=1 - Instagram MCP — 23 tools for Instagram Graph API: posts, DMs, stories, reels, an reasons=['fails: pushed<=90d (101)'] src=['mcp-registry']
- kushneryk/join.cloud [mcp-server] *64*  items=1 - Collaboration rooms for AI agents. Real-time messaging + standard git. reasons=['fails: pushed<=90d (160)', 'no corroborating signal'] src=['mcp-registry']
- stefanoamorelli/fred-mcp-server [mcp-server] *136*  items=1 - Federal Reserve Economic Data (FRED) MCP Server - Access all 800,000+ economic t reasons=['fails: pushed<=90d (122)'] src=['mcp-registry']
- thevseprod/humanizer-ru [marketplace] *60*  items=1 - Очеловечить текст нейросети: убирает длинное тире, канцелярит и штампы ChatGPT,  reasons=['no corroborating signal'] src=['topic']
- dillydog580/animate-roblox-characters [skill] *94*  items=1 - AI-driven Roblox R6/R15 animation skill for Codex and Claude, using authentic Bl reasons=['fails: pushed<=90d (161)'] src=['topic']
- tarunlnmiit/autopilot-jobhunt [mcp-server] *220*  items=1 - Agentic job hunt: scan careers pages, score against your resume, draft applicati reasons=['fails: pushed<=90d (94)'] src=['mcp-registry']
- nicktcode/swissgroceries-mcp [mcp-server] *55*  items=1 - Swiss grocery search, promotions, and shopping plans across Migros, Coop, Aldi,  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Songzhi-lab/chinese-font-selector [skill] *86*  items=1 - 全网首个中文字体专业知识包：可商用中文字体库（授权三级分类）、场景×气质选字矩阵、中英混排与排版规则。让 AI 选中文设计字体不再甩给你一堆 Inter / C reasons=['fails: pushed<=90d (126)', 'no corroborating signal'] src=['topic']
- denoland/skills [plugin] *103*  items=1 - Deno skills for AI coding assistants. Covers using Deno as a package manager and reasons=['fails: pushed<=90d (146)'] src=['code']
- js713-lab/sonic-match-mcp [mcp-server] *153*  items=1 - Analyze video mood and pace, then recommend license-safe BGM with a mix spec. reasons=['no corroborating signal'] src=['mcp-registry']
- Jakubantalik/transitions.dev [skill] *7584*  items=1 - UI motion agent, a library of 43+ crafted transitions, a skill that fits your wo reasons=['fails: license (NOASSERTION)'] src=['topic']
- HuangYuChuh/ComfyUI_Skills_OpenClaw [skill] *427*  items=1 - Agent-friendly ComfyUI workflow skills for OpenClaw, Hermes Agent, Codex, and Cl reasons=['fails: pushed<=90d (118)'] src=['topic']
- wentong2022-arch/flowforge-skill [plugin] *142*  items=1 - Generate professional draw.io diagrams from natural language — a Claude Code ski reasons=['fails: pushed<=90d (171)'] src=['code']
- CapSoftware/Cap [mcp-server] *27004*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Ar9av/PaperOrchestra [skill] *852*  items=1 - An automated AI research-paper writer based off Google's PaperOrchestra paper's  reasons=['fails: license (NOASSERTION)'] src=['topic']
- a4webdev/tiacommander-mcp [mcp-server] *86*  items=1 - Siemens TIA Portal MCP server — AI-assisted PLC programming. 19 tools, 230 actio reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- levi-qiao/longgraph-skill [marketplace] *79*  items=1 - Long-horizon agent skill for Claude Code / Cursor / Codex / Grok Build — multi-t reasons=['fails: pushed<=90d (91)'] src=['topic']
- kerlos/pordee [plugin] *332*  items=1 - ตอบสั้นๆ ก็เข้าใจแบบพอดีๆ reasons=['fails: pushed<=90d (166)'] src=['topic']
- sololabstr/uisight [mcp-server] *133*  items=1 - Your AI sees the screen but can't measure it — measured web UI findings, shared  reasons=['fails: pushed<=90d (98)'] src=['mcp-registry']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 5: no data None

## Rate limit
- REST calls this run (uncached): {"core": 70, "search": 43}; last seen: {"core": {"remaining": "4932", "limit": "5000"}, "search": {"remaining": "28", "limit": "30"}}
- GraphQL: 188 calls, cost 101, remaining 4799/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 5309; enriched this run: 49159