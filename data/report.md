# Catalog report 2026-12-31
Mode: **token**; run time 1612s
Repos (deduped): 3862; flat entries before dedup: 34601

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 23355
- watch/mcp-server: 3381
- listed/plugin: 2272
- verified/mcp-server: 1683
- verified/skill: 523
- watch/skill: 480
- watch/marketplace: 459
- verified/marketplace: 414
- official/plugin: 374
- watch/plugin: 282
- watch/agent: 213
- verified/collection: 181
- new/marketplace: 177
- new/skill: 173
- new/plugin: 164
- verified/plugin: 159
- anthropic/plugin: 151
- verified/agent: 50
- new/agent: 31
- anthropic/marketplace: 15
- anthropic/collection: 4
- anthropic/agent: 1
- anthropic/skill: 1

## Tier AFTER dedup (repos)
- verified: 2258
- watch: 570
- new: 471
- official: 254
- listed: 159
- anthropic: 150

## Type AFTER dedup (items)
- mcp-server: 2340
- plugin: 1184
- skill: 816
- marketplace: 589
- collection: 120
- agent: 51

## Primary type AFTER dedup (repos)
- mcp-server: 1620
- plugin: 814
- skill: 757
- marketplace: 547
- collection: 84
- agent: 40

## Repos by discovery source family
- mcp-registry: 1802
- topic: 1472
- anthropic: 456
- anthropic-org: 189
- curated: 154
- code: 146
- marketplace-expansion: 28

## Flags (all tiers)
- product-stars: 273
- star-spike: 28
- star-anomaly: 1

## star-anomaly by tier
- new: 1

## Metadata gaps
- repos without metadata: 157
- reasons: {'unfetched': 155, 'repo not found': 2}

## MCP-only repos excluded: 58
- n8n-io/n8n *216091* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31420* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13906* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Albert-Weasker/niubigeo *11624* ['aeo', 'ai-search-visibility', 'ai-visibility', 'brand-monitoring', 'chatgpt-seo'] - Zero-backend GEO CLI, TypeScript SDK & AI visibility workbench for niubigeo.ai (
- Agents365-ai/drawio-skill *11542* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'flowchart'] - Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI
- mcp-use/mcp-use *11120* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *9452* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *7338* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - Give your agent taste. The 21st MCP server for your editor, formerly Magic MCP: 
- darkzOGx/youtube-automation-agent *5929* ['ai-agents', 'content-automation', 'content-creation', 'nodejs', 'video-generation'] - Self-hosted YouTube automation and AI video generator. Turn a topic, article or 
- jordan-gibbs/hyperresearch *5592* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *5468* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- duty1g/x64dbg-mcp-server *3055* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2235* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1750* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- VikashLoomba/copilot-mcp *507* ['copilot', 'copilot-chat', 'mcp-server', 'modelcontextprotocol', 'vscode-extension'] - A VSCode extension that lets you find and install Agent Skills and MCP Apps to u

## Degradation
- registry complete: True (1129 pages, 112830 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 4; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 1129, "fetched": 112830, "kept": 111105, "dropped": 1725, "bad": 0, "complete": true, "excluded_remote_only": 46820, "excluded_low_signal": 35866, "fallback_merged": 0, "records": 1802, "attached_existing": 188, "new_repo": 1614, "remote_only": 0, "tiers": {"official": 29, "listed": 21, "verified": 1250, "new": 242, "watch": 260}}

## Top 20 by trend_7d
- BitterSecurity/Decepticon +9119 (39.2%) ['star-spike', 'product-stars']
- morluto/rea +8341 (1.64%) []
- Thysrael/Horizon +8201 (49.81%) ['star-spike', 'product-stars']
- 0x0funky/agent-sprite-forge +8093 (116.15%) ['star-spike']
- nextlevelbuilder/ui-ux-pro-max-skill +7999 (4.74%) []
- kalil0321/reverse-api-engineer +7344 (82.59%) ['star-spike']
- mattpocock/skills +6286 (1.76%) []
- cursor/plugins +5693 (20.75%) []
- wrong-nebula/sculta +5688 (15.37%) ['product-stars']
- LewisOrton/tailremote +5176 (33.55%) ['star-spike', 'product-stars']
- affaan-m/ECC +4777 (1.46%) []
- Leonxlnx/cinetic +4705 (39.88%) ['star-spike']
- opendatalab/MinerU +4328 (5.05%) ['product-stars']
- heygen-com/hyperframes +4189 (3.71%) []
- pbakaus/impeccable +3950 (3.03%) []
- DietrichGebert/ponytail +3838 (1.75%) []
- debpalash/VoiceStudio +3640 (2.7%) ['product-stars']
- PopostAI/popost +3606 (35.52%) ['star-spike']
- google-gemini/demolab +3398 (38.84%) ['star-spike']
- DeadInternetStudios/100x-engineer-skill +3290 (35.04%) ['star-spike']

