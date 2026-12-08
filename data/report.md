# Catalog report 2026-12-08
Mode: **token**; run time 2027s
Repos (deduped): 3558; flat entries before dedup: 27575

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 17025
- watch/mcp-server: 2910
- listed/plugin: 2280
- verified/mcp-server: 1463
- verified/skill: 509
- watch/skill: 473
- watch/marketplace: 433
- verified/marketplace: 383
- official/plugin: 374
- watch/plugin: 290
- watch/agent: 252
- verified/collection: 193
- new/marketplace: 176
- verified/plugin: 168
- new/skill: 168
- new/plugin: 153
- anthropic/plugin: 150
- verified/agent: 56
- new/agent: 39
- anthropic/marketplace: 14
- anthropic/collection: 4
- watch/collection: 3
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2052
- watch: 541
- new: 398
- official: 254
- listed: 165
- anthropic: 148

## Type AFTER dedup (items)
- mcp-server: 2019
- plugin: 1207
- skill: 806
- marketplace: 556
- collection: 122
- agent: 58

## Primary type AFTER dedup (repos)
- mcp-server: 1354
- plugin: 828
- skill: 745
- marketplace: 497
- collection: 89
- agent: 45

## Repos by discovery source family
- mcp-registry: 1522
- topic: 1407
- anthropic: 462
- anthropic-org: 188
- code: 173
- curated: 155
- marketplace-expansion: 37

## Flags (all tiers)
- product-stars: 250
- star-spike: 10
- star-anomaly: 1

## star-anomaly by tier
- new: 1

## Metadata gaps
- repos without metadata: 155
- reasons: {'unfetched': 154, 'repo not found': 1}

## MCP-only repos excluded: 58
- n8n-io/n8n *213435* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31102* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- rocketride-org/rocketride-server *19903* ['cpp', 'mcp', 'vscode-extension', 'agent-framework', 'agent-harness'] - RocketRide is an open source AI meta-harness with the only enterprise-grade runt
- mrexodia/ida-pro-mcp *13716* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11177* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'claude-code'] - Agent skill that turns natural language, code, Terraform/K8s, SQL, OpenAPI, Asyn
- mcp-use/mcp-use *11057* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *8475* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *6895* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/
- Marker-Inc-Korea/AutoRAG *6828* ['document-parser', 'embeddings', 'llm', 'open-source', 'rag'] - Your Personal Librarian Agent. Ask anything on your computer, organize files, re
- jordan-gibbs/hyperresearch *5293* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *4892* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- stickerdaniel/linkedin-mcp-server *4421* ['linkedin', 'linkedin-scraper', 'mcp', 'mcp-server', 'linkedin-mcp'] - Open-source MCP server for LinkedIn. Give any MCP-compatible AI agent access to 
- taylorwilsdon/google_workspace_mcp *3642* ['ai', 'gmail', 'google-calendar', 'google-workspace', 'llm'] - Control Gmail, Google Calendar, Docs, Sheets, Slides, Chat, Forms, Tasks, Search
- duty1g/x64dbg-mcp-server *2961* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2218* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty

## Degradation
- registry complete: True (857 pages, 85603 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 7; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 857, "fetched": 85603, "kept": 84334, "dropped": 1269, "bad": 0, "complete": true, "excluded_remote_only": 32171, "excluded_low_signal": 30765, "fallback_merged": 0, "records": 1522, "attached_existing": 173, "new_repo": 1349, "remote_only": 0, "tiers": {"official": 28, "listed": 20, "verified": 1074, "new": 174, "watch": 226}}

## Top 20 by trend_7d
- morluto/rea +7677 (1.58%) []
- elementalsouls/Claude-BugHunter +5949 (19.51%) []
- mattpocock/skills +5670 (1.68%) []
- affaan-m/ECC +4888 (1.56%) []
- janestreet/agent_skills +4767 (36.99%) ['star-spike']
- Nutlope/hallmark +4606 (7.22%) []
- DietrichGebert/ponytail +4355 (2.15%) []
- nextlevelbuilder/ui-ux-pro-max-skill +4222 (2.7%) []
- firecrawl/firecrawl +4144 (1.94%) ['product-stars']
- cathrynlavery/diagram-design +4059 (5.31%) []
- pbakaus/impeccable +3936 (3.29%) []
- tt-a1i/archify +3839 (3.77%) []
- heygen-com/hyperframes +3664 (3.92%) []
- mvanhorn/last30days-skill +3659 (4.67%) []
- obra/superpowers +3556 (1.07%) []
- lemomo-ai/lemo-opuscar +3477 (14.9%) []
- zhouxiaoka/autoclip +3467 (17.66%) []
- Leonxlnx/taste-skill +3144 (2.54%) []
- heydamir/unslop +3080 (12.62%) []
- erkamyaman/rust-anything +2843 (23.36%) []

