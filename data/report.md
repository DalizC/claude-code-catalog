# Catalog report 2026-12-10
Mode: **token**; run time 2154s
Repos (deduped): 3589; flat entries before dedup: 28265

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 17609
- watch/mcp-server: 2983
- listed/plugin: 2280
- verified/mcp-server: 1477
- verified/skill: 517
- watch/skill: 471
- watch/marketplace: 435
- verified/marketplace: 388
- official/plugin: 374
- watch/plugin: 287
- watch/agent: 253
- verified/collection: 193
- new/marketplace: 176
- new/skill: 173
- verified/plugin: 170
- new/plugin: 155
- anthropic/plugin: 150
- verified/agent: 56
- new/agent: 40
- anthropic/marketplace: 14
- anthropic/collection: 4
- watch/collection: 3
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2074
- watch: 540
- new: 408
- official: 254
- listed: 165
- anthropic: 148

## Type AFTER dedup (items)
- mcp-server: 2045
- plugin: 1209
- skill: 817
- marketplace: 559
- collection: 122
- agent: 58

## Primary type AFTER dedup (repos)
- mcp-server: 1369
- plugin: 829
- skill: 756
- marketplace: 501
- collection: 89
- agent: 45

## Repos by discovery source family
- mcp-registry: 1539
- topic: 1426
- anthropic: 462
- anthropic-org: 188
- code: 170
- curated: 155
- marketplace-expansion: 37

## Flags (all tiers)
- product-stars: 255
- star-spike: 13
- star-anomaly: 5

## star-anomaly by tier
- new: 4
- watch: 1

## Metadata gaps
- repos without metadata: 155
- reasons: {'unfetched': 154, 'repo not found': 1}

## MCP-only repos excluded: 56
- n8n-io/n8n *213616* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31126* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- rocketride-org/rocketride-server *19898* ['cpp', 'mcp', 'vscode-extension', 'agent-framework', 'agent-harness'] - RocketRide is an open source AI meta-harness with the only enterprise-grade runt
- mrexodia/ida-pro-mcp *13725* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11218* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'claude-code'] - Agent skill that turns natural language, code, Terraform/K8s, SQL, OpenAPI, Asyn
- mcp-use/mcp-use *11064* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *8604* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *6929* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/
- jordan-gibbs/hyperresearch *5309* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *4942* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- stickerdaniel/linkedin-mcp-server *4440* ['linkedin', 'linkedin-scraper', 'mcp', 'mcp-server', 'linkedin-mcp'] - Open-source MCP server for LinkedIn. Give any MCP-compatible AI agent access to 
- taylorwilsdon/google_workspace_mcp *3649* ['ai', 'gmail', 'google-calendar', 'google-workspace', 'llm'] - Control Gmail, Google Calendar, Docs, Sheets, Slides, Chat, Forms, Tasks, Search
- duty1g/x64dbg-mcp-server *2971* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2222* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1535* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia

## Degradation
- registry complete: True (876 pages, 87562 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 9; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 876, "fetched": 87562, "kept": 86264, "dropped": 1298, "bad": 0, "complete": true, "excluded_remote_only": 33084, "excluded_low_signal": 31111, "fallback_merged": 0, "records": 1539, "attached_existing": 175, "new_repo": 1364, "remote_only": 0, "tiers": {"official": 28, "listed": 21, "verified": 1082, "new": 180, "watch": 228}}

## Top 20 by trend_7d
- morluto/rea +7401 (1.52%) []
- mattpocock/skills +5773 (1.71%) []
- affaan-m/ECC +4942 (1.57%) []
- tt-a1i/archify +4372 (4.26%) []
- DietrichGebert/ponytail +4239 (2.08%) []
- hindsightai/hindsight +4083 (6.32%) ['product-stars']
- nextlevelbuilder/ui-ux-pro-max-skill +4047 (2.57%) []
- obra/superpowers +3982 (1.2%) []
- elementalsouls/Claude-BugHunter +3688 (11.03%) []
- janestreet/agent_skills +3620 (24.93%) []
- pbakaus/impeccable +3598 (2.97%) []
- Nutlope/hallmark +3501 (5.34%) []
- xerj-org/xerj +3315 (14.15%) []
- mvanhorn/last30days-skill +3197 (4.01%) []
- lemomo-ai/lemo-opuscar +3164 (12.96%) []
- heygen-com/hyperframes +3162 (3.33%) []
- firecrawl/firecrawl +3129 (1.45%) ['product-stars']
- cathrynlavery/diagram-design +3106 (3.98%) []
- BitterSecurity/Decepticon +3071 (43.39%) ['star-spike', 'product-stars']
- heydamir/unslop +2995 (11.8%) []

