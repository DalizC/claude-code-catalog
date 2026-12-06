# Catalog report 2026-12-06
Mode: **token**; run time 1390s
Repos (deduped): 3534; flat entries before dedup: 26850

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 16307
- watch/mcp-server: 2929
- listed/plugin: 2280
- verified/mcp-server: 1448
- verified/skill: 506
- watch/skill: 474
- watch/marketplace: 430
- verified/marketplace: 385
- official/plugin: 374
- watch/plugin: 291
- watch/agent: 249
- verified/collection: 193
- verified/plugin: 172
- new/marketplace: 171
- new/skill: 169
- anthropic/plugin: 150
- new/plugin: 145
- verified/agent: 57
- new/agent: 41
- anthropic/marketplace: 14
- anthropic/collection: 4
- watch/collection: 3
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2041
- watch: 541
- new: 384
- official: 254
- listed: 166
- anthropic: 148

## Type AFTER dedup (items)
- mcp-server: 1994
- plugin: 1208
- skill: 807
- marketplace: 554
- collection: 122
- agent: 59

## Primary type AFTER dedup (repos)
- mcp-server: 1327
- plugin: 831
- skill: 747
- marketplace: 494
- collection: 89
- agent: 46

## Repos by discovery source family
- mcp-registry: 1496
- topic: 1403
- anthropic: 463
- anthropic-org: 188
- code: 181
- curated: 155
- marketplace-expansion: 37

## Flags (all tiers)
- product-stars: 249
- star-spike: 11

## star-anomaly by tier
- none: 0

## Metadata gaps
- repos without metadata: 155
- reasons: {'unfetched': 154, 'repo not found': 1}

## MCP-only repos excluded: 57
- n8n-io/n8n *213221* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31078* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- rocketride-org/rocketride-server *19922* ['cpp', 'mcp', 'vscode-extension', 'agent-framework', 'agent-harness'] - RocketRide is an open source AI meta-harness with the only enterprise-grade runt
- mrexodia/ida-pro-mcp *13701* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11135* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'claude-code'] - Agent skill that turns natural language, code, Terraform/K8s, SQL, OpenAPI, Asyn
- mcp-use/mcp-use *11052* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *8343* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- Marker-Inc-Korea/AutoRAG *6568* ['document-parser', 'embeddings', 'llm', 'open-source', 'rag'] - Your Personal Librarian Agent. Ask anything on your computer, organize files, re
- jordan-gibbs/hyperresearch *5250* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *4851* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - Claude、Codex、反重力、Deepseek 最强逆向工具插件（无限五代） 求 Star 收藏 ⭐欢迎大家提交项目的改进
- stickerdaniel/linkedin-mcp-server *4405* ['linkedin', 'linkedin-scraper', 'mcp', 'mcp-server', 'linkedin-mcp'] - Open-source MCP server for LinkedIn. Give any MCP-compatible AI agent access to 
- taylorwilsdon/google_workspace_mcp *3632* ['ai', 'gmail', 'google-calendar', 'google-workspace', 'llm'] - Control Gmail, Google Calendar, Docs, Sheets, Slides, Chat, Forms, Tasks, Search
- duty1g/x64dbg-mcp-server *2956* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2218* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1444* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia

## Degradation
- registry complete: True (839 pages, 83856 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 1 (secondary rate limit: 1); retries: 5; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 839, "fetched": 83856, "kept": 82610, "dropped": 1246, "bad": 0, "complete": true, "excluded_remote_only": 31370, "excluded_low_signal": 30556, "fallback_merged": 0, "records": 1496, "attached_existing": 174, "new_repo": 1322, "remote_only": 0, "tiers": {"official": 28, "listed": 20, "verified": 1057, "new": 167, "watch": 224}}