## Code search vs topic search
- repos found by code search: 173
- also in topic search: 8
- code-only: 154; tiers: {'verified': 79, 'watch': 55, 'new': 20}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *205611*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *158462*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *49392*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *41737*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *37719*  items=1 - 
- anthropics/claude-code-action [collection] *10237*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10199*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7297*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *4996*  items=1 - 
- anthropics/commerce-agents [marketplace] *3581*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *681*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *676*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *472*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *287*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *198*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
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
- mattpocock/skills [plugin] *342207*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *334563*  items=4 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *97200*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *61856*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *29626* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *19955* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11483*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10572*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6353* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5310*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4384*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4347*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3785*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3610*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3212*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2492*  items=4 - Figma design platform integration. Access design files, extract component inform
- stripe/ai [plugin,mcp-server] *2117*  items=3 - Stripe development plugin for Claude
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2115*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- MicrosoftDocs/mcp [plugin,mcp-server] *2035*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- microsoft/azure-skills [plugin] *1700*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- forcedotcom/sf-skills [plugin] *1215*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1208*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1123*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *961*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *716*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *663*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *628*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *610*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *590*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *583*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *206763*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- JuliusBrussee/caveman [plugin,skill] *125475*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- pbakaus/impeccable [plugin] *123679*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- thedotmack/claude-mem [plugin,skill] *122165*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- Egonex-AI/Understand-Anything [plugin,skill] *95830*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin] *82032*  items=1 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70191* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *65053*  items=3 - coreyhaines31
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37432*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *35100*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- mksglu/context-mode [plugin] *35063*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- alirezarezvani/claude-skills [plugin,skill] *31038*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29355*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28122*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19412*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12626*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11621*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9438*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5885* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5081* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4554*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- giancarloerra/SocratiCode [plugin,mcp-server] *3397*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,agent] *3239*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- fabio-rovai/open-ontologies [plugin] *3198*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- AgriciDaniel/claude-blog [plugin] *3033*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- nizos/tdd-guard [plugin,collection] *2396*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- AminForou/mcp-gsc [plugin] *2364*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- kenryu42/cc-safety-net [plugin,collection] *2196*  items=3 - Block destructive git and filesystem commands before execution
- severity1/claude-code-prompt-improver [plugin] *1978*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p
- aklofas/kicad-happy [plugin,skill] *1940*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *492765*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *318715*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *218061* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *160713*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *158259*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- vercel/next.js [marketplace] *144034* ['product-stars'] items=1 - The React Framework
- garrytan/gstack [agent] *142854*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- Leonxlnx/taste-skill [marketplace] *126880*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- addyosmani/agent-skills [marketplace] *123368*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *123002*  items=1 - Browser agents and stealth cloud browsers for AI: run web tasks, fill forms, ext
- paperclipai/paperclip [skill,mcp-server] *120298*  items=2 - The open-source app everyone uses to manage agents at work
- nexu-io/open-design [marketplace] *111458*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *108460*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *106445*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- tt-a1i/archify [skill,collection] *105726*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- cheaper-inference/OmniRoute [skill] *92857*  items=1 - ~11.8B free tokens a month. 423 providers, 66 with free access. 284 free models.
- storybookjs/storybook [marketplace] *91922* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- koala73/worldmonitor [skill,mcp-server] *91622* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- career-ops-hq/career-ops [plugin,skill] *87248*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- OpenMontageInc/OpenMontage [skill] *86234*  items=1 - World's first open-source, agentic video production system. 12 production pipeli
- cloudflare/security-audit-skill [skill] *83165*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- ruvnet/ruflo [marketplace,mcp-server] *83137*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- hugohe3/ppt-master [marketplace] *83103* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- rohitg00/ai-engineering-from-scratch [skill] *82099* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- netdata/netdata [mcp-server] *81822*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano
- headroomlabs-ai/headroom [marketplace] *81699*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- shareAI-lab/learn-claude-code [collection] *81410*  items=1 - A really interesting analysis of how coding agents like Claude Code are designed
- ComposioHQ/awesome-claude-skills [skill] *81217*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- cathrynlavery/diagram-design [collection] *80478*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty
- usestrix/strix [skill] *79541* ['product-stars'] items=1 - Open-source AI penetration testing tool to find and fix your app’s vulnerabiliti

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188350*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *179444* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *92640*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *84854* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- code-yeongyu/oh-my-openagent [skill] *71354* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *59992*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *56337* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51770*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *50842*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49100* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46939* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41431*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- mukul975/Anthropic-Cybersecurity-Skills [marketplace] *37277*  items=1 - 817 structured cybersecurity skills for AI agents · Mapped to 6 frameworks: MITR
- openai/codex-plugin-cc [marketplace] *35778*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- zarazhangrui/frontend-slides [marketplace] *34043*  items=1 - Create beautiful slides on the web using a coding agent's frontend skills
- hypit-ai/hypit [skill] *32752* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32046*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *29374*  items=1 - Skills Catalog for Codex
- eyaltoledano/claude-task-master [marketplace] *28604*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- vercel/ai [skill] *28435* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- getpaseo/paseo [skill] *27442*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- clockworklabs/SpacetimeDB [marketplace] *25587* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25167* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24720*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- HKUDS/AI-Trader [skill] *23511* ['product-stars'] items=1 - "AI-Trader: 100% Fully-Automated Agent-Native Trading"
- screenpipe/screenpipe [mcp-server] *22701*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- longbridge/gpui-kit [marketplace] *22092* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- greensock/gsap-skills [marketplace] *19659*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl
- windmill-labs/windmill [mcp-server] *19018*  items=1 - Run Windmill scripts and flows and manage jobs, schedules, resources and variabl
- Canner/WrenAI [skill] *18492* ['product-stars'] items=1 - GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL throug

