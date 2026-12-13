# Catalog report 2026-12-13
Mode: **token**; run time 1530s
Repos (deduped): 3621; flat entries before dedup: 29049

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 18297
- watch/mcp-server: 3039
- listed/plugin: 2280
- verified/mcp-server: 1505
- verified/skill: 515
- watch/skill: 478
- watch/marketplace: 444
- verified/marketplace: 385
- official/plugin: 374
- watch/plugin: 285
- watch/agent: 254
- verified/collection: 194
- new/skill: 176
- new/marketplace: 175
- verified/plugin: 162
- new/plugin: 161
- anthropic/plugin: 150
- verified/agent: 55
- new/agent: 41
- anthropic/marketplace: 14
- anthropic/collection: 4
- watch/collection: 3
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2084
- watch: 548
- new: 424
- official: 254
- listed: 163
- anthropic: 148

## Type AFTER dedup (items)
- mcp-server: 2080
- plugin: 1204
- skill: 825
- marketplace: 557
- collection: 122
- agent: 57

## Primary type AFTER dedup (repos)
- mcp-server: 1397
- plugin: 823
- skill: 765
- marketplace: 504
- collection: 88
- agent: 44

## Repos by discovery source family
- mcp-registry: 1568
- topic: 1433
- anthropic: 460
- anthropic-org: 188
- code: 170
- curated: 156
- marketplace-expansion: 34

## Flags (all tiers)
- product-stars: 256
- star-spike: 10
- star-anomaly: 3

## star-anomaly by tier
- new: 3

## Metadata gaps
- repos without metadata: 155
- reasons: {'unfetched': 154, 'repo not found': 1}

## MCP-only repos excluded: 57
- n8n-io/n8n *213988* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31160* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13743* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11260* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'claude-code'] - Agent skill that turns natural language, code, Terraform/K8s, SQL, OpenAPI, Asyn
- mcp-use/mcp-use *11069* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- droidrun/mobilerun *10269* ['ai-agents', 'android', 'android-automation', 'mobile-automation', 'mobile-use'] - Automate your mobile devices with natural language commands - an LLM agnostic mo
- qybaihe/bla *8739* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *6985* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/
- jordan-gibbs/hyperresearch *5329* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *4980* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- stickerdaniel/linkedin-mcp-server *4471* ['linkedin', 'linkedin-scraper', 'mcp', 'mcp-server', 'linkedin-mcp'] - Open-source MCP server for LinkedIn. Give any MCP-compatible AI agent access to 
- duty1g/x64dbg-mcp-server *2980* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2225* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1568* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- study8677/repobrain *1364* ['claude-code', 'codex-cli', 'developer-tools', 'mcp-server', 'windsurf'] - Local code context for AI coding agents. Trace HTTP, gRPC and event dependencies

## Degradation
- registry complete: True (909 pages, 90882 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 5; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 909, "fetched": 90882, "kept": 89549, "dropped": 1333, "bad": 0, "complete": true, "excluded_remote_only": 34817, "excluded_low_signal": 31891, "fallback_merged": 0, "records": 1568, "attached_existing": 176, "new_repo": 1392, "remote_only": 0, "tiers": {"official": 28, "listed": 20, "verified": 1103, "new": 186, "watch": 231}}

## Top 20 by trend_7d
- morluto/rea +6984 (1.42%) []
- hindsightai/hindsight +6919 (10.62%) ['product-stars']
- DietrichGebert/ponytail +5306 (2.58%) []
- tt-a1i/archify +5226 (5.03%) []
- mattpocock/skills +5144 (1.51%) []
- affaan-m/ECC +4712 (1.49%) []
- heygen-com/hyperframes +3865 (4.01%) []
- cloudflare/security-audit-skill +3833 (4.64%) []
- BitterSecurity/Decepticon +3832 (51.16%) ['star-spike', 'product-stars']
- obra/superpowers +3536 (1.06%) []
- nextlevelbuilder/ui-ux-pro-max-skill +3507 (2.2%) []
- pbakaus/impeccable +3235 (2.64%) []
- mksglu/context-mode +3194 (9.16%) []
- lemomo-ai/lemo-opuscar +3031 (11.66%) []
- heydamir/unslop +2969 (11.15%) []
- Graphify-Labs/graphify +2847 (1.81%) []
- mvanhorn/last30days-skill +2790 (3.44%) []
- Leonxlnx/taste-skill +2702 (2.14%) []
- anthropics/skills +2667 (1.3%) []
- blader/humanizer +2581 (3.33%) []

