# Catalog report 2026-12-26
Mode: **token**; run time 2607s
Repos (deduped): 3799; flat entries before dedup: 33266

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 22220
- watch/mcp-server: 3228
- listed/plugin: 2272
- verified/mcp-server: 1636
- verified/skill: 514
- watch/skill: 481
- watch/marketplace: 462
- verified/marketplace: 402
- official/plugin: 374
- watch/plugin: 285
- watch/agent: 217
- new/skill: 188
- new/marketplace: 182
- verified/collection: 181
- new/plugin: 163
- verified/plugin: 157
- anthropic/plugin: 151
- verified/agent: 50
- new/agent: 28
- anthropic/marketplace: 14
- anthropic/collection: 4
- anthropic/agent: 1
- anthropic/skill: 1

## Tier AFTER dedup (repos)
- verified: 2203
- watch: 560
- new: 472
- official: 254
- listed: 160
- anthropic: 150

## Type AFTER dedup (items)
- mcp-server: 2263
- plugin: 1191
- skill: 825
- marketplace: 585
- collection: 120
- agent: 52

## Primary type AFTER dedup (repos)
- mcp-server: 1556
- plugin: 817
- skill: 764
- marketplace: 537
- collection: 85
- agent: 40

## Repos by discovery source family
- mcp-registry: 1736
- topic: 1478
- anthropic: 457
- anthropic-org: 189
- curated: 154
- code: 144
- marketplace-expansion: 31

## Flags (all tiers)
- product-stars: 270
- star-spike: 23
- star-anomaly: 17

## star-anomaly by tier
- new: 16
- anthropic: 1

## Metadata gaps
- repos without metadata: 157
- reasons: {'unfetched': 155, 'repo not found': 2}

## MCP-only repos excluded: 55
- n8n-io/n8n *215567* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31341* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13878* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11496* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'flowchart'] - Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI
- mcp-use/mcp-use *11106* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *9279* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *7252* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - Give your agent taste. The 21st MCP server for your editor, formerly Magic MCP: 
- darkzOGx/youtube-automation-agent *5834* ['ai-agents', 'content-automation', 'content-creation', 'nodejs', 'video-generation'] - Self-hosted YouTube automation and AI video generator. Turn a topic, article or 
- jordan-gibbs/hyperresearch *5500* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *5369* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- duty1g/x64dbg-mcp-server *3046* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2229* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1705* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- VikashLoomba/copilot-mcp *507* ['copilot', 'copilot-chat', 'mcp-server', 'modelcontextprotocol', 'vscode-extension'] - A VSCode extension that lets you find and install Agent Skills and MCP Apps to u
- raysonmeng/agent-bridge *452* ['agent-collaboration', 'claude-code', 'cli', 'codex', 'developer-tools'] - A local bridge for bidirectional collaboration between Claude Code and Codex. 连接

## Degradation
- registry complete: True (1065 pages, 106486 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 6; queries that gave up: 1
- HTTP retries (5xx/network): 100
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 1065, "fetched": 106486, "kept": 104855, "dropped": 1631, "bad": 0, "complete": true, "excluded_remote_only": 42990, "excluded_low_signal": 34781, "fallback_merged": 0, "records": 1736, "attached_existing": 186, "new_repo": 1550, "remote_only": 0, "tiers": {"official": 29, "listed": 20, "verified": 1214, "new": 223, "watch": 250}}

## Top 20 by trend_7d
- Leonxlnx/cinetic +8869 (209.17%) ['star-spike']
- morluto/rea +6862 (1.36%) []
- nextlevelbuilder/ui-ux-pro-max-skill +6576 (3.98%) []
- PopostAI/popost +6223 (123.06%) ['star-spike']
- wrong-nebula/sculta +6219 (19.15%) ['product-stars']
- kalil0321/reverse-api-engineer +5872 (98.84%) ['star-spike']
- debpalash/VoiceStudio +5789 (4.46%) ['product-stars']
- LewisOrton/tailremote +5607 (49.84%) ['star-spike', 'product-stars']
- mattpocock/skills +5386 (1.53%) []
- affaan-m/ECC +4316 (1.33%) []
- BitterSecurity/Decepticon +3936 (19.59%) ['product-stars']
- fastrepl/anarlog +3844 (36.02%) ['star-spike', 'product-stars']
- heygen-com/hyperframes +3724 (3.38%) []
- DietrichGebert/ponytail +3658 (1.69%) []
- sickn33/agentic-awesome-skills +3319 (6.41%) []
- obra/superpowers +3256 (0.96%) []
- doorlessai/explainer-video +2833 (76.92%) ['star-spike']
- pbakaus/impeccable +2760 (2.15%) []
- ruvnet/RuView +2738 (2.54%) []
- anthropics/skills +2702 (1.29%) []

