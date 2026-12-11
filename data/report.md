# Catalog report 2026-12-11
Mode: **token**; run time 1823s
Repos (deduped): 3597; flat entries before dedup: 28568

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 17884
- watch/mcp-server: 2996
- listed/plugin: 2280
- verified/mcp-server: 1489
- verified/skill: 514
- watch/skill: 474
- watch/marketplace: 439
- verified/marketplace: 388
- official/plugin: 374
- watch/plugin: 288
- watch/agent: 252
- verified/collection: 193
- new/skill: 175
- new/marketplace: 173
- verified/plugin: 168
- new/plugin: 155
- anthropic/plugin: 150
- verified/agent: 57
- new/agent: 40
- anthropic/marketplace: 14
- anthropic/collection: 4
- watch/collection: 3
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2076
- watch: 543
- new: 413
- official: 254
- listed: 163
- anthropic: 148

## Type AFTER dedup (items)
- mcp-server: 2059
- plugin: 1205
- skill: 819
- marketplace: 561
- collection: 121
- agent: 59

## Primary type AFTER dedup (repos)
- mcp-server: 1379
- plugin: 824
- skill: 758
- marketplace: 502
- collection: 88
- agent: 46

## Repos by discovery source family
- mcp-registry: 1549
- topic: 1427
- anthropic: 460
- anthropic-org: 188
- code: 172
- curated: 154
- marketplace-expansion: 37

## Flags (all tiers)
- product-stars: 254
- star-spike: 13
- star-anomaly: 1

## star-anomaly by tier
- new: 1

## Metadata gaps
- repos without metadata: 155
- reasons: {'unfetched': 154, 'repo not found': 1}

## MCP-only repos excluded: 57
- n8n-io/n8n *213795* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31140* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- rocketride-org/rocketride-server *19891* ['cpp', 'mcp', 'vscode-extension', 'agent-framework', 'agent-harness'] - RocketRide is an open source AI meta-harness with the only enterprise-grade runt
- mrexodia/ida-pro-mcp *13735* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11239* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'claude-code'] - Agent skill that turns natural language, code, Terraform/K8s, SQL, OpenAPI, Asyn
- mcp-use/mcp-use *11067* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *8661* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *6946* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/
- jordan-gibbs/hyperresearch *5315* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *4957* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- stickerdaniel/linkedin-mcp-server *4448* ['linkedin', 'linkedin-scraper', 'mcp', 'mcp-server', 'linkedin-mcp'] - Open-source MCP server for LinkedIn. Give any MCP-compatible AI agent access to 
- taylorwilsdon/google_workspace_mcp *3650* ['ai', 'gmail', 'google-calendar', 'google-workspace', 'llm'] - Control Gmail, Google Calendar, Docs, Sheets, Slides, Chat, Forms, Tasks, Search
- duty1g/x64dbg-mcp-server *2976* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2223* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1554* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia

## Degradation
- registry complete: True (888 pages, 88712 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 10; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 888, "fetched": 88712, "kept": 87407, "dropped": 1305, "bad": 0, "complete": true, "excluded_remote_only": 33584, "excluded_low_signal": 31454, "fallback_merged": 0, "records": 1549, "attached_existing": 175, "new_repo": 1374, "remote_only": 0, "tiers": {"official": 28, "listed": 20, "verified": 1091, "new": 180, "watch": 230}}

## Top 20 by trend_7d
- morluto/rea +7161 (1.47%) []
- mattpocock/skills +5847 (1.73%) []
- hindsightai/hindsight +5154 (7.97%) ['product-stars']
- affaan-m/ECC +4885 (1.55%) []
- tt-a1i/archify +4506 (4.37%) []
- DietrichGebert/ponytail +4236 (2.07%) []
- nextlevelbuilder/ui-ux-pro-max-skill +3924 (2.48%) []
- obra/superpowers +3690 (1.11%) []
- BitterSecurity/Decepticon +3558 (49.66%) ['star-spike', 'product-stars']
- pbakaus/impeccable +3442 (2.83%) []
- xerj-org/xerj +3262 (13.81%) []
- lemomo-ai/lemo-opuscar +2992 (11.94%) []
- heydamir/unslop +2977 (11.5%) []
- heygen-com/hyperframes +2969 (3.11%) []
- mvanhorn/last30days-skill +2938 (3.66%) []
- Nutlope/hallmark +2933 (4.42%) []
- ChromeDevTools/chrome-devtools-mcp +2915 (4.83%) []
- janestreet/agent_skills +2872 (18.69%) []
- Graphify-Labs/graphify +2830 (1.81%) []
- Leonxlnx/taste-skill +2774 (2.21%) []

