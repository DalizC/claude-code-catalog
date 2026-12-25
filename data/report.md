# Catalog report 2026-12-25
Mode: **token**; run time 2219s
Repos (deduped): 3768; flat entries before dedup: 32973

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 21911
- watch/mcp-server: 3271
- listed/plugin: 2272
- verified/mcp-server: 1621
- verified/skill: 511
- watch/skill: 480
- watch/marketplace: 460
- verified/marketplace: 401
- official/plugin: 374
- watch/plugin: 289
- watch/agent: 215
- new/skill: 189
- verified/collection: 181
- new/marketplace: 178
- verified/plugin: 159
- new/plugin: 156
- anthropic/plugin: 151
- verified/agent: 50
- new/agent: 29
- anthropic/marketplace: 14
- anthropic/collection: 4
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2186
- watch: 553
- new: 465
- official: 254
- listed: 161
- anthropic: 149

## Type AFTER dedup (items)
- mcp-server: 2244
- plugin: 1189
- skill: 821
- marketplace: 580
- collection: 120
- agent: 52

## Primary type AFTER dedup (repos)
- mcp-server: 1539
- plugin: 814
- skill: 759
- marketplace: 532
- collection: 85
- agent: 39

## Repos by discovery source family
- mcp-registry: 1717
- topic: 1465
- anthropic: 458
- anthropic-org: 189
- curated: 154
- code: 144
- marketplace-expansion: 31

## Flags (all tiers)
- product-stars: 264
- star-spike: 21
- star-anomaly: 1

## star-anomaly by tier
- new: 1

## Metadata gaps
- repos without metadata: 157
- reasons: {'unfetched': 155, 'repo not found': 2}

## MCP-only repos excluded: 56
- n8n-io/n8n *215445* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31325* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13869* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11485* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'flowchart'] - Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI
- mcp-use/mcp-use *11099* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *9236* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *7235* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/
- darkzOGx/youtube-automation-agent *5812* ['ai-agents', 'content-automation', 'content-creation', 'nodejs', 'video-generation'] - 🎬 Open-source, self-hosted AI agent that runs a YouTube channel end to end: rese
- jordan-gibbs/hyperresearch *5486* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *5353* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- duty1g/x64dbg-mcp-server *3042* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2229* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1699* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- chen9965/shift *1420* ['agent-harness', 'ai-agents', 'claude-code', 'codex', 'coding-agent'] - Open-source coding agent harness. Run competing patches in parallel, design test
- VikashLoomba/copilot-mcp *507* ['copilot', 'copilot-chat', 'mcp-server', 'modelcontextprotocol', 'vscode-extension'] - A VSCode extension that lets you find and install Agent Skills and MCP Apps to u

## Degradation
- registry complete: True (1054 pages, 105377 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 6; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 1054, "fetched": 105377, "kept": 103759, "dropped": 1618, "bad": 0, "complete": true, "excluded_remote_only": 42280, "excluded_low_signal": 34676, "fallback_merged": 0, "records": 1717, "attached_existing": 184, "new_repo": 1533, "remote_only": 0, "tiers": {"official": 29, "listed": 20, "verified": 1201, "new": 221, "watch": 246}}

## Top 20 by trend_7d
- Leonxlnx/cinetic +9357 (301.55%) ['star-spike']
- morluto/rea +6964 (1.38%) []
- PopostAI/popost +6884 (179.88%) ['star-spike']
- wrong-nebula/sculta +6176 (19.58%) ['product-stars']
- mattpocock/skills +5925 (1.69%) []
- LewisOrton/tailremote +5902 (56.32%) ['star-spike', 'product-stars']
- debpalash/VoiceStudio +5758 (4.44%) ['product-stars']
- nextlevelbuilder/ui-ux-pro-max-skill +5395 (3.27%) []
- kalil0321/reverse-api-engineer +4467 (75.78%) ['star-spike']
- BitterSecurity/Decepticon +4286 (22.11%) ['product-stars']
- fastrepl/anarlog +4066 (39.84%) ['star-spike', 'product-stars']
- affaan-m/ECC +3852 (1.19%) []
- DietrichGebert/ponytail +3843 (1.78%) []
- heygen-com/hyperframes +3749 (3.42%) []
- obra/superpowers +3469 (1.02%) []
- sickn33/agentic-awesome-skills +3265 (6.32%) []
- shanraisshan/claude-code-best-practice +2963 (4.07%) []
- doorlessai/explainer-video +2932 (89.01%) ['star-spike']
- anthropics/skills +2836 (1.36%) []
- pbakaus/impeccable +2829 (2.21%) []

