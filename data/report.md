# Catalog report 2026-12-29
Mode: **token**; run time 2171s
Repos (deduped): 3835; flat entries before dedup: 34145

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 22963
- watch/mcp-server: 3331
- listed/plugin: 2272
- verified/mcp-server: 1668
- verified/skill: 517
- watch/skill: 477
- watch/marketplace: 461
- verified/marketplace: 406
- official/plugin: 374
- watch/plugin: 287
- watch/agent: 221
- new/marketplace: 186
- verified/collection: 181
- new/skill: 179
- new/plugin: 163
- verified/plugin: 154
- anthropic/plugin: 151
- verified/agent: 49
- new/agent: 27
- anthropic/marketplace: 14
- anthropic/collection: 4
- anthropic/agent: 1
- anthropic/skill: 1

## Tier AFTER dedup (repos)
- verified: 2231
- watch: 562
- new: 480
- official: 254
- listed: 158
- anthropic: 150

## Type AFTER dedup (items)
- mcp-server: 2318
- plugin: 1181
- skill: 813
- marketplace: 585
- collection: 120
- agent: 51

## Primary type AFTER dedup (repos)
- mcp-server: 1601
- plugin: 812
- skill: 752
- marketplace: 545
- collection: 85
- agent: 40

## Repos by discovery source family
- mcp-registry: 1783
- topic: 1474
- anthropic: 455
- anthropic-org: 189
- curated: 154
- code: 137
- marketplace-expansion: 26

## Flags (all tiers)
- product-stars: 271
- star-spike: 25
- star-anomaly: 2

## star-anomaly by tier
- new: 2

## Metadata gaps
- repos without metadata: 157
- reasons: {'unfetched': 155, 'repo not found': 2}