## Code search vs topic search
- repos found by code search: 170
- also in topic search: 8
- code-only: 149; tiers: {'verified': 77, 'watch': 53, 'new': 19}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *207506*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *159113*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *49738*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *41820*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *37976*  items=1 - 
- anthropics/claude-code-action [collection] *10300*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10237*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7342*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5011*  items=1 - 
- anthropics/commerce-agents [marketplace] *3589*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *693*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *678*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *476*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *291*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *210*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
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
- mattpocock/skills [plugin] *345784*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *336950*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *100181*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *63507*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *30433* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20213* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11500*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10598*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6363* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5329*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4444*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4402*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3812*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3666*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3238*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2624*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2155*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,marketplace,mcp-server] *2133*  items=4 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2043*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- microsoft/azure-skills [plugin] *1710*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- forcedotcom/sf-skills [plugin] *1585*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1215*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1142*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *965*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *737*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *668*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *632*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *615*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *593*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *584*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *210831*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- JuliusBrussee/caveman [plugin,skill] *126427*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- pbakaus/impeccable [plugin] *125852*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- thedotmack/claude-mem [plugin,skill] *122731*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- Egonex-AI/Understand-Anything [plugin,skill] *96287*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin] *83922*  items=1 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70416* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *66003*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *38067*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37525*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *35633*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31216*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29373*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28302*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19467*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12679*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11726*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9458*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5893* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5083* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4567*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- giancarloerra/SocratiCode [plugin,mcp-server] *3402*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,agent] *3243*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- fabio-rovai/open-ontologies [plugin] *3236*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- AgriciDaniel/claude-blog [plugin] *3079*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- nizos/tdd-guard [plugin,collection] *2400*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- AminForou/mcp-gsc [plugin] *2390*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- kenryu42/cc-safety-net [plugin,collection] *2227*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2028*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1979*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *497644*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *321947*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *219833* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *163043*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *160330*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- vercel/next.js [marketplace] *144011* ['product-stars'] items=1 - The React Framework
- garrytan/gstack [agent] *143806*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- Leonxlnx/taste-skill [marketplace] *128757*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- addyosmani/agent-skills [marketplace] *124415*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *123337*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- paperclipai/paperclip [skill,mcp-server] *121375*  items=2 - The open-source app everyone uses to manage agents at work
- nexu-io/open-design [marketplace] *112083*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *109208*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- tt-a1i/archify [skill,collection] *109125*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- ruvnet/RuView [marketplace] *107188*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99484* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- cheaper-inference/OmniRoute [skill] *93757*  items=1 - ~11.8B free tokens a month. 423 providers, 66 with free access. 284 free models.
- koala73/worldmonitor [skill,mcp-server] *93640* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- storybookjs/storybook [marketplace] *91937* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- career-ops-hq/career-ops [plugin,skill] *88148*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- OpenMontageInc/OpenMontage [skill] *87247*  items=1 - World's first open-source, agentic video production system. 12 production pipeli
- cloudflare/security-audit-skill [skill] *86418*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *84202* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- ruvnet/ruflo [marketplace,mcp-server] *84196*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- rohitg00/ai-engineering-from-scratch [skill] *83117* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- headroomlabs-ai/headroom [marketplace] *81989*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- netdata/netdata [mcp-server] *81887*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano
- cathrynlavery/diagram-design [collection] *81764*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty
- shareAI-lab/learn-claude-code [collection] *81618*  items=1 - A really interesting analysis of how coding agents like Claude Code are designed
- ComposioHQ/awesome-claude-skills [skill] *81548*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188478*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *179919* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *92799*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *85131* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- code-yeongyu/oh-my-openagent [skill] *71503* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [plugin] *60565*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *56602* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51833*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *50911*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49156* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46937* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41532*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- openai/codex-plugin-cc [marketplace] *35887*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- zarazhangrui/frontend-slides [marketplace] *34381*  items=1 - Create beautiful slides on the web using a coding agent's frontend skills
- hypit-ai/hypit [skill] *33166* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32167*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *29509*  items=1 - Skills Catalog for Codex
- eyaltoledano/claude-task-master [marketplace] *28618*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- vercel/ai [skill] *28527* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- getpaseo/paseo [skill] *27938*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- clockworklabs/SpacetimeDB [marketplace] *25594* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25256* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24757*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- screenpipe/screenpipe [mcp-server] *22759*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- longbridge/gpui-kit [marketplace] *22360* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- tanweai/pua [marketplace] *19988* ['product-stars'] items=1 - 你是一个曾经被寄予厚望的 P8 级工程师。Anthropic 当初给你定级的时候，对你的期望是很高的。 一个agent使用的高能动性的skill。 Your A
- greensock/gsap-skills [marketplace] *19878*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl
- windmill-labs/windmill [mcp-server] *19081*  items=1 - Run Windmill scripts and flows and manage jobs, schedules, resources and variabl
- Canner/WrenAI [skill] *18536* ['product-stars'] items=1 - GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL throug
- architecture-decision-record/architecture-decision-record [skill] *17643* ['product-stars'] items=1 - Architecture decision record (ADR) examples for software planning, IT leadership