## Code search vs topic search
- repos found by code search: 144
- also in topic search: 8
- code-only: 126; tiers: {'verified': 62, 'watch': 48, 'new': 16}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *211989*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *160368*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *50569*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *42229*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38596*  items=1 - 
- anthropics/claude-code-action [collection] *10434*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10321*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7462*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5023*  items=1 - 
- anthropics/commerce-agents [marketplace] *3622*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *711*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *700*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *498*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *298*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *226*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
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
- mattpocock/skills [plugin] *357047*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *343396*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *113495*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *64653*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *31551* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20471* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11559*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10690*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6376* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5372*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4612*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4459*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3865*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3778*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3290*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2660*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2247*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2164*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2067*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- forcedotcom/sf-skills [plugin] *1796*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- microsoft/azure-skills [plugin] *1729*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1223*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1195*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *972*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *764*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *677*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *634*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *633*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *611*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *588*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *219401*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- pbakaus/impeccable [plugin] *130680*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- JuliusBrussee/caveman [plugin,skill] *128637*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,skill] *124065*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- KnowifyLab/Understand-Anything [plugin,skill] *97585*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin,skill] *87417*  items=3 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70955* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *68330*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *44370*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37704*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *36805*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31619*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29442*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28837*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19576*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12793*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11923*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9481*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5911* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5087* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4613*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- fabio-rovai/open-ontologies [plugin] *3575*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- giancarloerra/SocratiCode [plugin,mcp-server] *3402*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,agent] *3250*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- AgriciDaniel/claude-blog [plugin] *3216*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- AminForou/mcp-gsc [plugin] *2493*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- nizos/tdd-guard [plugin,collection] *2408*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- kenryu42/cc-safety-net [plugin,collection] *2288*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2157*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1989*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *510116*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *328291*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *223800* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *170460*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *164731*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- garrytan/gstack [agent] *145701*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- vercel/next.js [marketplace] *144025* ['product-stars'] items=1 - The React Framework
- debpalash/VoiceStudio [skill] *135324* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- Leonxlnx/taste-skill [marketplace] *133332*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- addyosmani/agent-skills [marketplace] *126651*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *124302*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- paperclipai/paperclip [skill,mcp-server] *124209*  items=2 - The open-source app everyone uses to manage agents at work
- tt-a1i/archify [skill,collection] *113951*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- nexu-io/open-design [marketplace] *113458*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *110501*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *110394*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99570* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- cheaper-inference/OmniRoute [skill] *96199*  items=1 - ~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models.
- koala73/worldmonitor [skill,mcp-server] *96160* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- storybookjs/storybook [marketplace] *92091* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- OpenMontageInc/OpenMontage [skill] *90914* ['product-stars'] items=1 - Create and edit videos with AI agents. OpenMontage is an open-source video produ
- career-ops-hq/career-ops [plugin,skill] *90519*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- cloudflare/security-audit-skill [skill] *90117*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *86775* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- ruvnet/ruflo [marketplace,mcp-server] *85157*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- blader/humanizer [marketplace] *84252*  items=1 - Agent skill that removes signs of AI-generated writing from text
- rohitg00/ai-engineering-from-scratch [skill] *84077* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- cathrynlavery/diagram-design [collection] *83949*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty
- headroomlabs-ai/headroom [marketplace] *82557*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- usestrix/strix [skill] *82088* ['product-stars'] items=1 - Open-source AI penetration testing tool to find and fix your app’s vulnerabiliti

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188715*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *181286* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *93159*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *85685* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- ComposioHQ/awesome-claude-skills [skill] *82211*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- code-yeongyu/oh-my-openagent [skill] *71633* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *61749*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *57326* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51957*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *51110*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49298* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46930* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41760*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- Yeachan-Heo/oh-my-claudecode [marketplace] *41423*  items=1 - Teams-first Multi-agent orchestration for Claude Code
- openai/codex-plugin-cc [marketplace] *36167*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- hypit-ai/hypit [skill] *33479* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32514*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *30773*  items=1 - Skills Catalog for Codex
- getpaseo/paseo [skill] *28851*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- vercel/ai [skill] *28726* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- eyaltoledano/claude-task-master [marketplace] *28666*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- CapSoftware/Cap [mcp-server] *27086*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and 
- clockworklabs/SpacetimeDB [marketplace] *25630* ['product-stars'] items=1 - Development at the speed of light
- op7418/Humanizer-zh [skill] *25560*  items=1 - Humanizer 的汉化版本，Claude Code Skills，旨在消除文本中 AI 生成的痕迹。
- nocobase/nocobase [skill] *25378* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24877*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- bradautomates/claude-video [marketplace] *24324*  items=1 - Give Claude the ability to watch any video. /watch downloads, extracts frames, t
- longbridge/gpui-kit [marketplace] *23884* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- screenpipe/screenpipe [mcp-server] *22853*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- greensock/gsap-skills [marketplace] *20423*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl

## Random sample of 20 watch repos (of 553)
- kubeshop/testkube [mcp-server] *1695*  items=1 - MCP server for Testkube - Manage test workflows, executions, and artifacts via A reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- maxanatsko/mcp-engine-public [mcp-server] *257*  items=1 - Power BI MCP server (Supports Windows and macOS) reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- kody-hq/kody [mcp-server] *1127*  items=1 - Your agents' cloud for individuals and teams. Search, execute, packages, jobs, a reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- stefanoamorelli/fred-mcp-server [mcp-server] *136*  items=1 - Federal Reserve Economic Data (FRED) MCP Server - Access all 800,000+ economic t reasons=['fails: pushed<=90d (124)'] src=['mcp-registry']
- u-ichi/reviewable-html-workbench [marketplace] *304*  items=1 - Claude Code / Codex CLI plugin for generating reviewable HTML documents with pre reasons=['fails: pushed<=90d (105)'] src=['topic']
- haremank/nsfw-prompt [skill] *79*  items=1 - 成人 NSFW 图像提示词编译器（Grok L1–L5，Flux / Pony / Illustrious / NAI / SDXL / Z-Image / W reasons=['fails: pushed<=90d (113)'] src=['topic']
- tarunlnmiit/autopilot-jobhunt [mcp-server] *219*  items=1 - Agentic job hunt: scan careers pages, score against your resume, draft applicati reasons=['fails: pushed<=90d (96)'] src=['mcp-registry']
- nicktcode/swissgroceries-mcp [mcp-server] *55*  items=1 - Swiss grocery search, promotions, and shopping plans across Migros, Coop, Aldi,  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Ylsssq926/relic.skill [skill] *70*  items=1 - 万物皆可 Relic — 给灵魂开个 GitHub | Universal Digital Immortality Engine 🧬 reasons=['no corroborating signal'] src=['topic']
- NVIDIA-AI-IOT/inference_builder [plugin] *85*  items=1 - A tool for generating python inference pipeline reasons=['fails: pushed<=90d (163)'] src=['code']
- jordanburke/microsoft-todo-mcp-server [mcp-server] *124*  items=1 - Microsoft To Do via Graph — task lists, tasks, checklist items and reminders. reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- ZzzLc0405/photo-abstract-editorial [skill] *6226* ['product-stars'] items=1 -  reasons=['fails: pushed<=90d (128)', 'fails: license (NOASSERTION)'] src=['topic']
- zhangxiaoqiang1991/luopan [skill] *399*  items=1 - 行业研究 + 公司研究路由器：看清行业的钱与权力，判断公司是否值得投资或加入 reasons=['fails: pushed<=90d (160)'] src=['topic']
- aicoincom/coinos-skills [plugin] *61*  items=1 - AiCoin crypto toolkit for AI agents — 40+ tools for real-time prices, K-lines, A reasons=['fails: pushed<=90d (117)'] src=['code']
- xiao-villamor/PrintStash [mcp-server] *294*  items=1 - Let an AI assistant search, organize and print from your self-hosted PrintStash  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- tripleyak/SkillForge [skill] *923*  items=1 - A skill creator that proves its skills work. Evidence-driven skill creation for  reasons=['fails: pushed<=90d (148)'] src=['topic']
- a4webdev/tiacommander-mcp [mcp-server] *88*  items=1 - Siemens TIA Portal MCP server — AI-assisted PLC programming. 19 tools, 230 actio reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- arumwu/design-md-skill [skill] *71*  items=1 - A Claude/agent skill: 74 real-world brand design systems (Claude, Linear, Stripe reasons=['fails: pushed<=90d (165)', 'no corroborating signal'] src=['topic']
- nirholas/cryptocurrency.cv [plugin] *342*  items=1 - Free crypto news API aggregating 300+ sources with REST, RSS, search, sentiment  reasons=['fails: license (NOASSERTION)'] src=['topic']
- ytkoka/impersonate-proxy [mcp-server] *50*  items=1 - Switch impersonate-proxy's TLS/HTTP2 fingerprint, UA, client IP and upstream; ve reasons=['no corroborating signal'] src=['mcp-registry']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 8: no data None

## Rate limit
- REST calls this run (uncached): {"core": 105, "search": 43}; last seen: {"core": {"remaining": "4896", "limit": "5000"}, "search": {"remaining": "27", "limit": "30"}}
- GraphQL: 290 calls, cost 169, remaining 4759/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 5362; enriched this run: 48847