# Catalog report 2026-12-09
Mode: **token**; run time 1826s
Repos (deduped): 3574; flat entries before dedup: 28026

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 17430
- watch/mcp-server: 2936
- listed/plugin: 2280
- verified/mcp-server: 1476
- verified/skill: 514
- watch/skill: 474
- watch/marketplace: 431
- verified/marketplace: 384
- official/plugin: 374
- watch/plugin: 289
- watch/agent: 254
- verified/collection: 193
- new/marketplace: 177
- verified/plugin: 170
- new/skill: 169
- new/plugin: 153
- anthropic/plugin: 150
- verified/agent: 56
- new/agent: 38
- anthropic/marketplace: 14
- anthropic/collection: 4
- watch/collection: 3
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2066
- watch: 540
- new: 401
- official: 254
- listed: 165
- anthropic: 148

## Type AFTER dedup (items)
- mcp-server: 2034
- plugin: 1211
- skill: 814
- marketplace: 554
- collection: 122
- agent: 58

## Primary type AFTER dedup (repos)
- mcp-server: 1361
- plugin: 831
- skill: 753
- marketplace: 495
- collection: 89
- agent: 45

## Repos by discovery source family
- mcp-registry: 1528
- topic: 1416
- anthropic: 462
- anthropic-org: 188
- code: 173
- curated: 155
- marketplace-expansion: 38

## Flags (all tiers)
- product-stars: 250
- star-spike: 12
- star-anomaly: 3

## star-anomaly by tier
- new: 3

## Metadata gaps
- repos without metadata: 155
- reasons: {'unfetched': 154, 'repo not found': 1}

## MCP-only repos excluded: 56
- n8n-io/n8n *213579* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31114* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- rocketride-org/rocketride-server *19900* ['cpp', 'mcp', 'vscode-extension', 'agent-framework', 'agent-harness'] - RocketRide is an open source AI meta-harness with the only enterprise-grade runt
- mrexodia/ida-pro-mcp *13725* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11190* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'claude-code'] - Agent skill that turns natural language, code, Terraform/K8s, SQL, OpenAPI, Asyn
- mcp-use/mcp-use *11064* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *8536* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *6915* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/
- jordan-gibbs/hyperresearch *5299* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *4916* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- stickerdaniel/linkedin-mcp-server *4431* ['linkedin', 'linkedin-scraper', 'mcp', 'mcp-server', 'linkedin-mcp'] - Open-source MCP server for LinkedIn. Give any MCP-compatible AI agent access to 
- taylorwilsdon/google_workspace_mcp *3645* ['ai', 'gmail', 'google-calendar', 'google-workspace', 'llm'] - Control Gmail, Google Calendar, Docs, Sheets, Slides, Chat, Forms, Tasks, Search
- duty1g/x64dbg-mcp-server *2965* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2220* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1517* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia

## Degradation
- registry complete: True (867 pages, 86647 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 14; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 867, "fetched": 86647, "kept": 85363, "dropped": 1284, "bad": 0, "complete": true, "excluded_remote_only": 32615, "excluded_low_signal": 30906, "fallback_merged": 0, "records": 1528, "attached_existing": 172, "new_repo": 1356, "remote_only": 0, "tiers": {"official": 28, "listed": 20, "verified": 1080, "new": 175, "watch": 225}}

## Top 20 by trend_7d
- morluto/rea +7531 (1.55%) []
- mattpocock/skills +5728 (1.7%) []
- affaan-m/ECC +4971 (1.58%) []
- elementalsouls/Claude-BugHunter +4765 (14.87%) []
- obra/superpowers +4366 (1.32%) []
- DietrichGebert/ponytail +4287 (2.11%) []
- nextlevelbuilder/ui-ux-pro-max-skill +4213 (2.68%) []
- Nutlope/hallmark +4179 (6.48%) []
- tt-a1i/archify +4177 (4.09%) []
- janestreet/agent_skills +3980 (28.68%) ['star-spike']
- pbakaus/impeccable +3755 (3.12%) []
- firecrawl/firecrawl +3745 (1.74%) ['product-stars']
- cathrynlavery/diagram-design +3568 (4.62%) []
- lemomo-ai/lemo-opuscar +3423 (14.38%) []
- mvanhorn/last30days-skill +3404 (4.3%) []
- heygen-com/hyperframes +3374 (3.58%) []
- xerj-org/xerj +3288 (14.15%) []
- zhouxiaoka/autoclip +3050 (14.96%) []
- Leonxlnx/taste-skill +3029 (2.44%) []
- heydamir/unslop +2958 (11.87%) []