## MCP-only repos excluded: 58
- n8n-io/n8n *215892* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31386* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13886* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11528* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'flowchart'] - Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI
- Albert-Weasker/niubigeo *11520* ['aeo', 'ai-search-visibility', 'ai-visibility', 'brand-monitoring', 'chatgpt-seo'] - Zero-backend GEO CLI, TypeScript SDK & AI visibility workbench for niubigeo.ai (
- mcp-use/mcp-use *11112* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *9393* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *7307* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - Give your agent taste. The 21st MCP server for your editor, formerly Magic MCP: 
- darkzOGx/youtube-automation-agent *5883* ['ai-agents', 'content-automation', 'content-creation', 'nodejs', 'video-generation'] - Self-hosted YouTube automation and AI video generator. Turn a topic, article or 
- jordan-gibbs/hyperresearch *5549* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *5431* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- duty1g/x64dbg-mcp-server *3050* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2232* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1735* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- VikashLoomba/copilot-mcp *507* ['copilot', 'copilot-chat', 'mcp-server', 'modelcontextprotocol', 'vscode-extension'] - A VSCode extension that lets you find and install Agent Skills and MCP Apps to u

## Degradation
- registry complete: True (1101 pages, 110082 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 9; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 1101, "fetched": 110082, "kept": 108396, "dropped": 1686, "bad": 0, "complete": true, "excluded_remote_only": 45158, "excluded_low_signal": 35276, "fallback_merged": 0, "records": 1783, "attached_existing": 188, "new_repo": 1595, "remote_only": 0, "tiers": {"official": 29, "listed": 21, "verified": 1238, "new": 239, "watch": 256}}

## Top 20 by trend_7d
- nextlevelbuilder/ui-ux-pro-max-skill +8482 (5.09%) []
- kalil0321/reverse-api-engineer +8070 (118.89%) ['star-spike']
- morluto/rea +7453 (1.47%) []
- Thysrael/Horizon +6807 (42.21%) ['star-spike', 'product-stars']
- BitterSecurity/Decepticon +6639 (30.11%) ['star-spike', 'product-stars']
- LewisOrton/tailremote +6472 (49.39%) ['star-spike', 'product-stars']
- Leonxlnx/cinetic +6058 (65.32%) ['star-spike']
- wrong-nebula/sculta +5940 (16.77%) ['product-stars']
- mattpocock/skills +4860 (1.37%) []
- affaan-m/ECC +4788 (1.47%) []
- 0x0funky/agent-sprite-forge +4402 (63.44%) ['star-spike']
- PopostAI/popost +4281 (52.09%) ['star-spike']
- heygen-com/hyperframes +4155 (3.72%) []
- debpalash/VoiceStudio +3860 (2.89%) ['product-stars']
- google-gemini/demolab +3462 (41.97%) ['star-spike']
- DietrichGebert/ponytail +3437 (1.58%) []
- obra/superpowers +3211 (0.94%) []
- opendatalab/MinerU +3051 (3.57%) ['product-stars']
- pbakaus/impeccable +2950 (2.28%) []
- NVlabs/nanolize +2800 (175.77%) ['star-spike']

## Code search vs topic search
- repos found by code search: 137
- also in topic search: 7
- code-only: 123; tiers: {'verified': 62, 'watch': 48, 'new': 13}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *213254*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *160842*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *50871*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *42349*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38753*  items=1 - 
- anthropics/rattle [skill] *34161*  items=1 - 
- anthropics/claude-code-action [collection] *11302*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10355*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7535*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5031*  items=1 - 
- anthropics/commerce-agents [marketplace] *3634*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *720*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *707*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *502*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *308*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *233*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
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
- mattpocock/skills [plugin] *359681*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *345168*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *115813*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *64921*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *32001* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20532* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11584*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10717*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6379* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5380*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4656*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4480*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3875*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3809*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3318*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2679*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2282*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2175*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2073*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- forcedotcom/sf-skills [plugin] *1799*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- microsoft/azure-skills [plugin] *1733*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1230*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1219*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *974*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *777*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *681*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *636*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *634*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *615*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *589*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *221330*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- pbakaus/impeccable [plugin] *132319*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- JuliusBrussee/caveman [plugin,skill] *129285*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,skill] *124466*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- KnowifyLab/Understand-Anything [plugin,skill] *98129*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin,skill] *88530*  items=3 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *71114* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *69164*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *45065*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37757*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *37188*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31727*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29454*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28977*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19613*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12835*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11974*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9488*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5916* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5089* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4624*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- fabio-rovai/open-ontologies [plugin] *3614*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- giancarloerra/SocratiCode [plugin,mcp-server] *3402*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- AgriciDaniel/claude-blog [plugin] *3254*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- Chachamaru127/claude-code-harness [plugin,agent] *3250*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- AminForou/mcp-gsc [plugin] *2521*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- nizos/tdd-guard [plugin,collection] *2409*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- kenryu42/cc-safety-net [plugin,collection] *2319*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2188*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1994*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *514448*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *331201*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *225124* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *175037*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *166087*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- langgenius/dify [marketplace] *163896*  items=1 - Build Agentic workflows, RAG pipelines, with rich AI model and tool support on o
- Shubhamsaboo/awesome-llm-apps [marketplace] *149839*  items=1 - 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source.
- garrytan/gstack [agent] *146264*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- vercel/next.js [marketplace] *144169* ['product-stars'] items=1 - The React Framework
- debpalash/VoiceStudio [skill] *137350* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- Leonxlnx/taste-skill [marketplace] *134707*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- Panniantong/Agent-Reach [marketplace,mcp-server] *129029*  items=2 - Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddi
- addyosmani/agent-skills [marketplace] *127252*  items=1 - Production-grade engineering skills for AI coding agents.
- paperclipai/paperclip [skill,mcp-server] *125074*  items=2 - The open-source app everyone uses to manage agents at work
- browser-use/browser-use [mcp-server] *124605*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- tt-a1i/archify [skill,collection] *115097*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- nexu-io/open-design [marketplace] *113901*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *110921*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *110740*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99612* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- cheaper-inference/OmniRoute [skill] *97451*  items=1 - ~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models.
- koala73/worldmonitor [skill,mcp-server] *96388* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- storybookjs/storybook [marketplace] *92120* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- OpenMontageInc/OpenMontage [skill] *91714* ['product-stars'] items=1 - Create and edit videos with AI agents. OpenMontage is an open-source video produ
- career-ops-hq/career-ops [plugin,skill] *91404*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- cloudflare/security-audit-skill [skill] *90903*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *87522* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- ruvnet/ruflo [marketplace,mcp-server] *85575*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- blader/humanizer [marketplace] *85466*  items=1 - Agent skill that removes signs of AI-generated writing from text
- cathrynlavery/diagram-design [collection] *84585*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188806*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *181743* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *93277*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *88578* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- ComposioHQ/awesome-claude-skills [skill] *82433*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- code-yeongyu/oh-my-openagent [skill] *71669* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *62065*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *57487* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51985*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *51174*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49338* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46930* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41817*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- Yeachan-Heo/oh-my-claudecode [marketplace] *41456*  items=1 - Teams-first Multi-agent orchestration for Claude Code
- openai/codex-plugin-cc [marketplace] *36283*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- lemomo-ai/lemo-opuscar [plugin] *34236*  items=1 - A toolbox of film styles made in code for Claude Code: 99 ready to use, and your
- hypit-ai/hypit [skill] *33758* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32599*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *30876*  items=1 - Skills Catalog for Codex
- getpaseo/paseo [skill] *29136*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- vercel/ai [skill] *28782* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- eyaltoledano/claude-task-master [marketplace] *28679*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- CapSoftware/Cap [mcp-server] *27243*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and 
- op7418/Humanizer-zh [skill] *25841*  items=1 - Humanizer 的汉化版本，Claude Code Skills，旨在消除文本中 AI 生成的痕迹。
- clockworklabs/SpacetimeDB [marketplace] *25631* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25437* ['product-stars'] items=1 - NocoBase is the open-source foundation for building business software with AI. W
- different-ai/openwork [mcp-server] *24915*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- bradautomates/claude-video [marketplace] *24611*  items=1 - Give Claude the ability to watch any video. /watch downloads, extracts frames, t
- longbridge/gpui-kit [marketplace] *24086* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- screenpipe/screenpipe [mcp-server] *22896*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr

