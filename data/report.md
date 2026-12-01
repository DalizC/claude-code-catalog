# Catalog report 2026-12-01
Mode: **token**; run time 2076s
Repos (deduped): 3475; flat entries before dedup: 27868

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 17485
- watch/mcp-server: 2812
- listed/plugin: 2280
- verified/mcp-server: 1434
- verified/skill: 498
- watch/skill: 468
- watch/marketplace: 425
- verified/marketplace: 376
- official/plugin: 374
- watch/plugin: 278
- watch/agent: 250
- verified/collection: 194
- verified/plugin: 180
- new/skill: 169
- new/marketplace: 169
- anthropic/plugin: 150
- new/plugin: 148
- verified/agent: 59
- new/agent: 41
- anthropic/marketplace: 15
- anthropic/collection: 4
- watch/collection: 3
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2007
- watch: 525
- new: 375
- official: 255
- listed: 165
- anthropic: 148

## Type AFTER dedup (items)
- mcp-server: 1948
- plugin: 1213
- skill: 798
- marketplace: 541
- collection: 122
- agent: 61

## Primary type AFTER dedup (repos)
- mcp-server: 1284
- plugin: 833
- skill: 742
- marketplace: 481
- collection: 87
- agent: 48

## Repos by discovery source family
- mcp-registry: 1451
- topic: 1381
- anthropic: 463
- code: 195
- anthropic-org: 188
- curated: 150
- marketplace-expansion: 37

## Flags (all tiers)
- product-stars: 244
- star-spike: 12
- star-anomaly: 3

## star-anomaly by tier
- new: 3

## Metadata gaps
- repos without metadata: 154
- reasons: {'unfetched': 154}

## MCP-only repos excluded: 55
- n8n-io/n8n *212654* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31009* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- rocketride-org/rocketride-server *19947* ['cpp', 'mcp', 'vscode-extension', 'agent-framework', 'agent-harness'] - RocketRide is an open source AI meta-harness with the only enterprise-grade runt
- mrexodia/ida-pro-mcp *13651* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11067* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'claude-code'] - Agent skill that turns natural language, code, Terraform/K8s, SQL, OpenAPI, Asyn
- mcp-use/mcp-use *11035* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *7378* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- Marker-Inc-Korea/AutoRAG *6197* ['document-parser', 'embeddings', 'llm', 'open-source', 'rag'] - Your Personal Librarian Agent. Ask anything on your computer, organize files, re
- jordan-gibbs/hyperresearch *5197* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- stickerdaniel/linkedin-mcp-server *4355* ['linkedin', 'linkedin-scraper', 'mcp', 'mcp-server', 'linkedin-mcp'] - Open-source MCP server for LinkedIn. Give Claude and any MCP-compatible AI agent
- taylorwilsdon/google_workspace_mcp *3605* ['ai', 'gmail', 'google-calendar', 'google-workspace', 'llm'] - Control Gmail, Google Calendar, Docs, Sheets, Slides, Chat, Forms, Tasks, Search
- duty1g/x64dbg-mcp-server *2930* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2212* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- study8677/repobrain *1362* ['claude-code', 'codex-cli', 'developer-tools', 'mcp-server', 'windsurf'] - 🧠 RepoBrain (formerly Antigravity) — Give your repo a brain. ChatGPT for your co
- dansugc/reverse-engineer-marketing *1256* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia

## Degradation
- registry complete: True (791 pages, 79066 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 17; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 791, "fetched": 79066, "kept": 77887, "dropped": 1179, "bad": 0, "complete": true, "excluded_remote_only": 29229, "excluded_low_signal": 26927, "fallback_merged": 0, "records": 1451, "attached_existing": 173, "new_repo": 1278, "remote_only": 0, "tiers": {"official": 28, "listed": 20, "verified": 1036, "new": 153, "watch": 214}}