## Code search vs topic search
- repos found by code search: 146
- also in topic search: 5
- code-only: 134; tiers: {'anthropic': 1, 'verified': 69, 'watch': 48, 'new': 16}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *213838*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *161040*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *51001*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *42609*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38809*  items=1 - 
- anthropics/rattle [skill] *34624*  items=1 - 
- anthropics/claude-code-action [collection] *11321*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10373*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7547*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5032*  items=1 - 
- anthropics/commerce-agents [marketplace] *3645*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *727*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *711*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *504*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *313*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *238*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
- anthropics/claude-tag-plugins [marketplace] *90*  items=1 - Plugins that connect Claude Tag to common SaaS services, plus charting and confi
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

## Top 30 by stars: official
- mattpocock/skills [plugin] *362676*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *346255*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *117198*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *65039*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *32125* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20559* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11596*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10740*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6380* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5391*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4673*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4501*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3883*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3826*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3327*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2684*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2297*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2181*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2072*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- forcedotcom/sf-skills [plugin] *1802*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- microsoft/azure-skills [plugin] *1739*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1231*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1230*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *975*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *783*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *683*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *637*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *635*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *615*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *590*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *222805*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- pbakaus/impeccable [plugin] *134207*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- JuliusBrussee/caveman [plugin,skill] *129655*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,skill] *124700*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- KnowifyLab/Understand-Anything [plugin,skill] *98461*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin,skill] *89066*  items=3 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *71201* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *70090*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *45380*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37774*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *37366*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31803*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29463*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *29073*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19639*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12849*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *12002*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9491*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5919* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5087* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4628*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- fabio-rovai/open-ontologies [plugin] *3626*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- giancarloerra/SocratiCode [plugin,mcp-server] *3403*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- AgriciDaniel/claude-blog [plugin] *3268*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- Chachamaru127/claude-code-harness [plugin,agent] *3255*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- AminForou/mcp-gsc [plugin] *2532*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- nizos/tdd-guard [plugin,collection] *2413*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- kenryu42/cc-safety-net [plugin,collection] *2335*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2206*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1997*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *517484*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *332344*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *226617* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *176805*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *167258*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- langgenius/dify [marketplace] *164015*  items=1 - Build Agentic workflows, RAG pipelines, with rich AI model and tool support on o
- Shubhamsaboo/awesome-llm-apps [marketplace] *150115*  items=1 - 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source.
- garrytan/gstack [agent] *146611*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- vercel/next.js [marketplace] *144197* ['product-stars'] items=1 - The React Framework
- debpalash/VoiceStudio [skill] *138468* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- Leonxlnx/taste-skill [marketplace] *135590*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- Panniantong/Agent-Reach [marketplace,mcp-server] *131387*  items=2 - Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddi
- addyosmani/agent-skills [marketplace] *127619*  items=1 - Production-grade engineering skills for AI coding agents.
- paperclipai/paperclip [skill,mcp-server] *125775*  items=2 - The open-source app everyone uses to manage agents at work
- browser-use/browser-use [mcp-server] *124736*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- tt-a1i/archify [skill,collection] *116017*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- nexu-io/open-design [marketplace] *114173*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *111156*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *110920*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99617* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- cheaper-inference/OmniRoute [skill] *98149*  items=1 - ~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models.
- koala73/worldmonitor [skill,mcp-server] *96598* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- OpenMontageInc/OpenMontage [skill] *92120* ['product-stars'] items=1 - Create and edit videos with AI agents. OpenMontage is an open-source video produ
- storybookjs/storybook [marketplace] *92117* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- career-ops-hq/career-ops [plugin,skill] *91835*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- cloudflare/security-audit-skill [skill] *91433*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *87838* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- blader/humanizer [marketplace] *86128*  items=1 - Agent skill that removes signs of AI-generated writing from text
- ruvnet/ruflo [marketplace,mcp-server] *85765*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- cathrynlavery/diagram-design [collection] *84912*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188835*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *181860* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *93329*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *89965* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- ComposioHQ/awesome-claude-skills [skill] *82540*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- code-yeongyu/oh-my-openagent [skill] *71676* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *62244*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *57565* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *52002*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *51190*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49355* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46927* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41858*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- Yeachan-Heo/oh-my-claudecode [marketplace] *41479*  items=1 - Teams-first Multi-agent orchestration for Claude Code
- openai/codex-plugin-cc [marketplace] *36322*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- lemomo-ai/lemo-opuscar [plugin] *34756*  items=1 - A toolbox of film styles made in code for Claude Code: 99 ready to use, and your
- hypit-ai/hypit [skill] *33899* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32651*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *30934*  items=1 - Skills Catalog for Codex
- getpaseo/paseo [skill] *29449*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- vercel/ai [skill] *28823* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- eyaltoledano/claude-task-master [marketplace] *28684*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- CapSoftware/Cap [mcp-server] *27340*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and 
- op7418/Humanizer-zh [skill] *25989*  items=1 - Humanizer 的汉化版本，Claude Code Skills，旨在消除文本中 AI 生成的痕迹。
- clockworklabs/SpacetimeDB [marketplace] *25633* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25486* ['product-stars'] items=1 - NocoBase is the open-source foundation for building business software with AI. W
- different-ai/openwork [mcp-server] *24940*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- bradautomates/claude-video [marketplace] *24759*  items=1 - Give Claude the ability to watch any video. /watch downloads, extracts frames, t
- longbridge/gpui-kit [marketplace] *24174* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- screenpipe/screenpipe [mcp-server] *22917*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr

## Random sample of 20 watch repos (of 570)
- grarcht/Shuttle [mcp-server] *86*  items=1 - Android framework and solution that prevents TransactionTooLargeException crashe reasons=['fails: pushed<=90d (151)', 'no corroborating signal'] src=['mcp-registry']
- kody-hq/kody [mcp-server] *1152*  items=1 - Your agents' cloud for individuals and teams. Search, execute, packages, jobs, a reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- goesByhc/cn-scraper-mcp [mcp-server] *99*  items=1 - MCP server for AI agents to search major Chinese internet platforms with local-f reasons=['fails: pushed<=90d (154)'] src=['mcp-registry']
- saidutt46/domain-check [mcp-server] *314*  items=1 - Fast domain availability checker with RDAP/WHOIS — batch checks, TLD presets, an reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Ylsssq926/relic.skill [skill] *70*  items=1 - 万物皆可 Relic — 给灵魂开个 GitHub | Universal Digital Immortality Engine 🧬 reasons=['no corroborating signal'] src=['topic']
- Agents365-ai/365-skills [marketplace] *117*  items=1 - Agent skills for daily use reasons=['fails: license (None)'] src=['topic']
- scarletkc/Perenna [mcp-server] *61*  items=1 - A lightweight, Git-backed permanent memory for AI agents. reasons=['fails: pushed<=90d (113)', 'no corroborating signal'] src=['mcp-registry']
- marcomoauro/substack-mcp [mcp-server] *101*  items=1 - Manage Substack publishing, subscribers, analytics, reader feeds, comments, and  reasons=['fails: pushed<=90d (118)'] src=['mcp-registry']
- dillydog580/animate-roblox-characters [skill] *108*  items=1 - AI-driven Roblox R6/R15 animation skill for Codex and Claude, using authentic Bl reasons=['fails: pushed<=90d (169)'] src=['topic']
- aicoincom/coinos-skills [plugin] *60*  items=1 - AiCoin crypto toolkit for AI agents — 40+ tools for real-time prices, K-lines, A reasons=['fails: pushed<=90d (123)'] src=['code']
- estruyf/vscode-demo-time [mcp-server] *252*  items=1 - Enables AI assistants to interact with Demo Time and helps build presentations a reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- lightdash/lightdash [skill] *6311* ['product-stars'] items=1 - Agentic BI. Analytics at the speed of code ⚡️ reasons=['fails: license (NOASSERTION)'] src=['topic']
- yogsoth-ai/de-anthropocentric-research-engine [skill] *593*  items=1 - Give an AI a research direction: it runs literature synthesis, gap validation, h reasons=['fails: license (NOASSERTION)'] src=['topic']
- santimattius/structured-coroutines [plugin] *170*  items=1 - The definitive toolkit for enforcing safety, predictability, and efficiency in K reasons=['no corroborating signal'] src=['code']
- veniceai/venice-mcp-server [mcp-server] *90*  items=1 - Images, video, music, speech and private chat from Venice AI's models, on one AP reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- FeijiangHan/PaperForge [skill] *950*  items=1 - The best research paper reading prompt & agent skill for ChatGPT, Claude, and an reasons=['fails: license (None)'] src=['topic']
- RLabs-Inc/gemini-mcp [mcp-server] *288*  items=1 - Gemini 3 MCP server with 30+ tools: images, video, research, TTS, code exec & CL reasons=['fails: pushed<=90d (176)'] src=['mcp-registry']
- LeonardNJU/code-humanizer [skill] *122*  items=1 - humanizer, but for code — an agent skill that removes AI-generated code slop: du reasons=['fails: pushed<=90d (158)'] src=['topic']
- codeaashu/free-claude-code [plugin] *412*  items=1 - Use claude-code for free in the terminal, VSCode extension or via discord like o reasons=['fails: pushed<=90d (123)'] src=['topic']
- terravidhal/logoforge [mcp-server] *95*  items=1 - Search 1,000+ brand logos and get clean SVG, React components and shadcn install reasons=['no corroborating signal'] src=['mcp-registry']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 7: no data None

## Rate limit
- REST calls this run (uncached): {"core": 119, "search": 43}; last seen: {"core": {"remaining": "4883", "limit": "5000"}, "search": {"remaining": "28", "limit": "30"}}
- GraphQL: 184 calls, cost 84, remaining 4848/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 5456; enriched this run: 52403