## Code search vs topic search
- repos found by code search: 170
- also in topic search: 8
- code-only: 151; tiers: {'verified': 80, 'watch': 51, 'new': 20}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *206463*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *158720*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *49537*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *41764*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *37813*  items=1 - 
- anthropics/claude-code-action [collection] *10261*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10216*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7317*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5004*  items=1 - 
- anthropics/commerce-agents [marketplace] *3586*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *687*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *677*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *474*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *288*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *204*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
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
- mattpocock/skills [plugin] *343817*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *335604*  items=4 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *98064*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *63096*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *29962* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20164* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11494*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10591*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6356* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5316*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4414*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4371*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3803*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3643*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3224*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2539*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2137*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2126*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2037*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- microsoft/azure-skills [plugin] *1705*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- forcedotcom/sf-skills [plugin] *1223*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1212*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1131*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *964*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *725*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *666*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *629*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *612*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *591*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *583*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *208021*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- JuliusBrussee/caveman [plugin,skill] *125882*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- pbakaus/impeccable [plugin] *124673*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- thedotmack/claude-mem [plugin,skill] *122400*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- Egonex-AI/Understand-Anything [plugin,skill] *96030*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin] *82917*  items=1 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70281* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *65487*  items=3 - coreyhaines31
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37478*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- mksglu/context-mode [plugin] *35501*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- AgriciDaniel/claude-seo [plugin] *35310*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31113*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29368*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28207*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19433*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12645*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11679*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9446*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5888* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5082* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4562*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- giancarloerra/SocratiCode [plugin,mcp-server] *3399*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,agent] *3242*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- fabio-rovai/open-ontologies [plugin] *3202*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- AgriciDaniel/claude-blog [plugin] *3047*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- nizos/tdd-guard [plugin,collection] *2399*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- AminForou/mcp-gsc [plugin] *2367*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- kenryu42/cc-safety-net [plugin,collection] *2212*  items=3 - Block destructive git and filesystem commands before execution
- severity1/claude-code-prompt-improver [plugin] *1979*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p
- aklofas/kicad-happy [plugin,skill] *1970*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *494974*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *320391*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *218750* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *161814*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *159190*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- vercel/next.js [marketplace] *144057* ['product-stars'] items=1 - The React Framework
- garrytan/gstack [agent] *143175*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- Leonxlnx/taste-skill [marketplace] *127694*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- addyosmani/agent-skills [marketplace] *123838*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *123152*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- paperclipai/paperclip [skill,mcp-server] *120775*  items=2 - The open-source app everyone uses to manage agents at work
- nexu-io/open-design [marketplace] *111732*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *108755*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- tt-a1i/archify [skill,collection] *107030*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- ruvnet/RuView [marketplace] *106696*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99474* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- cheaper-inference/OmniRoute [skill] *93261*  items=1 - ~11.8B free tokens a month. 423 providers, 66 with free access. 284 free models.
- storybookjs/storybook [marketplace] *91954* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- koala73/worldmonitor [skill,mcp-server] *91888* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- career-ops-hq/career-ops [plugin,skill] *87685*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- OpenMontageInc/OpenMontage [skill] *86712*  items=1 - World's first open-source, agentic video production system. 12 production pipeli
- ruvnet/ruflo [marketplace,mcp-server] *83893*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- cloudflare/security-audit-skill [skill] *83792*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *83601* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- rohitg00/ai-engineering-from-scratch [skill] *82849* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- netdata/netdata [mcp-server] *81846*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano
- headroomlabs-ai/headroom [marketplace] *81808*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- shareAI-lab/learn-claude-code [collection] *81522*  items=1 - A really interesting analysis of how coding agents like Claude Code are designed
- ComposioHQ/awesome-claude-skills [skill] *81341*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- cathrynlavery/diagram-design [collection] *81156*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188402*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *179724* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *92700*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *84986* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- code-yeongyu/oh-my-openagent [skill] *71433* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *60279*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *56442* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51804*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *50863*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49120* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46939* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41466*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- openai/codex-plugin-cc [marketplace] *35837*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- zarazhangrui/frontend-slides [marketplace] *34218*  items=1 - Create beautiful slides on the web using a coding agent's frontend skills
- hypit-ai/hypit [skill] *33017* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32094*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *29416*  items=1 - Skills Catalog for Codex
- eyaltoledano/claude-task-master [marketplace] *28615*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- vercel/ai [skill] *28474* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- getpaseo/paseo [skill] *27684*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- clockworklabs/SpacetimeDB [marketplace] *25586* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25196* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24744*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- screenpipe/screenpipe [mcp-server] *22723*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- longbridge/gpui-kit [marketplace] *22188* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- tanweai/pua [marketplace] *19977* ['product-stars'] items=1 - 你是一个曾经被寄予厚望的 P8 级工程师。Anthropic 当初给你定级的时候，对你的期望是很高的。 一个agent使用的高能动性的skill。 Your A
- greensock/gsap-skills [marketplace] *19749*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl
- windmill-labs/windmill [mcp-server] *19050*  items=1 - Run Windmill scripts and flows and manage jobs, schedules, resources and variabl
- Canner/WrenAI [skill] *18518* ['product-stars'] items=1 - GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL throug
- architecture-decision-record/architecture-decision-record [skill] *17624* ['product-stars'] items=1 - Architecture decision record (ADR) examples for software planning, IT leadership