## Code search vs topic search
- repos found by code search: 144
- also in topic search: 7
- code-only: 127; tiers: {'verified': 62, 'watch': 49, 'new': 16}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *212297*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *160483*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *50628*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *42260*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38637*  items=1 - 
- anthropics/rattle [skill] *33313* ['star-anomaly'] items=1 - 
- anthropics/claude-code-action [collection] *10822*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10331*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7470*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5025*  items=1 - 
- anthropics/commerce-agents [marketplace] *3625*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *714*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *702*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *500*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *298*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *227*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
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
- mattpocock/skills [plugin] *357623*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *343783*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *113960*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *64742*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *31779* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20491* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11564*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10697*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6375* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5372*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4621*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4464*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3869*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3785*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3298*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2662*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2258*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2169*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2068*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- forcedotcom/sf-skills [plugin] *1797*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- microsoft/azure-skills [plugin] *1729*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1226*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1201*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *972*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *764*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *678*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *635*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *632*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *611*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *588*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *219804*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- pbakaus/impeccable [plugin] *130975*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- JuliusBrussee/caveman [plugin,skill] *128784*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,skill] *124168*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- KnowifyLab/Understand-Anything [plugin,skill] *97690*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin,skill] *87666*  items=3 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70996* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *68496*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *44524*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37716*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *36907*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31637*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29445*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28877*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19583*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12798*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11938*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9484*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5914* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5089* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4616*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- fabio-rovai/open-ontologies [plugin] *3582*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- giancarloerra/SocratiCode [plugin,mcp-server] *3403*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,agent] *3250*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- AgriciDaniel/claude-blog [plugin] *3229*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- AminForou/mcp-gsc [plugin] *2498*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- nizos/tdd-guard [plugin,collection] *2409*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- kenryu42/cc-safety-net [plugin,collection] *2292*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2165*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1989*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *510986*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *329088*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *224067* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *171999*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *165014*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- garrytan/gstack [agent] *145829*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- vercel/next.js [marketplace] *144056* ['product-stars'] items=1 - The React Framework
- debpalash/VoiceStudio [skill] *135730* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- Leonxlnx/taste-skill [marketplace] *133653*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- addyosmani/agent-skills [marketplace] *126781*  items=1 - Production-grade engineering skills for AI coding agents.
- paperclipai/paperclip [skill,mcp-server] *124426*  items=2 - The open-source app everyone uses to manage agents at work
- browser-use/browser-use [mcp-server] *124370*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- tt-a1i/archify [skill,collection] *114151*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- nexu-io/open-design [marketplace] *113561*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *110587*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *110474*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99578* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- cheaper-inference/OmniRoute [skill] *96500*  items=1 - ~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models.
- koala73/worldmonitor [skill,mcp-server] *96208* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- storybookjs/storybook [marketplace] *92102* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- OpenMontageInc/OpenMontage [skill] *91100* ['product-stars'] items=1 - Create and edit videos with AI agents. OpenMontage is an open-source video produ
- career-ops-hq/career-ops [plugin,skill] *90679*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- cloudflare/security-audit-skill [skill] *90283*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *86923* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- ruvnet/ruflo [marketplace,mcp-server] *85260*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- blader/humanizer [marketplace] *84482*  items=1 - Agent skill that removes signs of AI-generated writing from text
- rohitg00/ai-engineering-from-scratch [skill] *84241* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- cathrynlavery/diagram-design [collection] *84070*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty
- headroomlabs-ai/headroom [marketplace] *82599*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- usestrix/strix [skill] *82212* ['product-stars'] items=1 - Open-source AI penetration testing tool to find and fix your app’s vulnerabiliti

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188730*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *181543* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *93184*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *85736* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- ComposioHQ/awesome-claude-skills [skill] *82254*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- code-yeongyu/oh-my-openagent [skill] *71644* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *61837*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *57389* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51966*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *51124*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49304* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46929* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41780*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- Yeachan-Heo/oh-my-claudecode [marketplace] *41436*  items=1 - Teams-first Multi-agent orchestration for Claude Code
- openai/codex-plugin-cc [marketplace] *36191*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- hypit-ai/hypit [skill] *33538* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- lemomo-ai/lemo-opuscar [plugin] *33367*  items=1 - A toolbox of film styles made in code for Claude Code: 99 ready to use, and your
- oraios/serena [mcp-server] *32533*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *30793*  items=1 - Skills Catalog for Codex
- getpaseo/paseo [skill] *28930*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- vercel/ai [skill] *28732* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- eyaltoledano/claude-task-master [marketplace] *28666*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- CapSoftware/Cap [mcp-server] *27129*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and 
- clockworklabs/SpacetimeDB [marketplace] *25629* ['product-stars'] items=1 - Development at the speed of light
- op7418/Humanizer-zh [skill] *25611*  items=1 - Humanizer 的汉化版本，Claude Code Skills，旨在消除文本中 AI 生成的痕迹。
- nocobase/nocobase [skill] *25393* ['product-stars'] items=1 - NocoBase is the open-source foundation for building business software with AI. W
- different-ai/openwork [mcp-server] *24885*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- bradautomates/claude-video [marketplace] *24413*  items=1 - Give Claude the ability to watch any video. /watch downloads, extracts frames, t
- longbridge/gpui-kit [marketplace] *23956* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- screenpipe/screenpipe [mcp-server] *22863*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr

## Random sample of 20 watch repos (of 560)
- jmrplens/libgen-mcp [mcp-server] *57*  items=1 - Federated search of books and papers, formatted citations, open-access retrieval reasons=['no corroborating signal'] src=['mcp-registry']
- lukabudik/alza-mcp-community [mcp-server] *108*  items=1 - Unofficial MCP server for Alza.cz: catalog search plus token-guarded account and reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- wandercom/kindex [mcp-server] *53*  items=1 - Persistent knowledge graph and MCP server for AI workflows with git-tracked proj reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- sfrangulov/minirag-mcp [mcp-server] *58*  items=1 - Local-first RAG MCP server: hybrid search over a folder of your own documents reasons=['no corroborating signal'] src=['mcp-registry']
- AaronZ345/codebase-argus [marketplace] *60*  items=1 - Multi-agent codebase review for PRs, CI, and downstream fork syncs. reasons=['no corroborating signal'] src=['topic']
- Songzhi-lab/chinese-font-selector [skill] *86*  items=1 - 全网首个中文字体专业知识包：可商用中文字体库（授权三级分类）、场景×气质选字矩阵、中英混排与排版规则。让 AI 选中文设计字体不再甩给你一堆 Inter / C reasons=['fails: pushed<=90d (129)', 'no corroborating signal'] src=['topic']
- smith-horn/skillsmith [mcp-server] *79*  items=1 - Share agent skills across your team, scan them for risk, and track what's actual reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- mnemox-ai/idea-reality-mcp [mcp-server] *840*  items=1 - Pre-build reality check. Scans GitHub, HN, npm, PyPI, Product Hunt — returns 0-1 reasons=['fails: pushed<=90d (98)'] src=['mcp-registry']
- haremank/nsfw-prompt [skill] *80*  items=1 - 成人 NSFW 图像提示词编译器（Grok L1–L5，Flux / Pony / Illustrious / NAI / SDXL / Z-Image / W reasons=['fails: pushed<=90d (114)'] src=['topic']
- NVIDIA-AI-IOT/inference_builder [plugin] *85*  items=1 - A tool for generating python inference pipeline reasons=['fails: pushed<=90d (164)'] src=['code']
- grarcht/Shuttle [mcp-server] *86*  items=1 - Android framework and solution that prevents TransactionTooLargeException crashe reasons=['fails: pushed<=90d (146)', 'no corroborating signal'] src=['mcp-registry']
- Dicklesworthstone/destructive_command_guard [skill] *6463*  items=1 - A fast Rust safety hook that blocks destructive shell, git, and filesystem comma reasons=['fails: license (NOASSERTION)'] src=['topic']
- zhangxiaoqiang1991/luopan [skill] *398*  items=1 - 行业研究 + 公司研究路由器：看清行业的钱与权力，判断公司是否值得投资或加入 reasons=['fails: pushed<=90d (161)'] src=['topic']
- aicoincom/coinos-skills [plugin] *61*  items=1 - AiCoin crypto toolkit for AI agents — 40+ tools for real-time prices, K-lines, A reasons=['fails: pushed<=90d (118)'] src=['code']
- zhuzhaoyun/Molio [mcp-server] *447*  items=1 - Read-only access to your Molio local knowledge base: search, read, browse, and A reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- tripleyak/SkillForge [skill] *923*  items=1 - A skill creator that proves its skills work. Evidence-driven skill creation for  reasons=['fails: pushed<=90d (149)'] src=['topic']
- Socialpranker/agentburn [mcp-server] *77*  items=1 - Local profiler: which usage window took you out, and where your agent's money go reasons=['no corroborating signal'] src=['mcp-registry']
- Ericyoung-183/alpha-insights [skill] *80*  items=1 - Harness-enforced AI business research skill for Claude Code and Codex Desktop reasons=['fails: pushed<=90d (180)'] src=['topic']
- kazukinagata/shinkoku [plugin,skill] *377*  items=2 - 確定申告自動化 AI エージェントプラグイン — 帳簿管理から e-Tax 入力代行まで reasons=['fails: pushed<=90d (108)'] src=['topic']
- veniceai/venice-mcp-server [mcp-server] *88*  items=1 - Images, video, music, speech and private chat from Venice AI's models, on one AP reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 6: no data None

## Rate limit
- REST calls this run (uncached): {"core": 79, "search": 131}; last seen: {"core": {"remaining": "4923", "limit": "5000"}, "search": {"remaining": "22", "limit": "30"}}
- GraphQL: 187 calls, cost 103, remaining 4819/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 5271; enriched this run: 50198