## Random sample of 20 watch repos (of 548)
- jordanburke/microsoft-todo-mcp-server [mcp-server] *123*  items=1 - Microsoft To Do via Graph — task lists, tasks, checklist items and reminders. reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- marckohlbrugge/sessy [mcp-server] *946*  items=1 - Read-only Amazon SES observability: search events, inspect bounces, pull deliver reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- jmrplens/libgen-mcp [mcp-server] *53*  items=1 - Federated search of books and papers, formatted citations, open-access retrieval reasons=['no corroborating signal'] src=['mcp-registry']
- shibayu36/slack-explorer-mcp [mcp-server] *50*  items=1 - MCP server specialized in retrieving information from Slack messages and threads reasons=['no corroborating signal'] src=['mcp-registry']
- DigitalArchivst/Open-Genealogy [skill] *103*  items=1 - Genealogical Research Assistant and AI tools for family historians. Compare reco reasons=['fails: license (NOASSERTION)'] src=['topic']
- the-omics-os/lobster [marketplace,mcp-server] *160*  items=2 - The self-evolving agentic framework for bioinformatics reasons=['fails: license (NOASSERTION)'] src=['mcp-registry', 'topic']
- stefanoamorelli/fred-mcp-server [mcp-server] *136*  items=1 - Federal Reserve Economic Data (FRED) MCP Server - Access all 800,000+ economic t reasons=['fails: pushed<=90d (112)'] src=['mcp-registry']
- mozilla/firefox-mcp [mcp-server] *672*  items=2 - Control and debug Firefox: navigate, fill forms, inspect network and console, pr reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- ara-mkr/Wonder-Pill [skill] *136*  items=1 - A Claude skill that turns brainstorming into an interactive mind map of inverted reasons=['fails: pushed<=90d (101)'] src=['topic']
- companyjupiter/quarkify [plugin] *94*  items=1 - Divide mercilessly into hierarchical planes, and the truth will be visible. That reasons=['fails: pushed<=90d (108)'] src=['code']
- hypequery/hypequery [mcp-server] *109*  items=1 - Governed ClickHouse analytics for agents: named datasets and metrics as tools, n reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Done-0/fuck-u-code [skill] *7312* ['product-stars'] items=1 - Legacy-Mess Detector – assess the “legacy-mess level” of your code and output a  reasons=['fails: pushed<=90d (96)'] src=['topic']
- op7418/guizang-material-illustration [skill] *1318*  items=1 - 归藏的材质插画 skill：生成带字解释图、图表美化和参考辅助配图。 reasons=['fails: pushed<=90d (158)', 'fails: license (None)'] src=['topic']
- aicoincom/coinos-skills [plugin] *60*  items=1 - AiCoin crypto toolkit for AI agents — 40+ tools for real-time prices, K-lines, A reasons=['fails: pushed<=90d (105)'] src=['code']
- Ar9av/PaperOrchestra [skill] *836*  items=1 - An automated AI research-paper writer based off Google's PaperOrchestra paper's  reasons=['fails: license (NOASSERTION)'] src=['topic']
- RollingGo-AI/RollingGo-hotel-MCP-CN [mcp-server] *74*  items=1 - RollingGo Hotel Booking MCP Server (国内中文版) reasons=['no corroborating signal'] src=['mcp-registry']
- oil-oil/oil-subtitle [skill] *139*  items=1 - Subtitle skill for Claude Code & Codex: transcribe, proofread and burn subtitles reasons=['fails: license (None)'] src=['topic']
- ferdinandobons/brand-docs [plugin] *316*  items=1 - BrandDocs is a set of agent skills that learn your existing Word, PowerPoint and reasons=['fails: pushed<=90d (155)'] src=['topic']
- yokingma/one-search-mcp [mcp-server] *149*  items=1 - Web search, URL discovery, scraping & extraction with agent-browser and search p reasons=['fails: pushed<=90d (135)'] src=['mcp-registry']
- ComPDFKit/compdf-skills [skill] *111*  items=1 - ComPDF Skills are AI-agent-ready PDF processing skills for Claude Code, Cursor,  reasons=['fails: pushed<=90d (122)', 'fails: license (None)'] src=['topic']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 8: no data None

## Rate limit
- REST calls this run (uncached): {"core": 116, "search": 43}; last seen: {"core": {"remaining": "4884", "limit": "5000"}, "search": {"remaining": "6", "limit": "30"}}
- GraphQL: 197 calls, cost 86, remaining 4834/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 4840; enriched this run: 45349