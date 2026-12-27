# Catalog report 2026-12-27
Mode: **token**; run time 1746s
Repos (deduped): 3822; flat entries before dedup: 33572

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 22374
- watch/mcp-server: 3312
- listed/plugin: 2272
- verified/mcp-server: 1653
- verified/skill: 516
- watch/skill: 479
- watch/marketplace: 461
- verified/marketplace: 406
- official/plugin: 374
- watch/plugin: 287
- watch/agent: 258
- new/skill: 184
- new/marketplace: 182
- verified/collection: 181
- new/plugin: 165
- verified/plugin: 153
- anthropic/plugin: 151
- verified/agent: 52
- new/agent: 37
- anthropic/marketplace: 14
- anthropic/collection: 4
- anthropic/agent: 1
- anthropic/skill: 1

## Tier AFTER dedup (repos)
- verified: 2220
- watch: 561
- new: 476
- official: 254
- listed: 161
- anthropic: 150

## Type AFTER dedup (items)
- mcp-server: 2287
- plugin: 1191
- skill: 820
- marketplace: 589
- collection: 120
- agent: 55

## Primary type AFTER dedup (repos)
- mcp-server: 1573
- plugin: 820
- skill: 760
- marketplace: 541
- collection: 85
- agent: 43

## Repos by discovery source family
- mcp-registry: 1753
- topic: 1478
- anthropic: 458
- anthropic-org: 189
- curated: 154
- code: 147
- marketplace-expansion: 31

## Flags (all tiers)
- product-stars: 271
- star-spike: 23
- star-anomaly: 6

## star-anomaly by tier
- new: 5
- watch: 1

## Metadata gaps
- repos without metadata: 157
- reasons: {'unfetched': 155, 'repo not found': 2}

## MCP-only repos excluded: 55
- n8n-io/n8n *215688* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31360* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13882* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11508* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'flowchart'] - Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI
- mcp-use/mcp-use *11110* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *9319* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *7264* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - Give your agent taste. The 21st MCP server for your editor, formerly Magic MCP: 
- darkzOGx/youtube-automation-agent *5850* ['ai-agents', 'content-automation', 'content-creation', 'nodejs', 'video-generation'] - Self-hosted YouTube automation and AI video generator. Turn a topic, article or 
- jordan-gibbs/hyperresearch *5519* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *5397* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- duty1g/x64dbg-mcp-server *3048* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2230* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1718* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- VikashLoomba/copilot-mcp *507* ['copilot', 'copilot-chat', 'mcp-server', 'modelcontextprotocol', 'vscode-extension'] - A VSCode extension that lets you find and install Agent Skills and MCP Apps to u
- raysonmeng/agent-bridge *452* ['agent-collaboration', 'claude-code', 'cli', 'codex', 'developer-tools'] - A local bridge for bidirectional collaboration between Claude Code and Codex. 连接

## Degradation
- registry complete: True (1077 pages, 107626 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 5; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 1077, "fetched": 107626, "kept": 105978, "dropped": 1648, "bad": 0, "complete": true, "excluded_remote_only": 43692, "excluded_low_signal": 34947, "fallback_merged": 0, "records": 1753, "attached_existing": 186, "new_repo": 1567, "remote_only": 0, "tiers": {"official": 29, "listed": 20, "verified": 1225, "new": 227, "watch": 252}}

## Top 20 by trend_7d
- Leonxlnx/cinetic +8257 (147.87%) ['star-spike']
- nextlevelbuilder/ui-ux-pro-max-skill +7471 (4.51%) []
- kalil0321/reverse-api-engineer +7006 (113.24%) ['star-spike']
- morluto/rea +6947 (1.38%) []
- wrong-nebula/sculta +6388 (19.17%) ['product-stars']
- LewisOrton/tailremote +5861 (49.38%) ['star-spike', 'product-stars']
- debpalash/VoiceStudio +5594 (4.28%) ['product-stars']
- PopostAI/popost +5503 (86.92%) ['star-spike']
- mattpocock/skills +4950 (1.4%) []
- affaan-m/ECC +4617 (1.42%) []
- BitterSecurity/Decepticon +4088 (19.79%) ['product-stars']
- heygen-com/hyperframes +3855 (3.48%) []
- Thysrael/Horizon +3822 (23.79%) ['product-stars']
- fastrepl/anarlog +3520 (31.46%) ['star-spike', 'product-stars']
- DietrichGebert/ponytail +3396 (1.57%) []
- obra/superpowers +3225 (0.95%) []
- sickn33/agentic-awesome-skills +2981 (5.7%) []
- doorlessai/explainer-video +2800 (69.72%) ['star-spike']
- google-gemini/demolab +2772 (34.18%) ['star-spike']
- pbakaus/impeccable +2766 (2.15%) []