## Top 20 by trend_7d
- elementalsouls/Claude-BugHunter +10411 (51.84%) ['star-spike']
- morluto/rea +9195 (1.93%) []
- firecrawl/firecrawl +5816 (2.79%) ['product-stars']
- obra/superpowers +5751 (1.77%) []
- cathrynlavery/diagram-design +5277 (7.42%) []
- HKUDS/CLI-Anything +5065 (7.93%) ['product-stars']
- zhouxiaoka/autoclip +4983 (34.01%) ['star-spike']
- mattpocock/skills +4979 (1.5%) []
- mvanhorn/last30days-skill +4792 (6.51%) []
- DietrichGebert/ponytail +4791 (2.42%) []
- heygen-com/hyperframes +4461 (5.01%) []
- affaan-m/ECC +4142 (1.34%) []
- pbakaus/impeccable +3990 (3.45%) []
- debpalash/VoiceStudio +3722 (3.17%) ['product-stars']
- Nutlope/hallmark +3583 (5.95%) []
- NVIDIA/auto-ontology +3582 (24.37%) ['product-stars']
- heydamir/unslop +3481 (16.63%) []
- erkamyaman/rust-anything +3343 (37.86%) ['star-spike']
- anthropics/skills +3331 (1.67%) []
- XinaTian/MROffice +3133 (102.72%) ['star-spike']

## Code search vs topic search
- repos found by code search: 195
- also in topic search: 8
- code-only: 172; tiers: {'anthropic': 1, 'verified': 89, 'watch': 54, 'new': 28}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *202897*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *157663*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *48818*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *41605*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *37435*  items=1 - 
- anthropics/claude-code-action [collection] *10146*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10139*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7227*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *4976*  items=1 - 
- anthropics/commerce-agents [marketplace] *3548*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/life-sciences [marketplace] *664*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/k12-teacher-skills [marketplace] *660*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/healthcare [marketplace] *467*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *283*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *184*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
- anthropics/claude-tag-plugins [marketplace] *80*  items=1 - Plugins that connect Claude Tag to common SaaS services, plus charting and confi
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
- mattpocock/skills [plugin] *336537*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *331007*  items=4 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *93536*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *60004*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *28136* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *19766* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11438*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10483*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6350* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5285*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- expo/skills [plugin] *4267*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- NVIDIA/skills [plugin] *4245*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- aws/agent-toolkit-for-aws [plugin] *3660*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3548*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3177*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2246*  items=4 - Figma design platform integration. Access design files, extract component inform
- stripe/ai [plugin,mcp-server] *2103*  items=3 - Stripe development plugin for Claude
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2048*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- MicrosoftDocs/mcp [plugin,mcp-server] *2025*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- microsoft/azure-skills [plugin] *1684*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1201*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- forcedotcom/sf-skills [plugin,skill] *1200*  items=2 - Build Salesforce apps and agents using these core building blocks: metadata, Ape
- superdesigndev/superdesign-skill [plugin,skill] *1104*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *955*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *692*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *659*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *624*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *600*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- ClickHouse/agent-skills [plugin] *581*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat
- TheQtCompanyRnD/agent-skills [plugin] *578*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *202408*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- JuliusBrussee/caveman [plugin,skill] *124045*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,skill] *120964*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- pbakaus/impeccable [plugin] *119743*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- Egonex-AI/Understand-Anything [plugin,skill] *95031*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin] *78373*  items=1 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *69804* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *63642*  items=3 - coreyhaines31
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37267*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- mksglu/context-mode [plugin] *34643*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- AgriciDaniel/claude-seo [plugin] *33678*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *30726*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29335*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *27878*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19314*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12563*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11362*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9419*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5874* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5073* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4522*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- giancarloerra/SocratiCode [plugin,mcp-server] *3390*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,marketplace,agent] *3232*  items=5 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- fabio-rovai/open-ontologies [plugin] *3168*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- AgriciDaniel/claude-blog [plugin] *2933*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- nizos/tdd-guard [plugin,collection] *2398*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- AminForou/mcp-gsc [plugin] *2317*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- kenryu42/cc-safety-net [plugin,collection] *2132*  items=3 - Block destructive git and filesystem commands before execution
- severity1/claude-code-prompt-improver [plugin] *1977*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p
- aklofas/kicad-happy [plugin] *1790*  items=1 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *485088*  items=2 - Reverse engineer anything with agents, from app behavior down to native binaries
- affaan-m/ECC [collection] *313827*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *213917* ['product-stars'] items=1 - Knowledge infrastructure to make your agents smarter. Search, scrape and access 
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *156491*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- vercel/next.js [marketplace] *143868* ['product-stars'] items=1 - The React Framework
- garrytan/gstack [agent] *143126*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- Leonxlnx/taste-skill [marketplace] *123736*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- browser-use/browser-use [mcp-server] *122444*  items=1 - Browser agents and stealth cloud browsers for AI: run web tasks, fill forms, ext
- addyosmani/agent-skills [marketplace] *121666*  items=1 - Production-grade engineering skills for AI coding agents.
- debpalash/VoiceStudio [skill] *121022* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- paperclipai/paperclip [skill,mcp-server] *118526*  items=2 - The open-source app everyone uses to manage agents at work
- nexu-io/open-design [marketplace] *110446*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *107327*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *105685*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- tt-a1i/archify [skill,collection] *101887*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- storybookjs/storybook [marketplace] *91812* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- cheaper-inference/OmniRoute [skill] *91519*  items=1 - Never stop coding. Free MIT AI gateway: one endpoint, 375 providers (150+ free),
- koala73/worldmonitor [skill,mcp-server] *91370* ['product-stars'] items=2 - Real-time global intelligence dashboard. AI-powered news aggregation, geopolitic
- career-ops-hq/career-ops [plugin] *85808*  items=1 - Open-source AI job search agent and job finder: scan job boards, score each job 
- OpenMontageInc/OpenMontage [skill] *84678*  items=1 - World's first open-source, agentic video production system. 12 production pipeli
- ruvnet/ruflo [marketplace,mcp-server] *82715*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- netdata/netdata [mcp-server] *81724*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano
- hugohe3/ppt-master [marketplace] *81515* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- rohitg00/ai-engineering-from-scratch [skill] *81294* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- headroomlabs-ai/headroom [marketplace] *81219*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- shareAI-lab/learn-claude-code [collection] *81148*  items=1 - A really interesting analysis of how coding agents like Claude Code are designed
- cloudflare/security-audit-skill [skill] *80747*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- ComposioHQ/awesome-claude-skills [skill] *80740*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- usestrix/strix [skill] *78467* ['product-stars'] items=1 - Open-source AI penetration testing tool to find and fix your app’s vulnerabiliti
- tw93/Mole [marketplace] *76749* ['product-stars'] items=1 - 🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running li