## Random sample of 20 watch repos (of 562)
- jordanburke/microsoft-todo-mcp-server [mcp-server] *125*  items=1 - Microsoft To Do via Graph — task lists, tasks, checklist items and reminders. reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- manusa/podman-mcp-server [mcp-server] *89*  items=1 - A Model Context Protocol (MCP) server for container runtimes (Podman and Docker) reasons=['fails: pushed<=90d (130)'] src=['mcp-registry']
- jnMetaCode/shellward [mcp-server] *144*  items=1 - AI agent security: 7 MCP tools for injection detection, PII scanning, command sa reasons=['fails: pushed<=90d (91)'] src=['mcp-registry']
- vectora-foundry/native-devtools-mcp [mcp-server] *144*  items=1 - MCP server for desktop, browser (CDP), and Android automation. Screenshot, OCR,  reasons=['fails: pushed<=90d (95)'] src=['mcp-registry']
- u-ichi/reviewable-html-workbench [marketplace] *304*  items=1 - Claude Code / Codex CLI plugin for generating reviewable HTML documents with pre reasons=['fails: pushed<=90d (109)'] src=['topic']
- jgsystemsconsulting/jgs-se-knowledge-packs [marketplace] *79*  items=1 - 65 open systems-engineering knowledge packs + 5 signposts + /se orchestrator (71 reasons=['no corroborating signal'] src=['topic']
- smith-horn/skillsmith [mcp-server] *79*  items=1 - Share agent skills across your team, scan them for risk, and track what's actual reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- modelcontextprotocol/servers [mcp-server] *93277*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- Ylsssq926/relic.skill [skill] *70*  items=1 - 万物皆可 Relic — 给灵魂开个 GitHub | Universal Digital Immortality Engine 🧬 reasons=['no corroborating signal'] src=['topic']
- Case211/skill-remnawave-xray [plugin] *77*  items=1 - Claude Code skill/plugin: Remnawave + Xray Reality/Vision + Caddy selfsteal + mi reasons=['fails: pushed<=90d (139)'] src=['code']
- houtini-ai/seo-audit [mcp-server] *117*  items=1 - SEO console for Claude: audits, content planning, keyword and link research, AI  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- diffusionstudio/lottie [skill] *5948*  items=1 - Generate production-ready Lottie animations with Claude Code or Codex reasons=['fails: pushed<=90d (156)'] src=['topic']
- smixs/humanizer-ru [skill] *271*  items=1 - Skill для AI-агентов (Claude Code, Codex, OpenClaw, Hermes): убирает 37 признако reasons=['fails: pushed<=90d (97)'] src=['topic']
- gotalab/goal-setter-skill [plugin] *107*  items=1 - Shape rough requests into evidence-backed /goal completion contracts — an Agent  reasons=['fails: pushed<=90d (129)', 'no corroborating signal'] src=['code']
- zazencodes/random-number-mcp [mcp-server] *50*  items=1 - Essential random number generation utilities from the Python standard library reasons=['fails: pushed<=90d (163)'] src=['mcp-registry']
- tripleyak/SkillForge [skill] *921*  items=1 - A skill creator that proves its skills work. Evidence-driven skill creation for  reasons=['fails: pushed<=90d (152)'] src=['topic']
- SpeedPainterOrg/explainer-video [mcp-server] *65*  items=1 - Turn text, notes, or documents into narrated hand-drawn whiteboard explainer vid reasons=['fails: license (None)'] src=['mcp-registry']
- masterball-w/A-writer-should-do [skill] *64*  items=1 - 一个框架化蒸馏作家的skill reasons=['no corroborating signal'] src=['topic']
- Ibrahim-3d/orchestrator-supaconductor [plugin] *381*  items=1 - Multi-agent orchestration system for Claude Code with parallel execution, automa reasons=['fails: pushed<=90d (92)'] src=['topic']
- usertour/usertour [mcp-server] *2353*  items=1 - Official Usertour MCP Server for in-app onboarding: flows, checklists, surveys,  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 6: no data None

## Rate limit
- REST calls this run (uncached): {"core": 55, "search": 43}; last seen: {"core": {"remaining": "4946", "limit": "5000"}, "search": {"remaining": "27", "limit": "30"}}
- GraphQL: 253 calls, cost 149, remaining 4923/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 5374; enriched this run: 50784