# Catalog report 2026-12-19
Mode: **token**; run time 1696s
Repos (deduped): 3708; flat entries before dedup: 31244

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 20355
- watch/mcp-server: 3098
- listed/plugin: 2272
- verified/mcp-server: 1564
- verified/skill: 512
- watch/skill: 476
- watch/marketplace: 445
- verified/marketplace: 399
- official/plugin: 374
- watch/plugin: 287
- watch/agent: 255
- verified/collection: 192
- new/skill: 189
- new/marketplace: 181
- verified/plugin: 163
- new/plugin: 159
- anthropic/plugin: 150
- verified/agent: 56
- new/agent: 38
- anthropic/marketplace: 15
- watch/collection: 5
- anthropic/collection: 4
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2137
- watch: 558
- new: 450
- official: 254
- listed: 161
- anthropic: 148

## Type AFTER dedup (items)
- mcp-server: 2171
- plugin: 1194
- skill: 828
- marketplace: 574
- collection: 123
- agent: 57

## Primary type AFTER dedup (repos)
- mcp-server: 1470
- plugin: 817
- skill: 768
- marketplace: 521
- collection: 88
- agent: 44

## Repos by discovery source family
- mcp-registry: 1641
- topic: 1459
- anthropic: 458
- anthropic-org: 188
- code: 159
- curated: 157
- marketplace-expansion: 34

## Flags (all tiers)
- product-stars: 265
- star-spike: 14
- star-anomaly: 1

## star-anomaly by tier
- new: 1

## Metadata gaps
- repos without metadata: 155
- reasons: {'unfetched': 154, 'repo not found': 1}

## MCP-only repos excluded: 54
- n8n-io/n8n *214619* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31237* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13801* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11332* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'flowchart'] - Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI
- mcp-use/mcp-use *11080* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *8999* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *7121* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/
- jordan-gibbs/hyperresearch *5353* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *5135* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- duty1g/x64dbg-mcp-server *3002* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2227* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1635* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- study8677/repobrain *1374* ['claude-code', 'codex-cli', 'developer-tools', 'mcp-server', 'windsurf'] - Local code context for AI coding agents. Trace HTTP, gRPC and event dependencies
- VikashLoomba/copilot-mcp *506* ['copilot', 'copilot-chat', 'mcp-server', 'modelcontextprotocol', 'vscode-extension'] - A VSCode extension that lets you find and install Agent Skills and MCP Apps to u
- raysonmeng/agent-bridge *450* ['agent-collaboration', 'claude-code', 'cli', 'codex', 'developer-tools'] - A local bridge for bidirectional collaboration between Claude Code and Codex. 连接

## Degradation
- registry complete: True (983 pages, 98200 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 5; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 983, "fetched": 98200, "kept": 96730, "dropped": 1470, "bad": 0, "complete": true, "excluded_remote_only": 38416, "excluded_low_signal": 33297, "fallback_merged": 0, "records": 1641, "attached_existing": 177, "new_repo": 1464, "remote_only": 0, "tiers": {"official": 28, "listed": 21, "verified": 1144, "new": 203, "watch": 245}}

## Top 20 by trend_7d
- wrong-nebula/sculta +13856 (74.43%) ['star-spike', 'product-stars']
- heygen-com/hyperframes +11425 (11.56%) []
- BitterSecurity/Decepticon +9010 (81.28%) ['star-spike', 'product-stars']
- morluto/rea +7302 (1.47%) []
- mattpocock/skills +7100 (2.06%) []
- DietrichGebert/ponytail +6540 (3.12%) []
- mksglu/context-mode +5554 (15.0%) []
- tt-a1i/archify +4137 (3.83%) []
- obra/superpowers +4001 (1.19%) []
- hindsightai/hindsight +3913 (5.51%) ['product-stars']
- shanraisshan/claude-code-best-practice +3895 (5.58%) []
- cloudflare/security-audit-skill +3359 (3.93%) []
- affaan-m/ECC +3337 (1.04%) []
- cursor/plugins +2878 (12.31%) []
- nextlevelbuilder/ui-ux-pro-max-skill +2724 (1.67%) []
- pbakaus/impeccable +2696 (2.15%) []
- Leonxlnx/taste-skill +2670 (2.08%) []
- blader/humanizer +2573 (3.23%) []
- koala73/worldmonitor +2566 (2.76%) ['product-stars']
- Graphify-Labs/graphify +2540 (1.59%) []