## Code search vs topic search
- repos found by code search: 172
- also in topic search: 9
- code-only: 150; tiers: {'verified': 79, 'watch': 51, 'new': 20}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *206858*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *158917*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *49611*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *41786*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *37859*  items=1 - 
- anthropics/claude-code-action [collection] *10277*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10225*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7332*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5004*  items=1 - 
- anthropics/commerce-agents [marketplace] *3589*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *688*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *677*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *475*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *289*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *207*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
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
- mattpocock/skills [plugin] *344564*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *336083*  items=4 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *98459*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *63317*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *30130* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20178* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11495*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10604*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6357* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5319*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4425*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4390*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3805*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3651*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3229*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2578*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2142*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,marketplace,mcp-server] *2131*  items=4 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2041*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- microsoft/azure-skills [plugin] *1705*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- forcedotcom/sf-skills [plugin] *1399*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1214*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1135*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *964*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *734*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *666*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *630*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *614*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *593*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *584*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *208637*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- JuliusBrussee/caveman [plugin,skill] *126076*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- pbakaus/impeccable [plugin] *125109*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- thedotmack/claude-mem [plugin,skill] *122527*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- Egonex-AI/Understand-Anything [plugin,skill] *96130*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin] *83296*  items=1 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70327* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *65681*  items=3 - coreyhaines31
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37508*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- mksglu/context-mode [plugin] *35959*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- AgriciDaniel/claude-seo [plugin] *35403*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31160*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29372*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28254*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19446*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12658*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11694*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9451*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5891* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5084* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin,marketplace] *4564*  items=3 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- giancarloerra/SocratiCode [plugin,mcp-server] *3401*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,agent] *3243*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- fabio-rovai/open-ontologies [plugin] *3224*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- AgriciDaniel/claude-blog [plugin] *3061*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- nizos/tdd-guard [plugin,collection] *2399*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- AminForou/mcp-gsc [plugin] *2374*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- kenryu42/cc-safety-net [plugin,collection] *2219*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *1985*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1979*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *495933*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *320970*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *219125* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *162268*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *159594*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- vercel/next.js [marketplace] *144060* ['product-stars'] items=1 - The React Framework
- garrytan/gstack [agent] *143458*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- Leonxlnx/taste-skill [marketplace] *128066*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- addyosmani/agent-skills [marketplace] *124054*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *123213*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- paperclipai/paperclip [skill,mcp-server] *120988*  items=2 - The open-source app everyone uses to manage agents at work
- nexu-io/open-design [marketplace] *111874*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *108965*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- tt-a1i/archify [skill,collection] *107569*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- ruvnet/RuView [marketplace] *106948*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99475* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- cheaper-inference/OmniRoute [skill] *93446*  items=1 - ~11.8B free tokens a month. 423 providers, 66 with free access. 284 free models.
- koala73/worldmonitor [skill,mcp-server] *92437* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- storybookjs/storybook [marketplace] *91961* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- career-ops-hq/career-ops [plugin,skill] *87859*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- OpenMontageInc/OpenMontage [skill] *86916*  items=1 - World's first open-source, agentic video production system. 12 production pipeli
- cloudflare/security-audit-skill [skill] *84289*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- ruvnet/ruflo [marketplace,mcp-server] *84061*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- hugohe3/ppt-master [marketplace] *83845* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- rohitg00/ai-engineering-from-scratch [skill] *82980* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- headroomlabs-ai/headroom [marketplace] *81872*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- netdata/netdata [mcp-server] *81862*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano
- shareAI-lab/learn-claude-code [collection] *81562*  items=1 - A really interesting analysis of how coding agents like Claude Code are designed
- ComposioHQ/awesome-claude-skills [skill] *81409*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- cathrynlavery/diagram-design [collection] *81393*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188434*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *179821* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *92736*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *85057* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- code-yeongyu/oh-my-openagent [skill] *71463* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *60399*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *56505* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51813*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *50878*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49135* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46938* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41484*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- openai/codex-plugin-cc [marketplace] *35859*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- zarazhangrui/frontend-slides [marketplace] *34286*  items=1 - Create beautiful slides on the web using a coding agent's frontend skills
- hypit-ai/hypit [skill] *33145* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32114*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *29440*  items=1 - Skills Catalog for Codex
- eyaltoledano/claude-task-master [marketplace] *28614*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- vercel/ai [skill] *28493* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- getpaseo/paseo [skill] *27790*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- clockworklabs/SpacetimeDB [marketplace] *25590* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25222* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24748*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- screenpipe/screenpipe [mcp-server] *22729*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- longbridge/gpui-kit [marketplace] *22269* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- tanweai/pua [marketplace] *19984* ['product-stars'] items=1 - 你是一个曾经被寄予厚望的 P8 级工程师。Anthropic 当初给你定级的时候，对你的期望是很高的。 一个agent使用的高能动性的skill。 Your A
- greensock/gsap-skills [marketplace] *19797*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl
- windmill-labs/windmill [mcp-server] *19064*  items=1 - Run Windmill scripts and flows and manage jobs, schedules, resources and variabl
- Canner/WrenAI [skill] *18528* ['product-stars'] items=1 - GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL throug
- architecture-decision-record/architecture-decision-record [skill] *17631* ['product-stars'] items=1 - Architecture decision record (ADR) examples for software planning, IT leadership

