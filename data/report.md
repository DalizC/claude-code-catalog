# Catalog report 2026-12-30
Mode: **token**; run time 1551s
Repos (deduped): 3840; flat entries before dedup: 34272

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 23040
- watch/mcp-server: 3373
- listed/plugin: 2272
- verified/mcp-server: 1672
- verified/skill: 520
- watch/skill: 480
- watch/marketplace: 464
- verified/marketplace: 411
- official/plugin: 374
- watch/plugin: 284
- watch/agent: 219
- verified/collection: 181
- new/marketplace: 180
- new/skill: 173
- new/plugin: 161
- verified/plugin: 160
- anthropic/plugin: 151
- verified/agent: 50
- new/agent: 28
- anthropic/marketplace: 15
- anthropic/collection: 4
- anthropic/agent: 1
- anthropic/skill: 1

## Tier AFTER dedup (repos)
- verified: 2249
- watch: 562
- new: 466
- official: 254
- listed: 159
- anthropic: 150

## Type AFTER dedup (items)
- mcp-server: 2322
- plugin: 1182
- skill: 810
- marketplace: 588
- collection: 120
- agent: 51

## Primary type AFTER dedup (repos)
- mcp-server: 1605
- plugin: 811
- skill: 752
- marketplace: 548
- collection: 84
- agent: 40

## Repos by discovery source family
- mcp-registry: 1788
- topic: 1472
- anthropic: 456
- anthropic-org: 189
- curated: 154
- code: 140
- marketplace-expansion: 26

## Flags (all tiers)
- product-stars: 271
- star-spike: 27
- star-anomaly: 1

## star-anomaly by tier
- new: 1

## Metadata gaps
- repos without metadata: 157
- reasons: {'unfetched': 155, 'repo not found': 2}

## MCP-only repos excluded: 58
- n8n-io/n8n *216005* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31393* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13899* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Albert-Weasker/niubigeo *11569* ['aeo', 'ai-search-visibility', 'ai-visibility', 'brand-monitoring', 'chatgpt-seo'] - Zero-backend GEO CLI, TypeScript SDK & AI visibility workbench for niubigeo.ai (
- Agents365-ai/drawio-skill *11536* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'flowchart'] - Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI
- mcp-use/mcp-use *11117* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *9421* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *7325* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - Give your agent taste. The 21st MCP server for your editor, formerly Magic MCP: 
- darkzOGx/youtube-automation-agent *5905* ['ai-agents', 'content-automation', 'content-creation', 'nodejs', 'video-generation'] - Self-hosted YouTube automation and AI video generator. Turn a topic, article or 
- jordan-gibbs/hyperresearch *5575* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *5455* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- duty1g/x64dbg-mcp-server *3049* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2233* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1743* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- VikashLoomba/copilot-mcp *507* ['copilot', 'copilot-chat', 'mcp-server', 'modelcontextprotocol', 'vscode-extension'] - A VSCode extension that lets you find and install Agent Skills and MCP Apps to u

## Degradation
- registry complete: True (1115 pages, 111432 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 6; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 1115, "fetched": 111432, "kept": 109721, "dropped": 1711, "bad": 0, "complete": true, "excluded_remote_only": 45983, "excluded_low_signal": 35653, "fallback_merged": 0, "records": 1788, "attached_existing": 189, "new_repo": 1599, "remote_only": 0, "tiers": {"official": 29, "listed": 21, "verified": 1243, "new": 237, "watch": 258}}

## Top 20 by trend_7d
- nextlevelbuilder/ui-ux-pro-max-skill +8380 (5.0%) []
- BitterSecurity/Decepticon +8004 (35.17%) ['star-spike', 'product-stars']
- Thysrael/Horizon +7882 (48.76%) ['star-spike', 'product-stars']
- morluto/rea +7873 (1.55%) []
- kalil0321/reverse-api-engineer +7401 (90.87%) ['star-spike']
- 0x0funky/agent-sprite-forge +6578 (94.51%) ['star-spike']
- LewisOrton/tailremote +6436 (47.08%) ['star-spike', 'product-stars']
- wrong-nebula/sculta +5752 (15.85%) ['product-stars']
- mattpocock/skills +5563 (1.56%) []
- Leonxlnx/cinetic +5194 (48.48%) ['star-spike']
- affaan-m/ECC +4828 (1.48%) []
- PopostAI/popost +4279 (47.09%) ['star-spike']
- heygen-com/hyperframes +4136 (3.68%) []
- cursor/plugins +3745 (13.76%) []
- DietrichGebert/ponytail +3621 (1.66%) []
- debpalash/VoiceStudio +3620 (2.7%) ['product-stars']
- google-gemini/demolab +3606 (43.28%) ['star-spike']
- opendatalab/MinerU +3540 (4.14%) ['product-stars']
- pbakaus/impeccable +3384 (2.61%) []
- obra/superpowers +3186 (0.93%) []