## Top 30 by stars: watch
- f/prompts.chat [marketplace] *178976* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *92405*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *84566* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- code-yeongyu/oh-my-openagent [skill] *71233* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *59164*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *55973* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51681*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *50713*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49012* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46932* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41263*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- phaserjs/phaser [skill] *40823* ['product-stars'] items=1 - Phaser is a fun, free and fast 2D game framework for making HTML5 games for desk
- mukul975/Anthropic-Cybersecurity-Skills [marketplace] *36990*  items=1 - 817 structured cybersecurity skills for AI agents · Mapped to 6 frameworks: MITR
- openai/codex-plugin-cc [marketplace] *35577*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- zarazhangrui/frontend-slides [marketplace] *33324*  items=1 - Create beautiful slides on the web using a coding agent's frontend skills
- hypit-ai/hypit [skill] *31968* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *31863*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *29244*  items=1 - Skills Catalog for Codex
- vercel/ai [skill] *28303* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- getpaseo/paseo [skill] *26487*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- clockworklabs/SpacetimeDB [marketplace] *25577* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25072* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24637*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- HKUDS/AI-Trader [skill] *23444* ['product-stars'] items=1 - "AI-Trader: 100% Fully-Automated Agent-Native Trading"
- screenpipe/screenpipe [mcp-server] *22615*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- longbridge/gpui-kit [marketplace] *21747* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- greensock/gsap-skills [marketplace] *19348*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl
- windmill-labs/windmill [mcp-server] *18785*  items=1 - Run Windmill scripts and flows and manage jobs, schedules, resources and variabl
- Canner/WrenAI [skill] *18442* ['product-stars'] items=1 - GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL throug
- architecture-decision-record/architecture-decision-record [skill] *17560* ['product-stars'] items=1 - Architecture decision record (ADR) examples for software planning, IT leadership