## Code search vs topic search
- repos found by code search: 147
- also in topic search: 7
- code-only: 131; tiers: {'verified': 64, 'watch': 51, 'new': 16}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *212596*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *160598*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *50699*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *42287*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38671*  items=1 - 
- anthropics/rattle [skill] *33601*  items=1 - 
- anthropics/claude-code-action [collection] *11069*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10339*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7508*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5027*  items=1 - 
- anthropics/commerce-agents [marketplace] *3627*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *714*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *704*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *501*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *301*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *230*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
- anthropics/claude-tag-plugins [marketplace] *89*  items=1 - Plugins that connect Claude Tag to common SaaS services, plus charting and confi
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
- mattpocock/skills [plugin] *358159*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *344196*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *114530*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *64814*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *31844* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20499* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11571*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10698*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6377* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5374*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4632*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4471*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3872*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3793*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3304*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2666*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2264*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2172*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2069*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- forcedotcom/sf-skills [plugin] *1797*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- microsoft/azure-skills [plugin] *1730*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1227*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1207*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *972*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *769*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *680*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *635*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *632*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *612*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *589*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *220158*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- pbakaus/impeccable [plugin] *131370*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- JuliusBrussee/caveman [plugin,skill] *128927*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,skill] *124257*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- KnowifyLab/Understand-Anything [plugin,skill] *97824*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin,skill] *87899*  items=3 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *71022* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *68694*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *44713*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37722*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *37003*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31671*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29446*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28907*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19590*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12810*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11947*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9480*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5914* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5087* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4617*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- fabio-rovai/open-ontologies [plugin] *3589*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- giancarloerra/SocratiCode [plugin,mcp-server] *3403*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,agent] *3250*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- AgriciDaniel/claude-blog [plugin] *3238*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- AminForou/mcp-gsc [plugin] *2506*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- nizos/tdd-guard [plugin,collection] *2409*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- kenryu42/cc-safety-net [plugin,collection] *2300*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2174*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1990*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *511912*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *329867*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *224370* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *173241*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *165332*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- Shubhamsaboo/awesome-llm-apps [marketplace] *149532*  items=1 - 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source.
- garrytan/gstack [agent] *145961*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- vercel/next.js [marketplace] *144104* ['product-stars'] items=1 - The React Framework
- debpalash/VoiceStudio [skill] *136168* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- Leonxlnx/taste-skill [marketplace] *133961*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- addyosmani/agent-skills [marketplace] *126911*  items=1 - Production-grade engineering skills for AI coding agents.
- Panniantong/Agent-Reach [mcp-server] *125397*  items=1 - Search & read 30+ social, e-commerce, hiring & web platforms (Reddit, X, Xiaohon
- paperclipai/paperclip [skill,mcp-server] *124629*  items=2 - The open-source app everyone uses to manage agents at work
- browser-use/browser-use [mcp-server] *124447*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- tt-a1i/archify [skill,collection] *114445*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- nexu-io/open-design [marketplace] *113662*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *110686*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *110527*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99592* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- cheaper-inference/OmniRoute [skill] *96794*  items=1 - ~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models.
- koala73/worldmonitor [skill,mcp-server] *96248* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- storybookjs/storybook [marketplace] *92105* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- OpenMontageInc/OpenMontage [skill] *91269* ['product-stars'] items=1 - Create and edit videos with AI agents. OpenMontage is an open-source video produ
- career-ops-hq/career-ops [plugin,skill] *90865*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- cloudflare/security-audit-skill [skill] *90436*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *87072* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- ruvnet/ruflo [marketplace,mcp-server] *85366*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- blader/humanizer [marketplace] *84742*  items=1 - Agent skill that removes signs of AI-generated writing from text
- rohitg00/ai-engineering-from-scratch [skill] *84343* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- cathrynlavery/diagram-design [collection] *84244*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188749*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *181626* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *93214*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *86510* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- ComposioHQ/awesome-claude-skills [skill] *82300*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- code-yeongyu/oh-my-openagent [skill] *71652* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *61916*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *57417* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51972*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *51141*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49312* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46929* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41794*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- Yeachan-Heo/oh-my-claudecode [marketplace] *41441*  items=1 - Teams-first Multi-agent orchestration for Claude Code
- openai/codex-plugin-cc [marketplace] *36221*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- lemomo-ai/lemo-opuscar [plugin] *33655*  items=1 - A toolbox of film styles made in code for Claude Code: 99 ready to use, and your
- hypit-ai/hypit [skill] *33607* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32555*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *30834*  items=1 - Skills Catalog for Codex
- getpaseo/paseo [skill] *28994*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- vercel/ai [skill] *28738* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- eyaltoledano/claude-task-master [marketplace] *28667*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- CapSoftware/Cap [mcp-server] *27159*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and 
- op7418/Humanizer-zh [skill] *25679*  items=1 - Humanizer 的汉化版本，Claude Code Skills，旨在消除文本中 AI 生成的痕迹。
- clockworklabs/SpacetimeDB [marketplace] *25630* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25409* ['product-stars'] items=1 - NocoBase is the open-source foundation for building business software with AI. W
- different-ai/openwork [mcp-server] *24894*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- bradautomates/claude-video [marketplace] *24487*  items=1 - Give Claude the ability to watch any video. /watch downloads, extracts frames, t
- longbridge/gpui-kit [marketplace] *24004* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- screenpipe/screenpipe [mcp-server] *22870*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr

## Random sample of 20 watch repos (of 561)
- jmrplens/libgen-mcp [mcp-server] *59*  items=1 - Federated search of books and papers, formatted citations, open-access retrieval reasons=['no corroborating signal'] src=['mcp-registry']
- lukabudik/alza-mcp-community [mcp-server] *109*  items=1 - Unofficial MCP server for Alza.cz: catalog search plus token-guarded account and reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- wandercom/kindex [mcp-server] *53*  items=1 - Persistent knowledge graph and MCP server for AI workflows with git-tracked proj reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- sfrangulov/minirag-mcp [mcp-server] *58*  items=1 - Local-first RAG MCP server: hybrid search over a folder of your own documents reasons=['no corroborating signal'] src=['mcp-registry']
- eph5xx/tweakidea [marketplace] *58*  items=1 - Agent skill for Claude Code, Codex & Cursor that evaluates startup ideas across  reasons=['no corroborating signal'] src=['topic']
- haremank/nsfw-prompt [skill] *81*  items=1 - 成人 NSFW 图像提示词编译器（Grok L1–L5，Flux / Pony / Illustrious / NAI / SDXL / Z-Image / W reasons=['fails: pushed<=90d (115)'] src=['topic']
- smith-horn/skillsmith [mcp-server] *79*  items=1 - Share agent skills across your team, scan them for risk, and track what's actual reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- mnemox-ai/idea-reality-mcp [mcp-server] *841*  items=1 - Pre-build reality check. Scans GitHub, HN, npm, PyPI, Product Hunt — returns 0-1 reasons=['fails: pushed<=90d (99)'] src=['mcp-registry']
- jgsystemsconsulting/jgs-se-knowledge-packs [marketplace] *78*  items=1 - 65 open systems-engineering knowledge packs + 5 signposts + /se orchestrator (71 reasons=['no corroborating signal'] src=['topic']
- NVIDIA-AI-IOT/inference_builder [plugin] *84*  items=1 - A tool for generating python inference pipeline reasons=['fails: pushed<=90d (165)'] src=['code']
- grarcht/Shuttle [mcp-server] *86*  items=1 - Android framework and solution that prevents TransactionTooLargeException crashe reasons=['fails: pushed<=90d (147)', 'no corroborating signal'] src=['mcp-registry']
- lightdash/lightdash [skill] *6307* ['product-stars'] items=1 - Agentic BI. Analytics at the speed of code ⚡️ reasons=['fails: license (NOASSERTION)'] src=['topic']
- zhangxiaoqiang1991/luopan [skill] *399*  items=1 - 行业研究 + 公司研究路由器：看清行业的钱与权力，判断公司是否值得投资或加入 reasons=['fails: pushed<=90d (162)'] src=['topic']
- aicoincom/coinos-skills [plugin] *61*  items=1 - AiCoin crypto toolkit for AI agents — 40+ tools for real-time prices, K-lines, A reasons=['fails: pushed<=90d (119)'] src=['code']
- zazencodes/random-number-mcp [mcp-server] *50*  items=1 - Essential random number generation utilities from the Python standard library reasons=['fails: pushed<=90d (161)'] src=['mcp-registry']
- aofp/yume [skill,agent] *155*  items=2 - Native desktop UI for Claude Code with orchestration, streaming, background agen reasons=['fails: license (NOASSERTION)'] src=['topic']
- SpeedPainterOrg/explainer-video [mcp-server] *64*  items=1 - Turn text, notes, or documents into narrated hand-drawn whiteboard explainer vid reasons=['fails: license (None)'] src=['mcp-registry']
- levi-qiao/longgraph-skill [marketplace] *79*  items=1 - Long-horizon agent skill for Claude Code / Cursor / Codex / Grok Build — multi-t reasons=['fails: pushed<=90d (95)'] src=['topic']
- kazukinagata/shinkoku [plugin,skill] *377*  items=2 - 確定申告自動化 AI エージェントプラグイン — 帳簿管理から e-Tax 入力代行まで reasons=['fails: pushed<=90d (109)'] src=['topic']
- usertour/usertour [mcp-server] *2350*  items=1 - Official Usertour MCP Server for in-app onboarding: flows, checklists, surveys,  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 10: no data None

## Rate limit
- REST calls this run (uncached): {"core": 139, "search": 43}; last seen: {"core": {"remaining": "4862", "limit": "5000"}, "search": {"remaining": "29", "limit": "30"}}
- GraphQL: 206 calls, cost 82, remaining 4854/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 5307; enriched this run: 50870