## Top 20 by trend_7d
- morluto/rea +8235 (1.71%) []
- elementalsouls/Claude-BugHunter +8069 (29.3%) ['star-spike']
- mattpocock/skills +5702 (1.7%) []
- firecrawl/firecrawl +4876 (2.3%) ['product-stars']
- Nutlope/hallmark +4826 (7.71%) []
- affaan-m/ECC +4641 (1.48%) []
- DietrichGebert/ponytail +4600 (2.29%) []
- cathrynlavery/diagram-design +4587 (6.11%) []
- janestreet/agent_skills +4586 (37.55%) ['star-spike']
- mvanhorn/last30days-skill +4171 (5.42%) []
- zhouxiaoka/autoclip +4159 (22.79%) []
- obra/superpowers +4147 (1.26%) []
- heygen-com/hyperframes +4117 (4.47%) []
- pbakaus/impeccable +4005 (3.38%) []
- nextlevelbuilder/ui-ux-pro-max-skill +3901 (2.51%) []
- debpalash/VoiceStudio +3697 (3.08%) ['product-stars']
- HKUDS/CLI-Anything +3648 (5.39%) ['product-stars']
- lemomo-ai/lemo-opuscar +3478 (15.45%) []
- heydamir/unslop +3409 (14.69%) []
- Leonxlnx/taste-skill +3337 (2.72%) []