## Random sample of 20 watch repos (of 525)
- master-co/css [mcp-server] *1954*  items=1 - Inspect Master CSS classes, generated CSS, and project stylesheets from your AI  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- oraios/serena [mcp-server] *31863*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- marckohlbrugge/sessy [mcp-server] *945*  items=1 - Read-only Amazon SES observability: search events, inspect bounces, pull deliver reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- zhuzhaoyun/Molio [mcp-server] *453*  items=1 - Read-only access to your Molio local knowledge base: search, read, browse, and A reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- cjpatten/canadian-finance-planner-skill [marketplace] *72*  items=1 - A Claude skill that turns Claude into your personal financial planner — built sp reasons=['fails: pushed<=90d (139)'] src=['topic']
- jgsystemsconsulting/jgs-se-knowledge-packs [marketplace] *103*  items=1 - 74 open systems-engineering knowledge packs + 8 signposts + the /se orchestrator reasons=['fails: license (NOASSERTION)', 'no corroborating signal'] src=['topic']
- oooscoos/Benzi [mcp-server] *179*  items=1 - Compiler-backed code intelligence: calls, data flow, references and class hierar reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- ruvnet/flow-nexus [mcp-server] *108*  items=1 - Cloud-powered AI platform with multi-agent swarms, sandboxes, and workflow autom reasons=['fails: license (None)'] src=['mcp-registry']
- aaaronmiller/create-viral-content [skill] *103*  items=1 - Agent Skill for viral social content that reads as human: hooks, titles, thumbna reasons=['fails: license (None)'] src=['topic']
- Mindgard/ai-ide-skills [plugin] *64*  items=1 -  reasons=['fails: pushed<=90d (129)', 'fails: license (NOASSERTION)'] src=['code']
- leeguooooo/iphone-use [mcp-server] *531*  items=1 - Drive a real iPhone from a Mac: read the screen as text, tap, type, scroll, repl reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Dicklesworthstone/destructive_command_guard [skill] *6384*  items=1 - A fast Rust safety hook that blocks destructive shell, git, and filesystem comma reasons=['fails: license (NOASSERTION)'] src=['topic']
- lencx/skills [marketplace] *307*  items=1 - 💡 Turn experience into repeatable execution. reasons=['fails: pushed<=90d (101)'] src=['topic']
- pmwl0128/quark_drive_skills [plugin] *90*  items=1 - Quark Drive Skills: Pokemon Champions Agent Skills for dex and metagame facts, e reasons=['fails: license (NOASSERTION)', 'no corroborating signal'] src=['code']
- jaredrhod/ai-memory-vault [skill] *759*  items=1 - Give your AI a real, persistent memory. The open-source system plus templates th reasons=['fails: pushed<=90d (92)'] src=['topic']
- adewale/agentic-mermaid [mcp-server] *73*  items=1 - Render, verify, describe, and safely edit Mermaid diagrams through MCP. reasons=['no corroborating signal'] src=['mcp-registry']
- op7418/guizang-sports-skill [skill] *157*  items=1 - 🚴 Claude Code / Codex skill for FIT & KML sports analysis — cycling, running, hi reasons=['fails: pushed<=90d (113)'] src=['topic']
- IngvarConsulting/unica [plugin] *283*  items=1 - Unica (Юника) — плагин для разработки на 1С:Предприятии в Claude Code, Codex, ZC reasons=['fails: license (NOASSERTION)'] src=['topic']
- chengzhongwei/Prompt-sensei [skill] *107*  items=1 - Local-first prompt coach for Claude Code and Codex that improves prompts, observ reasons=['fails: pushed<=90d (140)'] src=['topic']
- Frappucc1no/recall-loom [skill] *152*  items=1 - Project memory for long-running AI work across agents, models, and sessions. Kee reasons=['fails: pushed<=90d (116)'] src=['topic']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 7: no data None

## Rate limit
- REST calls this run (uncached): {"core": 112, "search": 42}; last seen: {"core": {"remaining": "4888", "limit": "5000"}, "search": {"remaining": "27", "limit": "30"}}
- GraphQL: 244 calls, cost 122, remaining 4660/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 4321; enriched this run: 39911