## Code search vs topic search
- repos found by code search: 140
- also in topic search: 5
- code-only: 128; tiers: {'anthropic': 1, 'verified': 66, 'watch': 47, 'new': 14}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *213578*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *160950*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *50937*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *42367*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38791*  items=1 - 
- anthropics/rattle [skill] *34400*  items=1 - 
- anthropics/claude-code-action [collection] *11313*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10367*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7545*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5032*  items=1 - 
- anthropics/commerce-agents [marketplace] *3639*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *722*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *708*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *502*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *312*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *234*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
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
- mattpocock/skills [plugin] *361178*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *345671*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *116490*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *64982*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *32054* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20549* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11591*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10730*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6379* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5386*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4667*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4488*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3878*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3821*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3322*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2679*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2290*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2176*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2073*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- forcedotcom/sf-skills [plugin] *1802*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- microsoft/azure-skills [plugin] *1736*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1231*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1226*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *974*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *780*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *683*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *637*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *634*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *615*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *590*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *222056*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- pbakaus/impeccable [plugin] *133216*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- JuliusBrussee/caveman [plugin,skill] *129488*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,skill] *124586*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- KnowifyLab/Understand-Anything [plugin,skill] *98286*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin,skill] *88833*  items=3 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *71154* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *69478*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *45244*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37766*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *37278*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31765*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29457*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *29025*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19626*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12845*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11991*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9489*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5917* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5089* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4625*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- fabio-rovai/open-ontologies [plugin] *3623*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- giancarloerra/SocratiCode [plugin,mcp-server] *3402*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- AgriciDaniel/claude-blog [plugin] *3261*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- Chachamaru127/claude-code-harness [plugin,agent] *3250*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- AminForou/mcp-gsc [plugin] *2526*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- nizos/tdd-guard [plugin,collection] *2410*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- kenryu42/cc-safety-net [plugin,collection] *2328*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2197*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1994*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *515990*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *331841*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *225611* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *175971*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *166632*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- langgenius/dify [marketplace] *163964*  items=1 - Build Agentic workflows, RAG pipelines, with rich AI model and tool support on o
- Shubhamsaboo/awesome-llm-apps [marketplace] *149954*  items=1 - 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source.
- garrytan/gstack [agent] *146444*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- vercel/next.js [marketplace] *144192* ['product-stars'] items=1 - The React Framework
- debpalash/VoiceStudio [skill] *137911* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- Leonxlnx/taste-skill [marketplace] *135109*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- Panniantong/Agent-Reach [marketplace,mcp-server] *130594*  items=2 - Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddi
- addyosmani/agent-skills [marketplace] *127468*  items=1 - Production-grade engineering skills for AI coding agents.
- paperclipai/paperclip [skill,mcp-server] *125372*  items=2 - The open-source app everyone uses to manage agents at work
- browser-use/browser-use [mcp-server] *124668*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- tt-a1i/archify [skill,collection] *115527*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- nexu-io/open-design [marketplace] *114045*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *111027*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *110834*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99616* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- cheaper-inference/OmniRoute [skill] *97786*  items=1 - ~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models.
- koala73/worldmonitor [skill,mcp-server] *96486* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- storybookjs/storybook [marketplace] *92113* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- OpenMontageInc/OpenMontage [skill] *91925* ['product-stars'] items=1 - Create and edit videos with AI agents. OpenMontage is an open-source video produ
- career-ops-hq/career-ops [plugin,skill] *91622*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- cloudflare/security-audit-skill [skill] *91203*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *87704* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- blader/humanizer [marketplace] *85801*  items=1 - Agent skill that removes signs of AI-generated writing from text
- ruvnet/ruflo [marketplace,mcp-server] *85642*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- cathrynlavery/diagram-design [collection] *84746*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188822*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *181813* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *93296*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *89127* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- ComposioHQ/awesome-claude-skills [skill] *82481*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- code-yeongyu/oh-my-openagent [skill] *71674* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *62155*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *57516* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51990*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *51186*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49342* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46929* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41831*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- Yeachan-Heo/oh-my-claudecode [marketplace] *41468*  items=1 - Teams-first Multi-agent orchestration for Claude Code
- openai/codex-plugin-cc [marketplace] *36303*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- lemomo-ai/lemo-opuscar [plugin] *34496*  items=1 - A toolbox of film styles made in code for Claude Code: 99 ready to use, and your
- hypit-ai/hypit [skill] *33829* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32626*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *30904*  items=1 - Skills Catalog for Codex
- getpaseo/paseo [skill] *29333*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- vercel/ai [skill] *28800* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- eyaltoledano/claude-task-master [marketplace] *28683*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- CapSoftware/Cap [mcp-server] *27291*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and 
- op7418/Humanizer-zh [skill] *25918*  items=1 - Humanizer 的汉化版本，Claude Code Skills，旨在消除文本中 AI 生成的痕迹。
- clockworklabs/SpacetimeDB [marketplace] *25636* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25458* ['product-stars'] items=1 - NocoBase is the open-source foundation for building business software with AI. W
- different-ai/openwork [mcp-server] *24924*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- bradautomates/claude-video [marketplace] *24685*  items=1 - Give Claude the ability to watch any video. /watch downloads, extracts frames, t
- longbridge/gpui-kit [marketplace] *24132* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- screenpipe/screenpipe [mcp-server] *22905*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr

## Random sample of 20 watch repos (of 562)
- jnMetaCode/shellward [mcp-server] *144*  items=1 - AI agent security: 7 MCP tools for injection detection, PII scanning, command sa reasons=['fails: pushed<=90d (92)'] src=['mcp-registry']
- lukabudik/alza-mcp-community [mcp-server] *110*  items=1 - Unofficial MCP server for Alza.cz: catalog search plus token-guarded account and reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- wandercom/kindex [mcp-server] *54*  items=1 - Persistent knowledge graph and MCP server for AI workflows with git-tracked proj reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- sfrangulov/minirag-mcp [mcp-server] *58*  items=1 - Local-first RAG MCP server: hybrid search over a folder of your own documents reasons=['no corroborating signal'] src=['mcp-registry']
- u-ichi/reviewable-html-workbench [marketplace] *304*  items=1 - Claude Code / Codex CLI plugin for generating reviewable HTML documents with pre reasons=['fails: pushed<=90d (110)'] src=['topic']
- jgsystemsconsulting/jgs-se-knowledge-packs [marketplace] *79*  items=1 - 65 open systems-engineering knowledge packs + 5 signposts + /se orchestrator (71 reasons=['no corroborating signal'] src=['topic']
- sitbon/magg [mcp-server] *142*  items=1 - Aggregates and proxies other MCP servers, letting LLMs discover, add, and manage reasons=['fails: pushed<=90d (93)'] src=['mcp-registry']
- mnemox-ai/idea-reality-mcp [mcp-server] *842*  items=1 - Pre-build reality check. Scans GitHub, HN, npm, PyPI, Product Hunt — returns 0-1 reasons=['fails: pushed<=90d (102)'] src=['mcp-registry']
- Ylsssq926/relic.skill [skill] *70*  items=1 - 万物皆可 Relic — 给灵魂开个 GitHub | Universal Digital Immortality Engine 🧬 reasons=['no corroborating signal'] src=['topic']
- NVIDIA-AI-IOT/inference_builder [plugin] *84*  items=1 - A tool for generating python inference pipeline reasons=['fails: pushed<=90d (168)'] src=['code']
- houtini-ai/seo-audit [mcp-server] *117*  items=1 - SEO console for Claude: audits, content planning, keyword and link research, AI  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- tuist/tuist [skill,mcp-server] *5900* ['product-stars'] items=2 - Tuist builds infrastructure for faster, more reliable build and test workflows a reasons=['fails: license (NOASSERTION)'] src=['mcp-registry', 'topic']
- smixs/humanizer-ru [skill] *271*  items=1 - Skill для AI-агентов (Claude Code, Codex, OpenClaw, Hermes): убирает 37 признако reasons=['fails: pushed<=90d (98)'] src=['topic']
- aicoincom/coinos-skills [plugin] *60*  items=1 - AiCoin crypto toolkit for AI agents — 40+ tools for real-time prices, K-lines, A reasons=['fails: pushed<=90d (122)'] src=['code']
- sololabstr/uisight [mcp-server] *133*  items=1 - Your AI sees the screen but can't measure it — measured web UI findings, shared  reasons=['fails: pushed<=90d (105)'] src=['mcp-registry']
- tripleyak/SkillForge [skill] *921*  items=1 - A skill creator that proves its skills work. Evidence-driven skill creation for  reasons=['fails: pushed<=90d (153)'] src=['topic']
- SpeedPainterOrg/explainer-video [mcp-server] *65*  items=1 - Turn text, notes, or documents into narrated hand-drawn whiteboard explainer vid reasons=['fails: license (None)'] src=['mcp-registry']
- guicortei/feynman-technique [skill] *65*  items=1 - An Agent Skill that makes any AI explain like Richard Feynman: mechanism before  reasons=['fails: pushed<=90d (151)', 'fails: license (NOASSERTION)', 'no corroborating signal'] src=['topic']
- Ibrahim-3d/orchestrator-supaconductor [plugin] *381*  items=1 - Multi-agent orchestration system for Claude Code with parallel execution, automa reasons=['fails: pushed<=90d (93)'] src=['topic']
- unmodeled-tyler/vessel-browser [mcp-server] *138*  items=1 - AI-native browser runtime for autonomous agents with human-in-the-loop supervisi reasons=['fails: pushed<=90d (106)'] src=['mcp-registry']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 4: no data None

## Rate limit
- REST calls this run (uncached): {"core": 34, "search": 43}; last seen: {"core": {"remaining": "4970", "limit": "5000"}, "search": {"remaining": "28", "limit": "30"}}
- GraphQL: 167 calls, cost 104, remaining 4839/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 5416; enriched this run: 51784