## Code search vs topic search
- repos found by code search: 181
- also in topic search: 9
- code-only: 160; tiers: {'verified': 84, 'watch': 55, 'new': 21}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *204839*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *158254*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *49248*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *41695*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *37647*  items=1 - 
- anthropics/claude-code-action [collection] *10214*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10181*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7279*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *4983*  items=1 - 
- anthropics/commerce-agents [marketplace] *3572*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *676*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *674*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *472*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *287*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *195*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
- anthropics/claude-tag-plugins [marketplace] *81*  items=1 - Plugins that connect Claude Tag to common SaaS services, plus charting and confi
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
- mattpocock/skills [plugin] *340640*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *333414*  items=4 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *96316*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *61062*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *29265* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *19915* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11476*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10538*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6354* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5301*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4356*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4303*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3773*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3606*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3202*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2429*  items=4 - Figma design platform integration. Access design files, extract component inform
- stripe/ai [plugin,mcp-server] *2115*  items=3 - Stripe development plugin for Claude
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2099*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- MicrosoftDocs/mcp [plugin,mcp-server] *2034*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- microsoft/azure-skills [plugin] *1693*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- forcedotcom/sf-skills [plugin] *1213*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1205*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1117*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *957*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *704*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *663*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *628*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *607*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *586*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *582*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *205525*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- JuliusBrussee/caveman [plugin,skill] *125112*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- pbakaus/impeccable [plugin] *122617*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- thedotmack/claude-mem [plugin,skill] *121898*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- Egonex-AI/Understand-Anything [plugin,skill] *95571*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin] *81132*  items=1 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70104* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *64604*  items=3 - coreyhaines31
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37371*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- mksglu/context-mode [plugin] *34873*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- AgriciDaniel/claude-seo [plugin] *34824*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *30956*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29348*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28044*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19393*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12612*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11529*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9432*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5883* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5080* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4544*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- giancarloerra/SocratiCode [plugin,mcp-server] *3392*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,agent] *3238*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- fabio-rovai/open-ontologies [plugin] *3195*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- AgriciDaniel/claude-blog [plugin] *2998*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- nizos/tdd-guard [plugin,collection] *2396*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- AminForou/mcp-gsc [plugin] *2348*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- kenryu42/cc-safety-net [plugin,collection] *2181*  items=3 - Block destructive git and filesystem commands before execution
- severity1/claude-code-prompt-improver [plugin] *1979*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p
- aklofas/kicad-happy [plugin,skill] *1866*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *490660*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *317235*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *217308* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *159536*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *157483*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- vercel/next.js [marketplace] *143968* ['product-stars'] items=1 - The React Framework
- garrytan/gstack [agent] *142628*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- Leonxlnx/taste-skill [marketplace] *126055*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- debpalash/VoiceStudio [skill] *123625* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- addyosmani/agent-skills [marketplace] *122910*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *122844*  items=1 - Browser agents and stealth cloud browsers for AI: run web tasks, fill forms, ext
- paperclipai/paperclip [skill,mcp-server] *119783*  items=2 - The open-source app everyone uses to manage agents at work
- nexu-io/open-design [marketplace] *111196*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *108197*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *106244*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- tt-a1i/archify [skill,collection] *103899*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- cheaper-inference/OmniRoute [skill] *92454*  items=1 - OmniRoute is a free, open-source (MIT) AI gateway: one OpenAI-compatible endpoin
- storybookjs/storybook [marketplace] *91895* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- koala73/worldmonitor [skill,mcp-server] *91528* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- career-ops-hq/career-ops [plugin,skill] *86639*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- OpenMontageInc/OpenMontage [skill] *85759*  items=1 - World's first open-source, agentic video production system. 12 production pipeli
- ruvnet/ruflo [marketplace,mcp-server] *82912*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- hugohe3/ppt-master [marketplace] *82618* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- cloudflare/security-audit-skill [skill] *82585*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- netdata/netdata [mcp-server] *81795*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano
- rohitg00/ai-engineering-from-scratch [skill] *81759* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- headroomlabs-ai/headroom [marketplace] *81581*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- shareAI-lab/learn-claude-code [collection] *81349*  items=1 - A really interesting analysis of how coding agents like Claude Code are designed
- ComposioHQ/awesome-claude-skills [skill] *81078*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- cathrynlavery/diagram-design [collection] *79629*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188300*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *179329* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *92574*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *84772* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- code-yeongyu/oh-my-openagent [skill] *71333* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *59758*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *56245* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51745*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *50812*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49066* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46934* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41389*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- mukul975/Anthropic-Cybersecurity-Skills [marketplace] *37199*  items=1 - 817 structured cybersecurity skills for AI agents · Mapped to 6 frameworks: MITR
- openai/codex-plugin-cc [marketplace] *35732*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- zarazhangrui/frontend-slides [marketplace] *33864*  items=1 - Create beautiful slides on the web using a coding agent's frontend skills
- hypit-ai/hypit [skill] *32526* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *31994*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *29341*  items=1 - Skills Catalog for Codex
- eyaltoledano/claude-task-master [marketplace] *28597*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- vercel/ai [skill] *28393* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- getpaseo/paseo [skill] *27215*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- clockworklabs/SpacetimeDB [marketplace] *25580* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25148* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24686*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- HKUDS/AI-Trader [skill] *23488* ['product-stars'] items=1 - "AI-Trader: 100% Fully-Automated Agent-Native Trading"
- screenpipe/screenpipe [mcp-server] *22665*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- longbridge/gpui-kit [marketplace] *22019* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- greensock/gsap-skills [marketplace] *19587*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl
- windmill-labs/windmill [mcp-server] *19000*  items=1 - Run Windmill scripts and flows and manage jobs, schedules, resources and variabl
- Canner/WrenAI [skill] *18479* ['product-stars'] items=1 - GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL throug