## Random sample of 20 watch repos (of 541)
- kaijiabo/open-sunsama [mcp-server] *211*  items=1 - Daily planner: tasks, subtasks, time blocks, Ideas boards and synced calendar ev reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- master-co/css [mcp-server] *1955*  items=1 - Inspect Master CSS classes, generated CSS, and project stylesheets from your AI  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- jumodada/Drissionpage-MCP-Server [mcp-server] *481*  items=1 - Local browser automation for MCP clients powered by DrissionPage. reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- taazkareem/clickup-mcp-server [mcp-server] *55*  items=1 - Premium AI integration. Tasks, lists, docs, folders, time. 50+ tools. Instant se reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- dillydog580/animate-roblox-characters [skill] *66*  items=1 - AI-driven Roblox R6/R15 animation skill for Codex and Claude, using authentic Bl reasons=['fails: pushed<=90d (146)'] src=['topic']
- aaaronmiller/create-viral-content [skill] *105*  items=1 - Agent Skill for viral social content that reads as human: hooks, titles, thumbna reasons=['fails: license (None)'] src=['topic']
- tolgee/tolgee-platform [mcp-server] *4167*  items=1 - Your app's translations in Tolgee: search keys, create translations, trigger mac reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- nicktcode/swissgroceries-mcp [mcp-server] *52*  items=1 - Swiss grocery search, promotions, and shopping plans across Migros, Coop, Aldi,  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- DigitalArchivst/Open-Genealogy [skill] *99*  items=1 - Genealogical Research Assistant and AI tools for family historians. Compare reco reasons=['fails: license (NOASSERTION)'] src=['topic']
- gotalab/goal-setter-skill [plugin] *107*  items=1 - Shape rough requests into evidence-backed /goal completion contracts — an Agent  reasons=['fails: pushed<=90d (108)', 'no corroborating signal'] src=['code']
- hypequery/hypequery [mcp-server] *109*  items=1 - Governed ClickHouse analytics for agents: named datasets and metrics as tools, n reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- bda-research/node-crawler [skill] *6797* ['product-stars'] items=1 - Web Crawler/Spider for NodeJS + server-side jQuery ;-) reasons=['fails: pushed<=90d (172)'] src=['topic']
- op7418/guizang-material-illustration [skill] *1302*  items=1 - 归藏的材质插画 skill：生成带字解释图、图表美化和参考辅助配图。 reasons=['fails: pushed<=90d (153)', 'fails: license (None)'] src=['topic']
- wentong2022-arch/flowforge-skill [plugin] *140*  items=1 - Generate professional draw.io diagrams from natural language — a Claude Code ski reasons=['fails: pushed<=90d (156)'] src=['code']
- Ar9av/PaperOrchestra [skill] *827*  items=1 - An automated AI research-paper writer based off Google's PaperOrchestra paper's  reasons=['fails: license (NOASSERTION)'] src=['topic']
- workopia/workopia-mcp [mcp-server] *314*  items=2 - Workopia - free MCP for global job search, PDF resume builder, and AI career adv reasons=['fails: pushed<=90d (98)'] src=['mcp-registry']
- sa-san10/rimochan-nyamuru-manga-forge [skill] *149*  items=1 - 自然言語で頼むと漫画の原稿が出てくる Claude Code スキル — OMNY(ネームYAML)設計→作画→回収→検品→納品のパイプライン reasons=['fails: license (NOASSERTION)'] src=['topic']
- prime-radiant-inc/greenfield [plugin] *312*  items=1 - A Claude Code plugin that reverse-engineers clean behavioral specs, test vectors reasons=['fails: pushed<=90d (123)'] src=['topic']
- SeamanSpiral/crash-plan [skill] *100*  items=1 - Crash Plan 1.5.3 - Automated deployment pipeline for enterprise desktop software reasons=['fails: license (None)', 'no corroborating signal'] src=['topic']
- MIKOTOKAWAII25/local-ai-code-assistant [skill] *126*  items=1 - Local AI Coding Hub: Run Claude Models Offline in 2026 reasons=['no corroborating signal'] src=['topic']

## Errors
- graphql: HTTP 502 after 4 retries <html>
<head><title>502 Bad Gateway</title></head>
<body>
<center><h1>502 Bad
- broad verify subfolders chunk 12: no data None

## Rate limit
- REST calls this run (uncached): {"core": 149, "search": 42}; last seen: {"core": {"remaining": "4851", "limit": "5000"}, "search": {"remaining": "27", "limit": "30"}}
- GraphQL: 263 calls, cost 122, remaining 4835/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 4466; enriched this run: 42835