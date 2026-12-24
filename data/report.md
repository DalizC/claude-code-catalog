# Catalog report 2026-12-24
Mode: **token**; run time 1940s
Repos (deduped): 3766; flat entries before dedup: 32685

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 21652
- watch/mcp-server: 3234
- listed/plugin: 2272
- verified/mcp-server: 1615
- verified/skill: 516
- watch/skill: 474
- watch/marketplace: 453
- verified/marketplace: 411
- official/plugin: 374
- watch/plugin: 300
- watch/agent: 219
- new/skill: 191
- verified/collection: 179
- verified/plugin: 171
- new/marketplace: 170
- anthropic/plugin: 151
- new/plugin: 151
- verified/agent: 50
- new/agent: 28
- anthropic/marketplace: 14
- anthropic/collection: 4
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2187
- watch: 552
- new: 463
- official: 254
- listed: 161
- anthropic: 149

## Type AFTER dedup (items)
- mcp-server: 2230
- plugin: 1194
- skill: 831
- marketplace: 581
- collection: 120
- agent: 54

## Primary type AFTER dedup (repos)
- mcp-server: 1517
- plugin: 823
- skill: 770
- marketplace: 530
- collection: 85
- agent: 41

## Repos by discovery source family
- mcp-registry: 1699
- topic: 1463
- anthropic: 458
- anthropic-org: 189
- code: 165
- curated: 154
- marketplace-expansion: 36

## Flags (all tiers)
- product-stars: 264
- star-spike: 18
- star-anomaly: 2

## star-anomaly by tier
- new: 2

## Metadata gaps
- repos without metadata: 157
- reasons: {'unfetched': 155, 'repo not found': 2}

## MCP-only repos excluded: 55
- n8n-io/n8n *215227* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31309* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13856* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11467* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'flowchart'] - Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI
- mcp-use/mcp-use *11095* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *9203* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *7220* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/
- darkzOGx/youtube-automation-agent *5804* ['ai-agents', 'content-automation', 'content-creation', 'nodejs', 'video-generation'] - 🎬 Open-source, self-hosted AI agent that runs a YouTube channel end to end: rese
- jordan-gibbs/hyperresearch *5480* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *5320* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- duty1g/x64dbg-mcp-server *3041* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2227* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1684* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- chen9965/shift *1413* ['agent-harness', 'ai-agents', 'claude-code', 'codex', 'coding-agent'] - Open-source coding agent harness. Run competing patches in parallel, design test
- VikashLoomba/copilot-mcp *507* ['copilot', 'copilot-chat', 'mcp-server', 'modelcontextprotocol', 'vscode-extension'] - A VSCode extension that lets you find and install Agent Skills and MCP Apps to u

## Degradation
- registry complete: True (1043 pages, 104270 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 6; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 1043, "fetched": 104270, "kept": 102676, "dropped": 1594, "bad": 0, "complete": true, "excluded_remote_only": 41579, "excluded_low_signal": 34596, "fallback_merged": 0, "records": 1699, "attached_existing": 188, "new_repo": 1511, "remote_only": 0, "tiers": {"official": 29, "listed": 21, "verified": 1193, "new": 215, "watch": 241}}

## Top 20 by trend_7d
- Leonxlnx/cinetic +9370 (386.07%) ['star-spike']
- PopostAI/popost +7157 (238.96%) ['star-spike']
- morluto/rea +7100 (1.41%) []
- wrong-nebula/sculta +6720 (22.19%) ['product-stars']
- mattpocock/skills +6490 (1.85%) []
- debpalash/VoiceStudio +5674 (4.39%) ['product-stars']
- BitterSecurity/Decepticon +5044 (27.68%) ['star-spike', 'product-stars']
- nextlevelbuilder/ui-ux-pro-max-skill +4137 (2.51%) []
- DietrichGebert/ponytail +4093 (1.9%) []
- heygen-com/hyperframes +4083 (3.75%) []
- shanraisshan/claude-code-best-practice +3928 (5.49%) []
- obra/superpowers +3697 (1.09%) []
- fastrepl/anarlog +3659 (35.91%) ['star-spike', 'product-stars']
- affaan-m/ECC +3547 (1.09%) []
- sickn33/agentic-awesome-skills +3119 (6.04%) []
- kalil0321/reverse-api-engineer +3085 (53.13%) ['star-spike']
- doorlessai/explainer-video +3058 (107.56%) ['star-spike']
- Leonxlnx/taste-skill +2942 (2.26%) []
- pbakaus/impeccable +2834 (2.22%) []
- Graphify-Labs/graphify +2577 (1.59%) []