## Random sample of 20 watch repos (of 541)
- jordanburke/microsoft-todo-mcp-server [mcp-server] *121*  items=1 - Microsoft To Do via Graph — task lists, tasks, checklist items and reminders. reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- marcomoauro/substack-mcp [mcp-server] *96*  items=1 - Manage Substack publishing, subscribers, analytics, reader feeds, comments, and  reasons=['fails: pushed<=90d (93)'] src=['mcp-registry']
- wandercom/kindex [mcp-server] *53*  items=1 - Persistent knowledge graph and MCP server for AI workflows with git-tracked proj reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- taazkareem/clickup-mcp-server [mcp-server] *55*  items=1 - Premium AI integration. Tasks, lists, docs, folders, time. 50+ tools. Instant se reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Songzhi-lab/chinese-font-selector [skill] *84*  items=1 - 全网首个中文字体专业知识包：可商用中文字体库（授权三级分类）、场景×气质选字矩阵、中英混排与排版规则。让 AI 选中文设计字体不再甩给你一堆 Inter / C reasons=['fails: pushed<=90d (109)', 'no corroborating signal'] src=['topic']
- ara-mkr/Wonder-Pill [skill] *134*  items=1 - A Claude skill that turns brainstorming into an interactive mind map of inverted reasons=['fails: pushed<=90d (94)'] src=['topic']
- tolgee/tolgee-platform [mcp-server] *4166*  items=1 - Your app's translations in Tolgee: search keys, create translations, trigger mac reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- n1m21n/Infinite [mcp-server] *354*  items=1 - Infinite audiovisual engine for AI agents: sound, shaders and video patches. Fre reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Agents365-ai/365-skills [marketplace] *109*  items=1 - Agent skills for daily use reasons=['fails: license (None)'] src=['topic']
- gotalab/goal-setter-skill [plugin] *107*  items=1 - Shape rough requests into evidence-backed /goal completion contracts — an Agent  reasons=['fails: pushed<=90d (106)', 'no corroborating signal'] src=['code']
- houtini-ai/seo-audit [mcp-server] *109*  items=1 - Technical SEO in Claude: GSC + crawl + DataForSEO - audit, portfolio, market siz reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- yang0/handraw-style [skill] *8576*  items=1 - 手绘风格编号画廊与双语提示词 Skill reasons=['fails: license (NOASSERTION)'] src=['topic']
- lencx/skills [marketplace] *311*  items=1 - 💡 Turn experience into repeatable execution. reasons=['fails: pushed<=90d (106)'] src=['topic']
- wentong2022-arch/flowforge-skill [plugin] *139*  items=1 - Generate professional draw.io diagrams from natural language — a Claude Code ski reasons=['fails: pushed<=90d (154)'] src=['code']
- jaredrhod/ai-memory-vault [skill] *762*  items=1 - Give your AI a real, persistent memory. The open-source system plus templates th reasons=['fails: pushed<=90d (97)'] src=['topic']
- RollingGo-AI/RollingGo-hotel-MCP-CN [mcp-server] *71*  items=1 - RollingGo Hotel Booking MCP Server (国内中文版) reasons=['no corroborating signal'] src=['mcp-registry']
- SeanEllyJames/deep-research-skill [skill] *187*  items=1 - 让AI Agent 做真正会思考，有判断的深度调研，而不是会摆信息的汇总报告。一个即插即用的 skill 文件。 reasons=['fails: pushed<=90d (109)', 'fails: license (NOASSERTION)', 'no corroborating signal'] src=['topic']
- IngvarConsulting/unica [plugin] *289*  items=1 - Unica (Юника) — плагин для разработки на 1С:Предприятии в Claude Code, Codex, ZC reasons=['fails: license (NOASSERTION)'] src=['topic']
- ComPDFKit/compdf-skills [skill] *111*  items=1 - ComPDF Skills are AI-agent-ready PDF processing skills for Claude Code, Cursor,  reasons=['fails: pushed<=90d (115)', 'fails: license (None)'] src=['topic']
- ahacker-1/cre-agent-skills [skill] *153*  items=1 - Commercial real estate AI agent skills for CRE underwriting, due diligence, fina reasons=['fails: pushed<=90d (95)'] src=['topic']

## Errors
- graphql: HTTP 502 after 4 retries <html>
<head><title>502 Bad Gateway</title></head>
<body>
<center><h1>502 Bad
- broad verify subfolders chunk 3: no data None
- graphql: HTTP 403 secondary rate limit, waiting 60s (retry 1/4)

## Rate limit
- REST calls this run (uncached): {"core": 17, "search": 42}; last seen: {"core": {"remaining": "4983", "limit": "5000"}, "search": {"remaining": "27", "limit": "30"}}
- GraphQL: 159 calls, cost 122, remaining 4965/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 4432; enriched this run: 42837