## Code search vs topic search
- repos found by code search: 173
- also in topic search: 8
- code-only: 154; tiers: {'verified': 80, 'watch': 54, 'new': 20}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *206017*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *158559*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *49464*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *41753*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *37757*  items=1 - 
- anthropics/claude-code-action [collection] *10254*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10208*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7312*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5000*  items=1 - 
- anthropics/commerce-agents [marketplace] *3584*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *684*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *677*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *474*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *288*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *202*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
- anthropics/claude-tag-plugins [marketplace] *82*  items=1 - Plugins that connect Claude Tag to common SaaS services, plus charting and confi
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
- mattpocock/skills [plugin] *343042*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *335118*  items=4 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *97639*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *62372*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *29803* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20124* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11489*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10579*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6355* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5312*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4402*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4359*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3794*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3624*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3218*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2504*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2126*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2123*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2037*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- microsoft/azure-skills [plugin] *1703*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- forcedotcom/sf-skills [plugin] *1220*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1211*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1128*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *962*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *719*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *665*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *629*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *612*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *590*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *582*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *207396*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- JuliusBrussee/caveman [plugin,skill] *125677*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- pbakaus/impeccable [plugin] *124213*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- thedotmack/claude-mem [plugin,skill] *122276*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- Egonex-AI/Understand-Anything [plugin,skill] *95928*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin] *82496*  items=1 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70244* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *65272*  items=3 - coreyhaines31
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37457*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *35202*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- mksglu/context-mode [plugin] *35177*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- alirezarezvani/claude-skills [plugin,skill] *31086*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29365*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28166*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19426*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12636*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11658*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9442*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5886* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5081* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4558*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- giancarloerra/SocratiCode [plugin,mcp-server] *3397*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,agent] *3239*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- fabio-rovai/open-ontologies [plugin] *3200*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- AgriciDaniel/claude-blog [plugin] *3042*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- nizos/tdd-guard [plugin,collection] *2398*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- AminForou/mcp-gsc [plugin] *2366*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- kenryu42/cc-safety-net [plugin,collection] *2207*  items=3 - Block destructive git and filesystem commands before execution
- severity1/claude-code-prompt-improver [plugin] *1980*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p
- aklofas/kicad-happy [plugin,skill] *1961*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *493904*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *319676*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *218457* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *161298*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *158740*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- vercel/next.js [marketplace] *144061* ['product-stars'] items=1 - The React Framework
- garrytan/gstack [agent] *142966*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- Leonxlnx/taste-skill [marketplace] *127289*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- addyosmani/agent-skills [marketplace] *123619*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *123082*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- paperclipai/paperclip [skill,mcp-server] *120563*  items=2 - The open-source app everyone uses to manage agents at work
- nexu-io/open-design [marketplace] *111605*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *108583*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *106586*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- tt-a1i/archify [skill,collection] *106410*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- cheaper-inference/OmniRoute [skill] *93058*  items=1 - ~11.8B free tokens a month. 423 providers, 66 with free access. 284 free models.
- storybookjs/storybook [marketplace] *91939* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- koala73/worldmonitor [skill,mcp-server] *91711* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- career-ops-hq/career-ops [plugin,skill] *87453*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- OpenMontageInc/OpenMontage [skill] *86452*  items=1 - World's first open-source, agentic video production system. 12 production pipeli
- ruvnet/ruflo [marketplace,mcp-server] *83495*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- cloudflare/security-audit-skill [skill] *83421*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *83376* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- rohitg00/ai-engineering-from-scratch [skill] *82536* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- netdata/netdata [mcp-server] *81836*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano
- headroomlabs-ai/headroom [marketplace] *81766*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- shareAI-lab/learn-claude-code [collection] *81470*  items=1 - A really interesting analysis of how coding agents like Claude Code are designed
- ComposioHQ/awesome-claude-skills [skill] *81282*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- cathrynlavery/diagram-design [collection] *80881*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty
- usestrix/strix [skill] *79677* ['product-stars'] items=1 - Open-source AI penetration testing tool to find and fix your app’s vulnerabiliti

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188379*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *179574* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *92669*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *84908* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- code-yeongyu/oh-my-openagent [skill] *71396* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *60134*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *56387* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51782*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *50862*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49109* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46939* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41453*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- mukul975/Anthropic-Cybersecurity-Skills [marketplace] *37309*  items=1 - 817 structured cybersecurity skills for AI agents · Mapped to 6 frameworks: MITR
- openai/codex-plugin-cc [marketplace] *35816*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- zarazhangrui/frontend-slides [marketplace] *34131*  items=1 - Create beautiful slides on the web using a coding agent's frontend skills
- hypit-ai/hypit [skill] *32874* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32074*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *29392*  items=1 - Skills Catalog for Codex
- eyaltoledano/claude-task-master [marketplace] *28608*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- vercel/ai [skill] *28459* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- getpaseo/paseo [skill] *27555*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- clockworklabs/SpacetimeDB [marketplace] *25586* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25182* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24735*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- HKUDS/AI-Trader [skill] *23528* ['product-stars'] items=1 - "AI-Trader: 100% Fully-Automated Agent-Native Trading"
- screenpipe/screenpipe [mcp-server] *22714*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- longbridge/gpui-kit [marketplace] *22130* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- greensock/gsap-skills [marketplace] *19711*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl
- windmill-labs/windmill [mcp-server] *19039*  items=1 - Run Windmill scripts and flows and manage jobs, schedules, resources and variabl
- Canner/WrenAI [skill] *18504* ['product-stars'] items=1 - GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL throug