## Random sample of 20 watch repos (of 540)
- kubeshop/testkube [mcp-server] *1689*  items=1 - MCP server for Testkube - Manage test workflows, executions, and artifacts via A reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- maxanatsko/mcp-engine-public [mcp-server] *257*  items=1 - Power BI MCP server (Supports Windows and macOS) reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- kody-hq/kody [mcp-server] *1069*  items=1 - Your agents' cloud for individuals and teams. Search, execute, packages, jobs, a reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- theopenco/llmgateway [mcp-server] *1775*  items=1 - Chat with any LLM, generate images, browse models and check your usage and costs reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- TechDufus/oh-my-claude [marketplace] *174*  items=1 - Add ultrawork to any prompt for maximum parallel execution reasons=['fails: pushed<=90d (149)'] src=['topic']
- haremank/nsfw-prompt [skill] *60*  items=1 - 成人 NSFW 图像提示词编译器（Grok L1–L5，Flux / Pony / Illustrious / NAI / SDXL / Z-Image / W reasons=['fails: pushed<=90d (98)'] src=['topic']
- traceroot-ai/traceroot [mcp-server] *1605*  items=2 - Read your AI agent traces, findings, alerts, datasets and eval runs in traceroot reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- nikolai-vysotskyi/trace-mcp [mcp-server] *209*  items=1 - Code graph MCP: 81 languages, 91 frameworks, 72.7% fewer PR-review tokens, compr reasons=['no corroborating signal'] src=['mcp-registry']
- AaronZ345/codebase-argus [marketplace] *60*  items=1 - Multi-agent codebase review for PRs, CI, and downstream fork syncs. reasons=['no corroborating signal'] src=['topic']
- NVIDIA-AI-IOT/inference_builder [plugin] *85*  items=1 - A tool for generating python inference pipeline reasons=['fails: pushed<=90d (148)'] src=['code']
- jmrplens/libgen-mcp [mcp-server] *50*  items=1 - Federated search of books and papers, formatted citations, open-access retrieval reasons=['no corroborating signal'] src=['mcp-registry']
- lightdash/lightdash [skill] *6283* ['product-stars'] items=1 - Agentic BI. Analytics at the speed of code ⚡️ reasons=['fails: license (NOASSERTION)'] src=['topic']
- AI272/speaker [skill] *484*  items=1 - Speaker is a Codex skill project for academic presentations: read real.pptx, com reasons=['fails: pushed<=90d (169)', 'fails: license (None)'] src=['topic']
- gotalab/goal-setter-skill [plugin] *107*  items=1 - Shape rough requests into evidence-backed /goal completion contracts — an Agent  reasons=['fails: pushed<=90d (110)', 'no corroborating signal'] src=['code']
- Ar9av/PaperOrchestra [skill] *829*  items=1 - An automated AI research-paper writer based off Google's PaperOrchestra paper's  reasons=['fails: license (NOASSERTION)'] src=['topic']
- Socialpranker/agentburn [mcp-server] *77*  items=1 - Local profiler: which usage window took you out, and where your agent's money go reasons=['no corroborating signal'] src=['mcp-registry']
- Ericyoung-183/alpha-insights [skill] *76*  items=1 - Harness-enforced AI business research skill for Claude Code and Codex Desktop reasons=['fails: pushed<=90d (164)'] src=['topic']
- ferdinandobons/brand-docs [plugin] *314*  items=1 - BrandDocs is a set of agent skills that learn your existing Word, PowerPoint and reasons=['fails: pushed<=90d (152)'] src=['topic']
- joeyvansommeren/journey-mapper [skill] *95*  items=1 - Claude Code skill that scans a codebase and generates a self-contained HTML serv reasons=['fails: license (NOASSERTION)'] src=['topic']
- slimeglitch/gryffin-calorai-ventus [skill] *114*  items=1 - Top AI Calorie Tracker GitHub 2026 reasons=['no corroborating signal'] src=['topic']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 8: no data None

## Rate limit
- REST calls this run (uncached): {"core": 117, "search": 129}; last seen: {"core": {"remaining": "4883", "limit": "5000"}, "search": {"remaining": "27", "limit": "30"}}
- GraphQL: 217 calls, cost 110, remaining 4784/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 4584; enriched this run: 43807