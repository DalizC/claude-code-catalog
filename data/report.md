# Catalog report 2026-12-14
Mode: **token**; run time 1490s
Repos (deduped): 3623; flat entries before dedup: 29144

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 18394
- watch/mcp-server: 3024
- listed/plugin: 2280
- verified/mcp-server: 1516
- verified/skill: 515
- watch/skill: 478
- watch/marketplace: 448
- verified/marketplace: 387
- official/plugin: 374
- watch/plugin: 289
- watch/agent: 252
- verified/collection: 194
- new/skill: 178
- new/marketplace: 170
- verified/plugin: 161
- new/plugin: 159
- anthropic/plugin: 150
- verified/agent: 56
- new/agent: 42
- anthropic/marketplace: 14
- anthropic/collection: 4
- watch/collection: 3
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2086
- watch: 547
- new: 425
- official: 254
- listed: 163
- anthropic: 148

## Type AFTER dedup (items)
- mcp-server: 2095
- plugin: 1201
- skill: 823
- marketplace: 558
- collection: 122
- agent: 57

## Primary type AFTER dedup (repos)
- mcp-server: 1403
- plugin: 820
- skill: 763
- marketplace: 505
- collection: 88
- agent: 44

## Repos by discovery source family
- mcp-registry: 1574
- topic: 1432
- anthropic: 460
- anthropic-org: 188
- code: 166
- curated: 156
- marketplace-expansion: 34

## Flags (all tiers)
- product-stars: 257
- star-spike: 10

## star-anomaly by tier
- none: 0

## Metadata gaps
- repos without metadata: 155
- reasons: {'unfetched': 154, 'repo not found': 1}

## MCP-only repos excluded: 55
- n8n-io/n8n *214072* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31170* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13751* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11270* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'claude-code'] - Agent skill that turns natural language, code, Terraform/K8s, SQL, OpenAPI, Asyn
- mcp-use/mcp-use *11074* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *8801* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *7012* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/
- jordan-gibbs/hyperresearch *5337* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *4990* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- stickerdaniel/linkedin-mcp-server *4480* ['linkedin', 'linkedin-scraper', 'mcp', 'mcp-server', 'linkedin-mcp'] - Open-source MCP server for LinkedIn. Give any MCP-compatible AI agent access to 
- duty1g/x64dbg-mcp-server *2988* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2225* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1583* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- study8677/repobrain *1365* ['claude-code', 'codex-cli', 'developer-tools', 'mcp-server', 'windsurf'] - Local code context for AI coding agents. Trace HTTP, gRPC and event dependencies
- VikashLoomba/copilot-mcp *507* ['copilot', 'copilot-chat', 'mcp-server', 'modelcontextprotocol', 'vscode-extension'] - A VSCode extension that lets you find and install Agent Skills and MCP Apps to u

## Degradation
- registry complete: True (920 pages, 91931 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 5; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 920, "fetched": 91931, "kept": 90591, "dropped": 1340, "bad": 0, "complete": true, "excluded_remote_only": 35418, "excluded_low_signal": 32239, "fallback_merged": 0, "records": 1574, "attached_existing": 176, "new_repo": 1398, "remote_only": 0, "tiers": {"official": 28, "listed": 20, "verified": 1106, "new": 186, "watch": 234}}

## Top 20 by trend_7d
- hindsightai/hindsight +7410 (11.35%) ['product-stars']
- morluto/rea +6998 (1.42%) []
- DietrichGebert/ponytail +6248 (3.03%) []
- heygen-com/hyperframes +5452 (5.63%) []
- mattpocock/skills +5108 (1.5%) []
- tt-a1i/archify +5104 (4.88%) []
- affaan-m/ECC +4709 (1.48%) []
- RinDig/icm-architect +4501 (59.43%) ['star-spike']
- mksglu/context-mode +4450 (12.73%) []
- cloudflare/security-audit-skill +4349 (5.25%) []
- BitterSecurity/Decepticon +4332 (54.31%) ['star-spike', 'product-stars']
- obra/superpowers +3400 (1.02%) []
- nextlevelbuilder/ui-ux-pro-max-skill +3393 (2.12%) []
- pbakaus/impeccable +3100 (2.52%) []
- lemomo-ai/lemo-opuscar +3051 (11.54%) []
- heydamir/unslop +2898 (10.72%) []
- koala73/worldmonitor +2795 (3.05%) ['product-stars']
- Graphify-Labs/graphify +2766 (1.75%) []
- mvanhorn/last30days-skill +2642 (3.24%) []
- blader/humanizer +2637 (3.39%) []