## Code search vs topic search
- repos found by code search: 165
- also in topic search: 8
- code-only: 148; tiers: {'verified': 73, 'watch': 53, 'new': 22}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *211385*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *160267*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *50517*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *42204*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38573*  items=1 - 
- anthropics/claude-code-action [collection] *10415*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10308*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7451*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5020*  items=1 - 
- anthropics/commerce-agents [marketplace] *3622*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *709*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *700*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *494*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *297*  items=1 - 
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
- mattpocock/skills [plugin] *356390*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *342991*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *113009*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *64361*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *31475* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20446* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11556*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10683*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6375* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5370*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4604*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4453*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3864*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3769*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3285*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2655*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2239*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2158*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2066*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- forcedotcom/sf-skills [plugin] *1796*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- microsoft/azure-skills [plugin] *1729*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1223*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1192*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *972*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *762*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *677*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *634*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *632*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *609*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *588*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *218967*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- pbakaus/impeccable [plugin] *130257*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- JuliusBrussee/caveman [plugin,skill] *128481*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,skill] *123986*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- KnowifyLab/Understand-Anything [plugin,skill] *97496*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin,skill] *87157*  items=3 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70903* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *68168*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *44193*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37686*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *36717*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31592*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29439*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28783*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19573*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12781*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11900*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9480*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5908* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5087* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4607*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- fabio-rovai/open-ontologies [plugin] *3566*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- giancarloerra/SocratiCode [plugin,mcp-server] *3401*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,agent] *3250*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- AgriciDaniel/claude-blog [plugin] *3206*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- AminForou/mcp-gsc [plugin] *2485*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- nizos/tdd-guard [plugin,collection] *2408*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- kenryu42/cc-safety-net [plugin,collection] *2280*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2146*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1986*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *509143*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *327567*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *223523* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *168806*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *164429*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- garrytan/gstack [agent] *145581*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- vercel/next.js [marketplace] *144002* ['product-stars'] items=1 - The React Framework
- debpalash/VoiceStudio [skill] *134828* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- Leonxlnx/taste-skill [marketplace] *133002*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- addyosmani/agent-skills [marketplace] *126531*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *124231*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- paperclipai/paperclip [skill,mcp-server] *124005*  items=2 - The open-source app everyone uses to manage agents at work
- tt-a1i/archify [skill,collection] *113748*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- nexu-io/open-design [marketplace] *113316*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *110412*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *110172*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99555* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- koala73/worldmonitor [skill,mcp-server] *96112* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- cheaper-inference/OmniRoute [skill] *95968*  items=1 - ~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models.
- storybookjs/storybook [marketplace] *92082* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- OpenMontageInc/OpenMontage [skill] *90722* ['product-stars'] items=1 - Create and edit videos with AI agents. OpenMontage is an open-source video produ
- career-ops-hq/career-ops [plugin,skill] *90335*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- cloudflare/security-audit-skill [skill] *89904*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *86582* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- ruvnet/ruflo [marketplace,mcp-server] *85083*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- rohitg00/ai-engineering-from-scratch [skill] *84017* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- blader/humanizer [marketplace] *83955*  items=1 - Agent skill that removes signs of AI-generated writing from text
- cathrynlavery/diagram-design [collection] *83822*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty
- headroomlabs-ai/headroom [marketplace] *82525*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- netdata/netdata [mcp-server] *82029*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188701*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *180730* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *93139*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *85637* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- ComposioHQ/awesome-claude-skills [skill] *82153*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- code-yeongyu/oh-my-openagent [skill] *71636* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *61642*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *57273* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51951*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *51102*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49289* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46932* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41747*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- Yeachan-Heo/oh-my-claudecode [marketplace] *41416*  items=1 - Teams-first Multi-agent orchestration for Claude Code
- openai/codex-plugin-cc [marketplace] *36146*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- hypit-ai/hypit [skill] *33389* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32484*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *30743*  items=1 - Skills Catalog for Codex
- getpaseo/paseo [skill] *28763*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- vercel/ai [skill] *28718* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- eyaltoledano/claude-task-master [marketplace] *28657*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- CapSoftware/Cap [mcp-server] *27042*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and 
- clockworklabs/SpacetimeDB [marketplace] *25627* ['product-stars'] items=1 - Development at the speed of light
- op7418/Humanizer-zh [skill] *25504*  items=1 - Humanizer 的汉化版本，Claude Code Skills，旨在消除文本中 AI 生成的痕迹。
- nocobase/nocobase [skill] *25364* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24869*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- longbridge/gpui-kit [marketplace] *23815* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- HKUDS/AI-Trader [skill] *23720* ['product-stars'] items=1 - "AI-Trader: 100% Fully-Automated Agent-Native Trading"
- screenpipe/screenpipe [mcp-server] *22846*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- greensock/gsap-skills [marketplace] *20378*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl

## Random sample of 20 watch repos (of 552)
- kody-hq/kody [mcp-server] *1115*  items=1 - Your agents' cloud for individuals and teams. Search, execute, packages, jobs, a reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- matlab/matlab-mcp-server [mcp-server] *1997*  items=1 - Connect AI coding agents to MATLAB. Run code, tests, and analysis via MCP. reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- kaijiabo/open-sunsama [mcp-server] *236*  items=1 - Daily planner: tasks, subtasks, time blocks, Ideas boards and synced calendar ev reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- srmorete/mobile-device-mcp [mcp-server] *60*  items=1 - Control iOS and Android devices with multi-device and seamless Native/WebView su reasons=['fails: pushed<=90d (143)'] src=['mcp-registry']
- haremank/nsfw-prompt [skill] *77*  items=1 - 成人 NSFW 图像提示词编译器（Grok L1–L5，Flux / Pony / Illustrious / NAI / SDXL / Z-Image / W reasons=['fails: pushed<=90d (112)'] src=['topic']
- DigitalArchivst/Open-Genealogy [skill] *112*  items=1 - Genealogical Research Assistant and AI tools for family historians. Compare reco reasons=['fails: license (NOASSERTION)'] src=['topic']
- taazkareem/clickup-mcp-server [mcp-server] *58*  items=1 - Premium AI integration. Tasks, lists, docs, folders, time. 50+ tools. Instant se reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- neo4j-contrib/mcp-neo4j [mcp-server] *1000*  items=4 - MCP server for Neo4j Aura Database Instance Manager. reasons=['fails: pushed<=90d (105)'] src=['mcp-registry']
- dillydog580/animate-roblox-characters [skill] *97*  items=1 - AI-driven Roblox R6/R15 animation skill for Codex and Claude, using authentic Bl reasons=['fails: pushed<=90d (162)'] src=['topic']
- NVIDIA-AI-IOT/inference_builder [plugin] *85*  items=1 - A tool for generating python inference pipeline reasons=['fails: pushed<=90d (162)'] src=['code']
- wandercom/kindex [mcp-server] *53*  items=1 - Persistent knowledge graph and MCP server for AI workflows with git-tracked proj reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Done-0/fuck-u-code [skill] *7313* ['product-stars'] items=1 - Legacy-Mess Detector – assess the “legacy-mess level” of your code and output a  reasons=['fails: pushed<=90d (107)'] src=['topic']
- yogsoth-ai/de-anthropocentric-research-engine [skill] *575*  items=1 - Give an AI a research direction: it runs literature synthesis, gap validation, h reasons=['fails: license (NOASSERTION)'] src=['topic']
- aicoincom/coinos-skills [plugin] *61*  items=1 - AiCoin crypto toolkit for AI agents — 40+ tools for real-time prices, K-lines, A reasons=['fails: pushed<=90d (116)'] src=['code']
- CapSoftware/Cap [mcp-server] *27042*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- aofp/yume [skill,agent] *155*  items=2 - Native desktop UI for Claude Code with orchestration, streaming, background agen reasons=['fails: license (NOASSERTION)'] src=['topic']
- SystemCraftsman/strimzi-kafka-cli [mcp-server] *93*  items=1 - Manage Apache Kafka on Kubernetes via Strimzi. Clusters, topics, users, connecto reasons=['fails: pushed<=90d (132)'] src=['mcp-registry']
- gokuscraper/free-oracle-arm-skill [skill] *114*  items=1 - AI agent skill for auto-grabbing Oracle Cloud Free Tier ARM instances. AI引导你自动抢甲 reasons=['fails: pushed<=90d (151)'] src=['topic']
- kerlos/pordee [plugin] *331*  items=1 - ตอบสั้นๆ ก็เข้าใจแบบพอดีๆ reasons=['fails: pushed<=90d (167)'] src=['topic']
- youichi-uda/godot-mcp-pro [mcp-server] *660*  items=1 - AI assistants work in the open Godot 4 editor: scenes, scripts, running and play reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 9: no data None

## Rate limit
- REST calls this run (uncached): {"core": 124, "search": 43}; last seen: {"core": {"remaining": "4878", "limit": "5000"}, "search": {"remaining": "28", "limit": "30"}}
- GraphQL: 227 calls, cost 107, remaining 4805/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 5349; enriched this run: 49451