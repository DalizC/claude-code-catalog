# Catalog report 2026-12-04
Mode: **token**; run time 2174s
Repos (deduped): 3513; flat entries before dedup: 28519

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 18038
- watch/mcp-server: 2875
- listed/plugin: 2280
- verified/mcp-server: 1449
- verified/skill: 498
- watch/skill: 473
- watch/marketplace: 434
- verified/marketplace: 385
- official/plugin: 374
- watch/plugin: 290
- watch/agent: 246
- verified/collection: 195
- verified/plugin: 174
- new/skill: 168
- new/marketplace: 167
- anthropic/plugin: 150
- new/plugin: 145
- verified/agent: 59
- new/agent: 42
- anthropic/marketplace: 14
- anthropic/collection: 4
- watch/collection: 3
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2024
- watch: 535
- new: 386
- official: 255
- listed: 165
- anthropic: 148

## Type AFTER dedup (items)
- mcp-server: 1987
- plugin: 1210
- skill: 798
- marketplace: 555
- collection: 123
- agent: 61

## Primary type AFTER dedup (repos)
- mcp-server: 1311
- plugin: 832
- skill: 739
- marketplace: 494
- collection: 89
- agent: 48

## Repos by discovery source family
- mcp-registry: 1482
- topic: 1396
- anthropic: 463
- anthropic-org: 188
- code: 186
- curated: 151
- marketplace-expansion: 38

## Flags (all tiers)
- product-stars: 249
- star-spike: 12

## star-anomaly by tier
- none: 0

## Metadata gaps
- repos without metadata: 154
- reasons: {'unfetched': 154}

## MCP-only repos excluded: 55
- n8n-io/n8n *213058* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31052* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- rocketride-org/rocketride-server *19938* ['cpp', 'mcp', 'vscode-extension', 'agent-framework', 'agent-harness'] - RocketRide is an open source AI meta-harness with the only enterprise-grade runt
- mrexodia/ida-pro-mcp *13683* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11111* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'claude-code'] - Agent skill that turns natural language, code, Terraform/K8s, SQL, OpenAPI, Asyn
- mcp-use/mcp-use *11050* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *7752* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- Marker-Inc-Korea/AutoRAG *6476* ['document-parser', 'embeddings', 'llm', 'open-source', 'rag'] - Your Personal Librarian Agent. Ask anything on your computer, organize files, re
- jordan-gibbs/hyperresearch *5236* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- samuelgursky/davinci-resolve-mcp *4585* ['blackmagic', 'blackmagic-design', 'blackmagicdesign', 'davinci-resolve', 'davinciresolve'] - MCP server integration for DaVinci Resolve Studio
- stickerdaniel/linkedin-mcp-server *4388* ['linkedin', 'linkedin-scraper', 'mcp', 'mcp-server', 'linkedin-mcp'] - Open-source MCP server for LinkedIn. Give Claude and any MCP-compatible AI agent
- taylorwilsdon/google_workspace_mcp *3627* ['ai', 'gmail', 'google-calendar', 'google-workspace', 'llm'] - Control Gmail, Google Calendar, Docs, Sheets, Slides, Chat, Forms, Tasks, Search
- duty1g/x64dbg-mcp-server *2944* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2214* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1394* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia

## Degradation
- registry complete: True (820 pages, 81900 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 21; queries that gave up: 2
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 21

## MCP Registry
- {"pages": 820, "fetched": 81900, "kept": 80676, "dropped": 1224, "bad": 0, "complete": true, "excluded_remote_only": 30513, "excluded_low_signal": 27801, "fallback_merged": 0, "records": 1482, "attached_existing": 177, "new_repo": 1305, "remote_only": 0, "tiers": {"official": 28, "listed": 20, "verified": 1048, "new": 162, "watch": 224}}

## Top 20 by trend_7d
- elementalsouls/Claude-BugHunter +9771 (39.22%) ['star-spike']
- morluto/rea +8693 (1.81%) []
- firecrawl/firecrawl +5332 (2.53%) ['product-stars']
- mattpocock/skills +4980 (1.49%) []
- DietrichGebert/ponytail +4926 (2.47%) []
- obra/superpowers +4744 (1.45%) []
- cathrynlavery/diagram-design +4702 (6.35%) []
- affaan-m/ECC +4686 (1.5%) []
- Nutlope/hallmark +4625 (7.49%) []
- zhouxiaoka/autoclip +4610 (26.92%) ['star-spike']
- heygen-com/hyperframes +4486 (4.93%) []
- mvanhorn/last30days-skill +4452 (5.87%) []
- HKUDS/CLI-Anything +4169 (6.27%) ['product-stars']
- pbakaus/impeccable +4031 (3.43%) []
- nexu-io/opengame +3949 (296.03%) ['star-spike']
- NVIDIA/auto-ontology +3944 (26.07%) ['star-spike', 'product-stars']
- nextlevelbuilder/ui-ux-pro-max-skill +3624 (2.34%) []
- heydamir/unslop +3586 (16.09%) []
- janestreet/agent_skills +3395 (28.35%) ['star-spike']
- lemomo-ai/lemo-opuscar +3378 (15.58%) []

## Code search vs topic search
- repos found by code search: 186
- also in topic search: 8
- code-only: 164; tiers: {'verified': 86, 'watch': 52, 'new': 26}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *204120*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *158042*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *49097*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *41665*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *37591*  items=1 - 
- anthropics/claude-code-action [collection] *10196*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10163*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7257*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *4985*  items=1 - 
- anthropics/commerce-agents [marketplace] *3567*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *671*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *670*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *470*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *287*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *191*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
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
- mattpocock/skills [plugin] *338717*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *332393*  items=4 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *95490*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *60402*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *28977* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *19884* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11469*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10520*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6354* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5296*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4327*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4291*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3761*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3593*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3190*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2265*  items=4 - Figma design platform integration. Access design files, extract component inform
- stripe/ai [plugin,mcp-server] *2113*  items=3 - Stripe development plugin for Claude
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2065*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- MicrosoftDocs/mcp [plugin,mcp-server] *2033*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- microsoft/azure-skills [plugin] *1692*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- forcedotcom/sf-skills [plugin,skill] *1210*  items=2 - Build Salesforce apps and agents using these core building blocks: metadata, Ape
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1204*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1116*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *958*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *700*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *660*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *628*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *605*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *585*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *582*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *204401*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- JuliusBrussee/caveman [plugin,skill] *124763*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- pbakaus/impeccable [plugin] *121667*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- thedotmack/claude-mem [plugin,skill] *121654*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- Egonex-AI/Understand-Anything [plugin,skill] *95388*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin] *80358*  items=1 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70034* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *64241*  items=3 - coreyhaines31
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37348*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- mksglu/context-mode [plugin] *34743*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- AgriciDaniel/claude-seo [plugin] *34551*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *30890*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29355*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *27991*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19371*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12603*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11451*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9426*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5882* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5077* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4537*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- giancarloerra/SocratiCode [plugin,mcp-server] *3389*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,marketplace,agent] *3234*  items=5 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- fabio-rovai/open-ontologies [plugin] *3192*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- AgriciDaniel/claude-blog [plugin] *2970*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- nizos/tdd-guard [plugin,collection] *2398*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- AminForou/mcp-gsc [plugin] *2330*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- kenryu42/cc-safety-net [plugin,collection] *2167*  items=3 - Block destructive git and filesystem commands before execution
- severity1/claude-code-prompt-improver [plugin] *1979*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p
- aklofas/kicad-happy [plugin] *1850*  items=1 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *488772*  items=2 - Reverse engineer anything with agents, from app behavior down to native binaries
- affaan-m/ECC [collection] *316085*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *216445* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *158344*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *156764*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- vercel/next.js [marketplace] *143965* ['product-stars'] items=1 - The React Framework
- garrytan/gstack [agent] *142452*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- Leonxlnx/taste-skill [marketplace] *125292*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- browser-use/browser-use [mcp-server] *122714*  items=1 - Browser agents and stealth cloud browsers for AI: run web tasks, fill forms, ext
- addyosmani/agent-skills [marketplace] *122493*  items=1 - Production-grade engineering skills for AI coding agents.
- debpalash/VoiceStudio [skill] *122368* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- paperclipai/paperclip [skill,mcp-server] *119289*  items=2 - The open-source app everyone uses to manage agents at work
- nexu-io/open-design [marketplace] *110939*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *107899*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *106009*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- tt-a1i/archify [skill,collection] *103063*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- cheaper-inference/OmniRoute [skill] *92105*  items=1 - OmniRoute is a free, open-source (MIT) AI gateway: one OpenAI-compatible endpoin
- storybookjs/storybook [marketplace] *91874* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- koala73/worldmonitor [skill,mcp-server] *91465* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- career-ops-hq/career-ops [plugin] *86397*  items=1 - Open-source AI job search agent and job finder: scan job boards, score each job 
- OpenMontageInc/OpenMontage [skill] *85403*  items=1 - World's first open-source, agentic video production system. 12 production pipeli
- ruvnet/ruflo [marketplace,mcp-server] *82837*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- hugohe3/ppt-master [marketplace] *82252* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- cloudflare/security-audit-skill [skill] *82111*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- netdata/netdata [mcp-server] *81773*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano
- rohitg00/ai-engineering-from-scratch [skill] *81533* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- headroomlabs-ai/headroom [marketplace] *81466*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- shareAI-lab/learn-claude-code [collection] *81296*  items=1 - A really interesting analysis of how coding agents like Claude Code are designed
- ComposioHQ/awesome-claude-skills [skill] *80953*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- usestrix/strix [skill] *78968* ['product-stars'] items=1 - Open-source AI penetration testing tool to find and fix your app’s vulnerabiliti

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188274*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *179225* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *92510*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *84707* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- code-yeongyu/oh-my-openagent [skill] *71321* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *59584*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *56144* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51719*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *50785*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49052* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46935* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41357*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- mukul975/Anthropic-Cybersecurity-Skills [marketplace] *37128*  items=1 - 817 structured cybersecurity skills for AI agents · Mapped to 6 frameworks: MITR
- openai/codex-plugin-cc [marketplace] *35679*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- zarazhangrui/frontend-slides [marketplace] *33683*  items=1 - Create beautiful slides on the web using a coding agent's frontend skills
- hypit-ai/hypit [skill] *32346* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *31948*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *29317*  items=1 - Skills Catalog for Codex
- eyaltoledano/claude-task-master [marketplace] *28602*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- vercel/ai [skill] *28368* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- getpaseo/paseo [skill] *27012*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- clockworklabs/SpacetimeDB [marketplace] *25582* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25124* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24664*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- HKUDS/AI-Trader [skill] *23478* ['product-stars'] items=1 - "AI-Trader: 100% Fully-Automated Agent-Native Trading"
- screenpipe/screenpipe [mcp-server] *22649*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- longbridge/gpui-kit [marketplace] *21933* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- greensock/gsap-skills [marketplace] *19508*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl
- windmill-labs/windmill [mcp-server] *18980*  items=1 - Run Windmill scripts and flows and manage jobs, schedules, resources and variabl
- Canner/WrenAI [skill] *18474* ['product-stars'] items=1 - GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL throug