## Random sample of 20 watch repos (of 540)
- kody-hq/kody [mcp-server] *1069*  items=1 - Your agents' cloud for individuals and teams. Search, execute, packages, jobs, a reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- matlab/matlab-mcp-server [mcp-server] *1938*  items=1 - Connect AI coding agents to MATLAB. Run code, tests, and analysis via MCP. reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- kaijiabo/open-sunsama [mcp-server] *211*  items=1 - Daily planner: tasks, subtasks, time blocks, Ideas boards and synced calendar ev reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- theopenco/llmgateway [mcp-server] *1776*  items=1 - Chat with any LLM, generate images, browse models and check your usage and costs reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- eph5xx/tweakidea [marketplace] *57*  items=1 - Agent skill for Claude Code, Codex & Cursor that evaluates startup ideas across  reasons=['no corroborating signal'] src=['topic']
- Songzhi-lab/chinese-font-selector [skill] *84*  items=1 - 全网首个中文字体专业知识包：可商用中文字体库（授权三级分类）、场景×气质选字矩阵、中英混排与排版规则。让 AI 选中文设计字体不再甩给你一堆 Inter / C reasons=['fails: pushed<=90d (112)', 'no corroborating signal'] src=['topic']
- traceroot-ai/traceroot [mcp-server] *1593*  items=2 - Read your AI agent traces, findings, alerts, datasets and eval runs in traceroot reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- nikolai-vysotskyi/trace-mcp [mcp-server] *208*  items=1 - Code graph MCP: 81 languages, 91 frameworks, 72.7% fewer PR-review tokens, compr reasons=['no corroborating signal'] src=['mcp-registry']
- jgsystemsconsulting/jgs-se-knowledge-packs [marketplace] *81*  items=1 - 74 open systems-engineering knowledge packs + 8 signposts + the /se orchestrator reasons=['fails: license (NOASSERTION)', 'no corroborating signal'] src=['topic']
- trussary/vietnamese-language-skill [plugin] *108*  items=1 - Agent Skills that make Claude write Vietnamese a Vietnamese professional would a reasons=['fails: pushed<=90d (97)'] src=['code']
- jgravelle/jdocmunch-mcp [mcp-server] *209*  items=1 - Section-level doc search for .md, .rst, .adoc, .org, .ipynb, .html, .yaml, .json reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Jakubantalik/transitions.dev [skill] *6784*  items=1 - UI motion agent, a library of 43+ crafted transitions, a skill that fits your wo reasons=['fails: license (NOASSERTION)'] src=['topic']
- op7418/guizang-material-illustration [skill] *1304*  items=1 - 归藏的材质插画 skill：生成带字解释图、图表美化和参考辅助配图。 reasons=['fails: pushed<=90d (154)', 'fails: license (None)'] src=['topic']
- Mindgard/ai-ide-skills [plugin] *64*  items=1 -  reasons=['fails: pushed<=90d (137)', 'fails: license (NOASSERTION)'] src=['code']
- Ar9av/PaperOrchestra [skill] *829*  items=1 - An automated AI research-paper writer based off Google's PaperOrchestra paper's  reasons=['fails: license (NOASSERTION)'] src=['topic']
- workopia/workopia-mcp [mcp-server] *314*  items=2 - Workopia - free MCP for global job search, PDF resume builder, and AI career adv reasons=['fails: pushed<=90d (99)'] src=['mcp-registry']
- oil-oil/oil-subtitle [skill] *139*  items=1 - Subtitle skill for Claude Code & Codex: transcribe, proofread and burn subtitles reasons=['fails: license (None)'] src=['topic']
- ferdinandobons/brand-docs [plugin] *314*  items=1 - BrandDocs is a set of agent skills that learn your existing Word, PowerPoint and reasons=['fails: pushed<=90d (151)'] src=['topic']
- chengzhongwei/Prompt-sensei [skill] *109*  items=1 - Local-first prompt coach for Claude Code and Codex that improves prompts, observ reasons=['fails: pushed<=90d (148)'] src=['topic']
- Frappucc1no/recall-loom [skill] *152*  items=1 - Project memory for long-running AI work across agents, models, and sessions. Kee reasons=['fails: pushed<=90d (124)'] src=['topic']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 2: no data None

## Rate limit
- REST calls this run (uncached): {"core": 24, "search": 42}; last seen: {"core": {"remaining": "4976", "limit": "5000"}, "search": {"remaining": "26", "limit": "30"}}
- GraphQL: 190 calls, cost 116, remaining 4783/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 4511; enriched this run: 43329