## Code search vs topic search
- repos found by code search: 159
- also in topic search: 10
- code-only: 139; tiers: {'anthropic': 1, 'verified': 68, 'watch': 51, 'new': 19}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *209595*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *159652*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *50191*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *41979*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38441*  items=1 - 
- anthropics/claude-code-action [collection] *10380*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10275*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7403*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5016*  items=1 - 
- anthropics/commerce-agents [marketplace] *3608*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *702*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *687*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *483*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *294*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *216*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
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
- mattpocock/skills [plugin] *352237*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *340527*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *110236*  items=4 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *63942*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *31150* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20332* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11530*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10652*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6370* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5349*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4524*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4426*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3845*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3739*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3270*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2644*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2194*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2143*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2054*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- forcedotcom/sf-skills [plugin] *1778*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- microsoft/azure-skills [plugin] *1720*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1221*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1175*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *967*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *752*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *672*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *634*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *625*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *600*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *586*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *216146*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- pbakaus/impeccable [plugin] *128215*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- JuliusBrussee/caveman [plugin,skill] *127526*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,skill] *123376*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- KnowifyLab/Understand-Anything [plugin,skill] *96976*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin] *85722*  items=1 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70696* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *67117*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *42592*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37623*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *36241*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31420*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29418*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28610*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19531*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12746*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11826*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9473*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5904* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5084* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4590*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- giancarloerra/SocratiCode [plugin,mcp-server] *3402*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- fabio-rovai/open-ontologies [plugin] *3259*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- Chachamaru127/claude-code-harness [plugin,agent] *3248*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- AgriciDaniel/claude-blog [plugin] *3153*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- AminForou/mcp-gsc [plugin] *2437*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- nizos/tdd-guard [plugin,collection] *2412*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- kenryu42/cc-safety-net [plugin,collection] *2259*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2101*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1985*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *504124*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *324772*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *221767* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *165423*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *162520*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- garrytan/gstack [agent] *144893*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- vercel/next.js [marketplace] *144059* ['product-stars'] items=1 - The React Framework
- Leonxlnx/taste-skill [marketplace] *131084*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- debpalash/VoiceStudio [skill] *129941* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- addyosmani/agent-skills [marketplace] *125664*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *123867*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- paperclipai/paperclip [skill,mcp-server] *122970*  items=2 - The open-source app everyone uses to manage agents at work
- nexu-io/open-design [marketplace] *112745*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- tt-a1i/archify [skill,collection] *112194*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- D4Vinci/Scrapling [mcp-server] *109889*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *107736*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99510* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- koala73/worldmonitor [skill,mcp-server] *95629* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- cheaper-inference/OmniRoute [skill] *94899*  items=1 - ~11.8B free tokens a month. 516 providers, 78 with free access. 304 free models.
- storybookjs/storybook [marketplace] *91994* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- OpenMontageInc/OpenMontage [skill] *89556* ['product-stars'] items=1 - Create and edit videos with AI agents. OpenMontage is an open-source video produ
- career-ops-hq/career-ops [plugin,skill] *89395*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- cloudflare/security-audit-skill [skill] *88830*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *85537* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- ruvnet/ruflo [marketplace,mcp-server] *84702*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- rohitg00/ai-engineering-from-scratch [skill] *83616* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- cathrynlavery/diagram-design [collection] *82894*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty
- headroomlabs-ai/headroom [marketplace] *82290*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- blader/humanizer [marketplace] *82228*  items=1 - Agent skill that removes signs of AI-generated writing from text
- netdata/netdata [mcp-server] *81945*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188610*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *180337* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *93004*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *85412* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- ComposioHQ/awesome-claude-skills [skill] *81876*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- code-yeongyu/oh-my-openagent [skill] *71582* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [plugin] *61132*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *56999* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51899*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *51004*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49225* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46932* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41627*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- openai/codex-plugin-cc [marketplace] *36024*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- zarazhangrui/frontend-slides [marketplace] *34747*  items=1 - Create beautiful slides on the web using a coding agent's frontend skills
- hypit-ai/hypit [skill] *33110* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32365*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *30475*  items=1 - Skills Catalog for Codex
- vercel/ai [skill] *28642* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- eyaltoledano/claude-task-master [marketplace] *28637*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- getpaseo/paseo [skill] *28411*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- CapSoftware/Cap [mcp-server] *26786*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and 
- clockworklabs/SpacetimeDB [marketplace] *25617* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25309* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24820*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- HKUDS/AI-Trader [skill] *23660* ['product-stars'] items=1 - "AI-Trader: 100% Fully-Automated Agent-Native Trading"
- longbridge/gpui-kit [marketplace] *23472* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- screenpipe/screenpipe [mcp-server] *22805*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- greensock/gsap-skills [marketplace] *20141*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl
- tanweai/pua [marketplace] *20013* ['product-stars'] items=1 - 你是一个曾经被寄予厚望的 P8 级工程师。Anthropic 当初给你定级的时候，对你的期望是很高的。 一个agent使用的高能动性的skill。 Your A