## Code search vs topic search
- repos found by code search: 166
- also in topic search: 7
- code-only: 146; tiers: {'verified': 77, 'watch': 51, 'new': 18}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *207831*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *159197*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *49831*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *41847*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38035*  items=1 - 
- anthropics/claude-code-action [collection] *10308*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10241*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7344*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5014*  items=1 - 
- anthropics/commerce-agents [marketplace] *3591*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *695*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *677*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *475*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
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
- mattpocock/skills [plugin] *346541*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *337443*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *102223*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *63581*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *30541* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20230* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11501*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10606*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6365* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5332*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4453*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4407*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3813*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3670*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3245*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2631*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2163*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,marketplace,mcp-server] *2133*  items=4 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2045*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- microsoft/azure-skills [plugin] *1711*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- forcedotcom/sf-skills [plugin] *1612*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1215*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1142*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *962*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *742*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *669*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *633*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *617*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *596*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *583*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *212334*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- JuliusBrussee/caveman [plugin,skill] *126617*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- pbakaus/impeccable [plugin] *126238*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- thedotmack/claude-mem [plugin,skill] *122829*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- Egonex-AI/Understand-Anything [plugin,skill] *96349*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin] *84205*  items=1 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70452* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *66177*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *39400*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37542*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *35739*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31252*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29378*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28347*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19475*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12690*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11736*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9462*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5896* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5083* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4570*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- giancarloerra/SocratiCode [plugin,mcp-server] *3402*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- Chachamaru127/claude-code-harness [plugin,agent] *3244*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- fabio-rovai/open-ontologies [plugin] *3238*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- AgriciDaniel/claude-blog [plugin] *3097*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- nizos/tdd-guard [plugin,collection] *2403*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- AminForou/mcp-gsc [plugin] *2398*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- kenryu42/cc-safety-net [plugin,collection] *2229*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2056*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1980*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *498643*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *322531*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *220131* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *163430*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *160674*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- vercel/next.js [marketplace] *144021* ['product-stars'] items=1 - The React Framework
- garrytan/gstack [agent] *143918*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- Leonxlnx/taste-skill [marketplace] *129038*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- addyosmani/agent-skills [marketplace] *124629*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *123410*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- paperclipai/paperclip [skill,mcp-server] *121658*  items=2 - The open-source app everyone uses to manage agents at work
- nexu-io/open-design [marketplace] *112166*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- tt-a1i/archify [skill,collection] *109788*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- D4Vinci/Scrapling [mcp-server] *109338*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *107329*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99484* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- koala73/worldmonitor [skill,mcp-server] *94364* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- cheaper-inference/OmniRoute [skill] *93952*  items=1 - ~11.8B free tokens a month. 505 providers, 76 with free access. 297 free models.
- storybookjs/storybook [marketplace] *91942* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- career-ops-hq/career-ops [plugin,skill] *88309*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- OpenMontageInc/OpenMontage [skill] *87452*  items=1 - World's first open-source, agentic video production system. 12 production pipeli
- cloudflare/security-audit-skill [skill] *87210*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *84465* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- ruvnet/ruflo [marketplace,mcp-server] *84272*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- rohitg00/ai-engineering-from-scratch [skill] *83198* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- headroomlabs-ai/headroom [marketplace] *82042*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- cathrynlavery/diagram-design [collection] *81964*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty
- netdata/netdata [mcp-server] *81896*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano
- shareAI-lab/learn-claude-code [collection] *81646*  items=1 - A really interesting analysis of how coding agents like Claude Code are designed
- ComposioHQ/awesome-claude-skills [skill] *81599*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188500*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *179981* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *92846*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *85172* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- code-yeongyu/oh-my-openagent [skill] *71512* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [plugin] *60694*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *56651* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51845*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *50927*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49165* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46934* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41547*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- openai/codex-plugin-cc [marketplace] *35914*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- zarazhangrui/frontend-slides [marketplace] *34450*  items=1 - Create beautiful slides on the web using a coding agent's frontend skills
- hypit-ai/hypit [skill] *33242* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32211*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *29606*  items=1 - Skills Catalog for Codex
- eyaltoledano/claude-task-master [marketplace] *28620*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- vercel/ai [skill] *28543* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- getpaseo/paseo [skill] *28007*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- clockworklabs/SpacetimeDB [marketplace] *25590* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25267* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24770*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- screenpipe/screenpipe [mcp-server] *22771*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- longbridge/gpui-kit [marketplace] *22389* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- tanweai/pua [marketplace] *19990* ['product-stars'] items=1 - 你是一个曾经被寄予厚望的 P8 级工程师。Anthropic 当初给你定级的时候，对你的期望是很高的。 一个agent使用的高能动性的skill。 Your A
- greensock/gsap-skills [marketplace] *19926*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl
- windmill-labs/windmill [mcp-server] *19096*  items=1 - Run Windmill scripts and flows and manage jobs, schedules, resources and variabl
- Canner/WrenAI [skill] *18546* ['product-stars'] items=1 - GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL throug
- architecture-decision-record/architecture-decision-record [skill] *17646* ['product-stars'] items=1 - Architecture decision record (ADR) examples for software planning, IT leadership