## Random sample of 20 watch repos (of 535)
- kvoltmer/Audionaut [mcp-server] *279*  items=1 - Edit Audionaut multitrack projects: cut, fade, analyse, export. Requires the Aud reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- metabase/metabase [mcp-server] *50785*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- kushneryk/join.cloud [mcp-server] *64*  items=1 - Collaboration rooms for AI agents. Real-time messaging + standard git. reasons=['fails: pushed<=90d (141)', 'no corroborating signal'] src=['mcp-registry']
- tuannvm/mcp-trino [mcp-server] *126*  items=1 - MCP server for Trino distributed SQL query engine access reasons=['fails: pushed<=90d (156)'] src=['mcp-registry']
- thevseprod/humanizer-ru [marketplace] *53*  items=1 - Очеловечить текст нейросети: убирает длинное тире, канцелярит и штампы ChatGPT,  reasons=['no corroborating signal'] src=['topic']
- skyfiredao/dreampowers [skill] *77*  items=1 - A complete AI skill set for Chinese novel writing for opencode（opencode中文小说写作技能包 reasons=['fails: pushed<=90d (155)'] src=['topic']
- wgt19861219/godot-mcp-enhanced [mcp-server] *108*  items=1 - Enhanced Godot 4.5-4.7 MCP: headless+editor+bridge, secure GDScript sandbox, clo reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- patsnap/patent-literature-search-mcp [mcp-server] *88*  items=1 - Search 200M+ patents and 216M+ scientific papers using natural language and stru reasons=['fails: pushed<=90d (119)'] src=['mcp-registry']
- dillydog580/animate-roblox-characters [skill] *60*  items=1 - AI-driven Roblox R6/R15 animation skill for Codex and Claude, using authentic Bl reasons=['fails: pushed<=90d (142)'] src=['topic']
- trussary/vietnamese-language-skill [plugin] *108*  items=1 - Agent Skills that make Claude write Vietnamese a Vietnamese professional would a reasons=['fails: pushed<=90d (92)'] src=['code']
- jumodada/Drissionpage-MCP-Server [mcp-server] *481*  items=1 - Local browser automation for MCP clients powered by DrissionPage. reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- jihe520/MathModelAgent [skill] *6476*  items=1 - 🤖📐专为数学建模设计的 Agent & skills ,自动完成数学建模，生成一份完整的可以直接提交的论文。 An Agent Designed for Mat reasons=['fails: license (None)'] src=['topic']
- LeonChaoX/qinyan-academic-skills [skill] *1090*  items=1 - A curated, multilingual library of 182 installable AI agent skills for end-to-en reasons=['fails: pushed<=90d (136)'] src=['topic']
- Mindgard/ai-ide-skills [plugin] *64*  items=1 -  reasons=['fails: pushed<=90d (132)', 'fails: license (NOASSERTION)'] src=['code']
- jaredrhod/ai-memory-vault [skill] *761*  items=1 - Give your AI a real, persistent memory. The open-source system plus templates th reasons=['fails: pushed<=90d (95)'] src=['topic']
- SystemCraftsman/strimzi-kafka-cli [mcp-server] *91*  items=1 - Manage Apache Kafka on Kubernetes via Strimzi. Clusters, topics, users, connecto reasons=['fails: pushed<=90d (112)'] src=['mcp-registry']
- LeonardNJU/code-humanizer [skill] *112*  items=1 - humanizer, but for code — an agent skill that removes AI-generated code slop: du reasons=['fails: pushed<=90d (131)', 'no corroborating signal'] src=['topic']
- IngvarConsulting/unica [plugin] *288*  items=1 - Unica (Юника) — плагин для разработки на 1С:Предприятии в Claude Code, Codex, ZC reasons=['fails: license (NOASSERTION)'] src=['topic']
- joeyvansommeren/journey-mapper [skill] *94*  items=1 - Claude Code skill that scans a codebase and generates a self-contained HTML serv reasons=['fails: license (NOASSERTION)'] src=['topic']
- MIKOTOKAWAII25/local-ai-code-assistant [skill] *126*  items=1 - Local AI Coding Hub: Run Claude Models Offline in 2026 reasons=['no corroborating signal'] src=['topic']

## Errors
- graphql: HTTP 502 after 4 retries <html>
<head><title>502 Bad Gateway</title></head>
<body>
<center><h1>502 Bad
- broad verify subfolders chunk 9: no data None
- graphql: HTTP 502 after 4 retries <html>
<head><title>502 Bad Gateway</title></head>
<body>
<center><h1>502 Bad
- graphql chunk 10: no data None

## Rate limit
- REST calls this run (uncached): {"core": 129, "search": 42}; last seen: {"core": {"remaining": "4872", "limit": "5000"}, "search": {"remaining": "26", "limit": "30"}}
- GraphQL: 214 calls, cost 92, remaining 4864/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 4400; enriched this run: 41460