## Random sample of 20 watch repos (of 543)
- kaijiabo/open-sunsama [mcp-server] *215*  items=1 - Daily planner: tasks, subtasks, time blocks, Ideas boards and synced calendar ev reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- master-co/css [mcp-server] *1958*  items=1 - Inspect Master CSS classes, generated CSS, and project stylesheets from your AI  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- jumodada/Drissionpage-MCP-Server [mcp-server] *482*  items=1 - Local browser automation for MCP clients powered by DrissionPage. reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- superagents-lab/search1api-mcp [mcp-server] *178*  items=1 - Multi-engine web and platform search, news, Google Maps places, page reading, si reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- eph5xx/tweakidea [marketplace] *58*  items=1 - Agent skill for Claude Code, Codex & Cursor that evaluates startup ideas across  reasons=['no corroborating signal'] src=['topic']
- Songzhi-lab/chinese-font-selector [skill] *86*  items=1 - 全网首个中文字体专业知识包：可商用中文字体库（授权三级分类）、场景×气质选字矩阵、中英混排与排版规则。让 AI 选中文设计字体不再甩给你一堆 Inter / C reasons=['fails: pushed<=90d (114)', 'no corroborating signal'] src=['topic']
- tiliondev/fortress [mcp-server] *833*  items=1 - Stealth browser for AI agents: fetch pages behind Cloudflare/DataDome/CAPTCHA, e reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- neo4j/mcp [mcp-server] *310*  items=1 - The official Neo4j MCP server reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- jgsystemsconsulting/jgs-se-knowledge-packs [marketplace] *81*  items=1 - 74 open systems-engineering knowledge packs + 8 signposts + the /se orchestrator reasons=['fails: license (NOASSERTION)', 'no corroborating signal'] src=['topic']
- companyjupiter/quarkify [plugin] *94*  items=1 - Divide mercilessly into hierarchical planes, and the truth will be visible. That reasons=['fails: pushed<=90d (106)'] src=['code']
- jgravelle/jdocmunch-mcp [mcp-server] *209*  items=1 - Section-level doc search for .md, .rst, .adoc, .org, .ipynb, .html, .yaml, .json reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Dicklesworthstone/destructive_command_guard [skill] *6427*  items=1 - A fast Rust safety hook that blocks destructive shell, git, and filesystem comma reasons=['fails: license (NOASSERTION)'] src=['topic']
- Optim-Agent/optim-agent [marketplace] *799*  items=1 - LLM agents as your hyperparameter optimizer. reasons=['fails: pushed<=90d (118)'] src=['topic']
- aicoincom/coinos-skills [plugin] *60*  items=1 - AiCoin crypto toolkit for AI agents — 40+ tools for real-time prices, K-lines, A reasons=['fails: pushed<=90d (103)'] src=['code']
- Ar9av/PaperOrchestra [skill] *831*  items=1 - An automated AI research-paper writer based off Google's PaperOrchestra paper's  reasons=['fails: license (NOASSERTION)'] src=['topic']
- SimplyLiz/ckb [mcp-server] *116*  items=1 - Code intelligence MCP server — 80+ tools for navigation, impact analysis, and ar reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- LeonardNJU/code-humanizer [skill] *116*  items=1 - humanizer, but for code — an agent skill that removes AI-generated code slop: du reasons=['fails: pushed<=90d (138)'] src=['topic']
- ferdinandobons/brand-docs [plugin] *314*  items=1 - BrandDocs is a set of agent skills that learn your existing Word, PowerPoint and reasons=['fails: pushed<=90d (153)'] src=['topic']
- 2anki/2anki.net [mcp-server] *327*  items=1 - Turn text, files, URLs, or photos into Anki flashcard decks from your AI assista reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- ComPDFKit/compdf-skills [skill] *111*  items=1 - ComPDF Skills are AI-agent-ready PDF processing skills for Claude Code, Cursor,  reasons=['fails: pushed<=90d (120)', 'fails: license (None)'] src=['topic']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 12: no data None

## Rate limit
- REST calls this run (uncached): {"core": 134, "search": 42}; last seen: {"core": {"remaining": "4872", "limit": "5000"}, "search": {"remaining": "28", "limit": "30"}}
- GraphQL: 228 calls, cost 98, remaining 4771/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 4661; enriched this run: 44410