## Random sample of 20 watch repos (of 558)
- jordanburke/microsoft-todo-mcp-server [mcp-server] *124*  items=1 - Microsoft To Do via Graph — task lists, tasks, checklist items and reminders. reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- marcimastro98/Xenon [mcp-server] *152*  items=1 - Widgets, themes and animated backgrounds for the Xenon dashboard: SDK, install,  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- jmrplens/libgen-mcp [mcp-server] *54*  items=1 - Federated search of books and papers, formatted citations, open-access retrieval reasons=['no corroborating signal'] src=['mcp-registry']
- screenpipe/screenpipe [mcp-server] *22805*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- jgsystemsconsulting/jgs-se-knowledge-packs [marketplace] *80*  items=1 - 65 open systems-engineering knowledge packs + 5 signposts + /se orchestrator (71 reasons=['fails: license (NOASSERTION)', 'no corroborating signal'] src=['topic']
- aaaronmiller/create-viral-content [skill] *111*  items=1 - Agent Skill for viral social content that reads as human: hooks, titles, thumbna reasons=['fails: license (None)'] src=['topic']
- smith-horn/skillsmith [mcp-server] *79*  items=1 - Share agent skills across your team, scan them for risk, and track what's actual reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- mholzen/workflowy [mcp-server] *74*  items=1 - Create, update, complete nodes, search & replace with regex and dry run, usage r reasons=['fails: pushed<=90d (126)'] src=['mcp-registry']
- DigitalArchivst/Open-Genealogy [skill] *108*  items=1 - Genealogical Research Assistant and AI tools for family historians. Compare reco reasons=['fails: license (NOASSERTION)'] src=['topic']
- companyjupiter/quarkify [plugin] *94*  items=1 - Divide mercilessly into hierarchical planes, and the truth will be visible. That reasons=['fails: pushed<=90d (114)'] src=['code']
- houtini-ai/seo-audit [mcp-server] *113*  items=1 - Technical SEO in Claude: GSC + crawl + DataForSEO - audit, portfolio, market siz reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Done-0/fuck-u-code [skill] *7318* ['product-stars'] items=1 - Legacy-Mess Detector – assess the “legacy-mess level” of your code and output a  reasons=['fails: pushed<=90d (102)'] src=['topic']
- LeonChaoX/qinyan-academic-skills [skill] *1109*  items=1 - A curated, multilingual library of 182 installable AI agent skills for end-to-en reasons=['fails: pushed<=90d (151)'] src=['topic']
- nwiizo/oi-owarasero [plugin] *127*  items=1 - 止まった場面を責めずに振り返り、見えていなかった前提と次の一歩を見つけるClaude Code / Codex向け対話型Agent Skill reasons=['no corroborating signal'] src=['code']
- jsdelivr/globalping-mcp-server [mcp-server] *71*  items=1 - Interact with a global network measurement platform.Run network commands from an reasons=['fails: license (None)'] src=['mcp-registry']
- Ar9av/PaperOrchestra [skill] *847*  items=1 - An automated AI research-paper writer based off Google's PaperOrchestra paper's  reasons=['fails: license (NOASSERTION)'] src=['topic']
- SonarSource/sonarqube-mcp-server [mcp-server] *703*  items=1 - Analyze code quality and security with SonarQube Server or Cloud directly in AI  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- LeonardNJU/code-humanizer [skill] *118*  items=1 - humanizer, but for code — an agent skill that removes AI-generated code slop: du reasons=['fails: pushed<=90d (146)'] src=['topic']
- kerlos/pordee [plugin] *331*  items=1 - ตอบสั้นๆ ก็เข้าใจแบบพอดีๆ reasons=['fails: pushed<=90d (162)'] src=['topic']
- vouchdev/vouch [mcp-server] *69*  items=1 - Git-native, review-gated knowledge base for LLM agents. Cited retrieval, audited reasons=['fails: pushed<=90d (118)'] src=['mcp-registry']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 9: no data None

## Rate limit
- REST calls this run (uncached): {"core": 155, "search": 43}; last seen: {"core": {"remaining": "4851", "limit": "5000"}, "search": {"remaining": "29", "limit": "30"}}
- GraphQL: 205 calls, cost 84, remaining 4964/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 5177; enriched this run: 47705