## Random sample of 20 watch repos (of 547)
- jumodada/Drissionpage-MCP-Server [mcp-server] *482*  items=1 - Local browser automation for MCP clients powered by DrissionPage. reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- marmikshah/atelier [mcp-server] *109*  items=1 - Offline, headless pixel-art editor: draw, animate, inspect, and export sprites a reasons=['no corroborating signal'] src=['mcp-registry']
- js713-lab/sonic-match-mcp [mcp-server] *153*  items=1 - Analyze video mood and pace, then recommend license-safe BGM with a mix spec. reasons=['no corroborating signal'] src=['mcp-registry']
- sonpiaz/watch-cli [mcp-server] *264*  items=1 - Hand any social video to your AI agent — frames + transcript bundled. MCP server reasons=['fails: pushed<=90d (92)'] src=['mcp-registry']
- haremank/nsfw-prompt [skill] *62*  items=1 - 成人 NSFW 图像提示词编译器（Grok L1–L5，Flux / Pony / Illustrious / NAI / SDXL / Z-Image / W reasons=['fails: pushed<=90d (102)'] src=['topic']
- aaaronmiller/create-viral-content [skill] *108*  items=1 - Agent Skill for viral social content that reads as human: hooks, titles, thumbna reasons=['fails: license (None)'] src=['topic']
- sverklo/sverklo [mcp-server] *83*  items=1 - Local-first MCP code intelligence: 37 tools — hybrid search, blast-radius, diff  reasons=['fails: pushed<=90d (123)'] src=['mcp-registry']
- n1m21n/Infinite [mcp-server] *366*  items=1 - Infinite audiovisual engine for AI agents: sound, shaders and video patches. Fre reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- DigitalArchivst/Open-Genealogy [skill] *105*  items=1 - Genealogical Research Assistant and AI tools for family historians. Compare reco reasons=['fails: license (NOASSERTION)'] src=['topic']
- Case211/skill-remnawave-xray [plugin] *75*  items=1 - Claude Code skill/plugin: Remnawave + Xray Reality/Vision + Caddy selfsteal + mi reasons=['fails: pushed<=90d (124)'] src=['code']
- jgravelle/jdatamunch-mcp [mcp-server] *85*  items=1 - Tabular data retrieval. Index CSV/Excel, query rows, aggregate. 99%+ savings vs  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- jihe520/MathModelAgent [skill] *6492*  items=1 - 🤖📐专为数学建模设计的 Agent & skills ,自动完成数学建模，生成一份完整的可以直接提交的论文。 An Agent Designed for Mat reasons=['fails: license (None)'] src=['topic']
- jihe520/social-push [skill] *554*  items=1 - 🤖 AI social-media automation skill | Self-evolution workflows | AI 社交媒体自动化 skill reasons=['fails: pushed<=90d (168)', 'fails: license (None)'] src=['topic']
- trussary/vietnamese-language-skill [plugin] *110*  items=1 - Agent Skills that make Claude write Vietnamese a Vietnamese professional would a reasons=['fails: pushed<=90d (102)'] src=['code']
- Ar9av/PaperOrchestra [skill] *838*  items=1 - An automated AI research-paper writer based off Google's PaperOrchestra paper's  reasons=['fails: license (NOASSERTION)'] src=['topic']
- Socialpranker/agentburn [mcp-server] *77*  items=1 - Local profiler: which usage window took you out, and where your agent's money go reasons=['no corroborating signal'] src=['mcp-registry']
- gokuscraper/free-oracle-arm-skill [skill] *92*  items=1 - AI agent skill for auto-grabbing Oracle Cloud Free Tier ARM instances. AI引导你自动抢甲 reasons=['fails: pushed<=90d (141)'] src=['topic']
- ferdinandobons/brand-docs [plugin] *316*  items=1 - BrandDocs is a set of agent skills that learn your existing Word, PowerPoint and reasons=['fails: pushed<=90d (156)'] src=['topic']
- zazencodes/random-number-mcp [mcp-server] *50*  items=1 - Essential random number generation utilities from the Python standard library reasons=['fails: pushed<=90d (148)'] src=['mcp-registry']
- chengzhongwei/Prompt-sensei [skill] *110*  items=1 - Local-first prompt coach for Claude Code and Codex that improves prompts, observ reasons=['fails: pushed<=90d (153)'] src=['topic']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 4: no data None

## Rate limit
- REST calls this run (uncached): {"core": 55, "search": 43}; last seen: {"core": {"remaining": "4945", "limit": "5000"}, "search": {"remaining": "29", "limit": "30"}}
- GraphQL: 176 calls, cost 100, remaining 4826/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 4916; enriched this run: 45531