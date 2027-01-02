# Catalog report 2027-01-02
Mode: **token**; run time 1768s
Repos (deduped): 3871; flat entries before dedup: 34885

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 23661
- watch/mcp-server: 3350
- listed/plugin: 2272
- verified/mcp-server: 1691
- verified/skill: 523
- watch/skill: 482
- watch/marketplace: 464
- verified/marketplace: 413
- official/plugin: 374
- watch/plugin: 287
- watch/agent: 215
- verified/collection: 181
- new/marketplace: 172
- verified/plugin: 169
- new/skill: 169
- anthropic/plugin: 151
- new/plugin: 149
- verified/agent: 49
- new/agent: 32
- anthropic/marketplace: 15
- anthropic/collection: 4
- anthropic/agent: 1
- anthropic/skill: 1

## Tier AFTER dedup (repos)
- verified: 2272
- watch: 573
- new: 464
- official: 254
- listed: 158
- anthropic: 150

## Type AFTER dedup (items)
- mcp-server: 2367
- plugin: 1181
- skill: 811
- marketplace: 582
- collection: 121
- agent: 51

## Primary type AFTER dedup (repos)
- mcp-server: 1643
- plugin: 810
- skill: 752
- marketplace: 541
- collection: 85
- agent: 40

## Repos by discovery source family
- mcp-registry: 1826
- topic: 1458
- anthropic: 455
- anthropic-org: 189
- curated: 155
- code: 145
- marketplace-expansion: 27

## Flags (all tiers)
- product-stars: 272
- star-spike: 26
- star-anomaly: 2

## star-anomaly by tier
- new: 2

## Metadata gaps
- repos without metadata: 157
- reasons: {'unfetched': 155, 'repo not found': 2}

## MCP-only repos excluded: 60
- n8n-io/n8n *216260* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31435* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13918* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Albert-Weasker/niubigeo *11693* ['aeo', 'ai-search-visibility', 'ai-visibility', 'brand-monitoring', 'chatgpt-seo'] - Zero-backend GEO CLI, TypeScript SDK & AI visibility workbench for niubigeo.ai (
- Agents365-ai/drawio-skill *11562* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'flowchart'] - Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI
- mcp-use/mcp-use *11127* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *9508* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- EL4CTEO/fast-anything *8843* ['agent-skills', 'ai-agents', 'claude-code', 'codex', 'developer-tools'] - Know why your code is slow, and whether your fix worked. Performance analysis fo
- 21st-dev/magic-mcp *7360* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - Give your agent taste. The 21st MCP server for your editor, formerly Magic MCP: 
- darkzOGx/youtube-automation-agent *5972* ['ai-agents', 'content-automation', 'content-creation', 'nodejs', 'video-generation'] - Self-hosted YouTube automation and AI video generator. Turn a topic, article or 
- jordan-gibbs/hyperresearch *5643* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *5497* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- duty1g/x64dbg-mcp-server *3061* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- Inginnng/EditHere *2349* ['ai-coding', 'claude-code', 'codex', 'developer-tools', 'mcp'] - Drag UI elements directly on screenshots or video frames — send exact visual lay
- alpic-ai/skybridge *2237* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty

## Degradation
- registry complete: True (1146 pages, 114587 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 4; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 1146, "fetched": 114587, "kept": 112816, "dropped": 1771, "bad": 0, "complete": true, "excluded_remote_only": 47812, "excluded_low_signal": 36302, "fallback_merged": 0, "records": 1826, "attached_existing": 189, "new_repo": 1637, "remote_only": 0, "tiers": {"official": 29, "listed": 21, "verified": 1258, "new": 250, "watch": 268}}

## Top 20 by trend_7d
- BitterSecurity/Decepticon +10409 (43.31%) ['star-spike', 'product-stars']
- 0x0funky/agent-sprite-forge +9284 (123.28%) ['star-spike']
- morluto/rea +8770 (1.72%) []
- mattpocock/skills +7502 (2.1%) []
- Thysrael/Horizon +6901 (37.44%) ['star-spike', 'product-stars']
- kalil0321/reverse-api-engineer +6726 (56.94%) ['star-spike']
- cursor/plugins +6725 (24.19%) []
- nextlevelbuilder/ui-ux-pro-max-skill +6089 (3.54%) []
- context-dot-dev/blood-browser +5820 (941.75%) ['star-spike']
- opendatalab/MinerU +5331 (6.22%) ['product-stars']
- wrong-nebula/sculta +5103 (13.19%) ['product-stars']
- firecrawl/firecrawl +4489 (2.0%) ['product-stars']
- heygen-com/hyperframes +4395 (3.86%) []
- LewisOrton/tailremote +4378 (25.97%) ['star-spike', 'product-stars']
- Leonxlnx/cinetic +4309 (32.87%) ['star-spike']
- pbakaus/impeccable +4214 (3.22%) []
- DietrichGebert/ponytail +4195 (1.91%) []
- affaan-m/ECC +4157 (1.26%) []
- debpalash/VoiceStudio +3708 (2.73%) ['product-stars']
- DeadInternetStudios/100x-engineer-skill +3586 (36.07%) ['star-spike']

## Code search vs topic search
- repos found by code search: 145
- also in topic search: 4
- code-only: 133; tiers: {'anthropic': 1, 'verified': 70, 'watch': 47, 'new': 15}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *214337*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *161213*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *51110*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *42808*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38854*  items=1 - 
- anthropics/rattle [skill] *34873*  items=1 - 
- anthropics/claude-code-action [collection] *11350*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10389*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7559*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5033*  items=1 - 
- anthropics/commerce-agents [marketplace] *3649*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *728*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *711*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *505*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *314*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *238*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
- anthropics/claude-tag-plugins [marketplace] *93*  items=1 - Plugins that connect Claude Tag to common SaaS services, plus charting and confi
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
- mattpocock/skills [plugin] *365125*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *347071*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *118355*  items=3 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *65135*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *32215* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20577* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11606*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10752*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6385* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5402*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4690*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4510*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3890*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3835*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3335*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2693*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2316*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2188*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2073*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- forcedotcom/sf-skills [plugin] *1804*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- microsoft/azure-skills [plugin] *1741*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- superdesigndev/superdesign-skill [plugin,skill] *1316*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1235*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- awslabs/agent-plugins [plugin] *975*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *784*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *684*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- gitroomhq/postiz-agent [plugin] *638*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- duckdb/duckdb-skills [plugin] *637*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- TheQtCompanyRnD/agent-skills [plugin] *617*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *591*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *223999*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- pbakaus/impeccable [plugin] *135189*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- JuliusBrussee/caveman [plugin,skill] *129924*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,skill] *124917*  items=3 - Persistent memory system for Claude Code - seamlessly preserve context across se
- KnowifyLab/Understand-Anything [plugin,skill] *98706*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin,skill] *89383*  items=3 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *71285* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *70628*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *45664*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37807*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *37497*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31856*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29470*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *29163*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19658*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12866*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *12017*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9499*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5919* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5088* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4628*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- fabio-rovai/open-ontologies [plugin] *3718*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- giancarloerra/SocratiCode [plugin,mcp-server] *3409*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- AgriciDaniel/claude-blog [plugin] *3280*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- Chachamaru127/claude-code-harness [plugin,agent] *3254*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- AminForou/mcp-gsc [plugin] *2536*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- nizos/tdd-guard [plugin,collection] *2415*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- kenryu42/cc-safety-net [plugin,collection] *2341*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2218*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1996*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *519756*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *333245*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *228556* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *178088*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *168211*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- langgenius/dify [marketplace] *164100*  items=1 - Build Agentic workflows, RAG pipelines, with rich AI model and tool support on o
- Shubhamsaboo/awesome-llm-apps [marketplace] *150280*  items=1 - 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source.
- garrytan/gstack [agent] *146917*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- vercel/next.js [marketplace] *144256* ['product-stars'] items=1 - The React Framework
- debpalash/VoiceStudio [skill] *139438* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- Leonxlnx/taste-skill [marketplace] *136356*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- Panniantong/Agent-Reach [marketplace,mcp-server] *132307*  items=2 - Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddi
- addyosmani/agent-skills [marketplace] *127939*  items=1 - Production-grade engineering skills for AI coding agents.
- paperclipai/paperclip [skill,mcp-server] *126280*  items=2 - The open-source app everyone uses to manage agents at work
- browser-use/browser-use [mcp-server] *124860*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- tt-a1i/archify [skill,collection] *116901*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- nexu-io/open-design [marketplace] *114363*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- D4Vinci/Scrapling [mcp-server] *111323*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *111081*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99622* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- cheaper-inference/OmniRoute [skill] *98924*  items=1 - ~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models.
- koala73/worldmonitor [skill,mcp-server] *96762* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- OpenMontageInc/OpenMontage [skill] *92564* ['product-stars'] items=1 - Create and edit videos with AI agents. OpenMontage is an open-source video produ
- career-ops-hq/career-ops [plugin,skill] *92301*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- storybookjs/storybook [marketplace] *92125* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- cloudflare/security-audit-skill [skill] *91713*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *88080* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- blader/humanizer [marketplace] *86584*  items=1 - Agent skill that removes signs of AI-generated writing from text
- ruvnet/ruflo [marketplace,mcp-server] *85965*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- cathrynlavery/diagram-design [collection] *85129*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188880*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *181948* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *93374*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *91067* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- ComposioHQ/awesome-claude-skills [skill] *82635*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- code-yeongyu/oh-my-openagent [skill] *71687* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [marketplace] *62379*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *57633* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *52020*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *51212*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49370* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46927* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41880*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- Yeachan-Heo/oh-my-claudecode [marketplace] *41498*  items=1 - Teams-first Multi-agent orchestration for Claude Code
- openai/codex-plugin-cc [marketplace] *36352*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- lemomo-ai/lemo-opuscar [plugin] *35163*  items=1 - A toolbox of film styles made in code for Claude Code: 99 ready to use, and your
- hypit-ai/hypit [skill] *34009* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32684*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- getpaseo/paseo [skill] *29580*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- vercel/ai [skill] *28848* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- eyaltoledano/claude-task-master [marketplace] *28694*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- CapSoftware/Cap [mcp-server] *27433*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and 
- op7418/Humanizer-zh [skill] *26065*  items=1 - Humanizer 的汉化版本，Claude Code Skills，旨在消除文本中 AI 生成的痕迹。
- clockworklabs/SpacetimeDB [marketplace] *25640* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25517* ['product-stars'] items=1 - NocoBase is the open-source foundation for building business software with AI. W
- different-ai/openwork [mcp-server] *24965*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- bradautomates/claude-video [marketplace] *24881*  items=1 - Give Claude the ability to watch any video. /watch downloads, extracts frames, t
- longbridge/gpui-kit [marketplace] *24262* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- screenpipe/screenpipe [mcp-server] *22935*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- greensock/gsap-skills [marketplace] *20914*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl

## Random sample of 20 watch repos (of 573)
- grarcht/Shuttle [mcp-server] *86*  items=1 - Android framework and solution that prevents TransactionTooLargeException crashe reasons=['fails: pushed<=90d (153)', 'no corroborating signal'] src=['mcp-registry']
- kesslerio/attio-mcp-server [mcp-server] *69*  items=1 - AI-powered Attio CRM access. Manage contacts, companies, deals, tasks, notes and reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- goesByhc/cn-scraper-mcp [mcp-server] *100*  items=1 - MCP server for AI agents to search major Chinese internet platforms with local-f reasons=['fails: pushed<=90d (156)'] src=['mcp-registry']
- ruvnet/flow-nexus [mcp-server] *108*  items=1 - Cloud-powered AI platform with multi-agent swarms, sandboxes, and workflow autom reasons=['fails: license (None)'] src=['mcp-registry']
- jgsystemsconsulting/jgs-se-knowledge-packs [marketplace] *79*  items=1 - 65 open systems-engineering knowledge packs + 5 signposts + /se orchestrator (71 reasons=['no corroborating signal'] src=['topic']
- DigitalArchivst/Open-Genealogy [skill] *120*  items=1 - Genealogical Research Assistant and AI tools for family historians. Compare reco reasons=['fails: license (NOASSERTION)'] src=['topic']
- salvo10f/godotiq [mcp-server] *56*  items=1 - Intelligent MCP server for Godot 4. Spatial intelligence, code analysis, 35 tool reasons=['fails: pushed<=90d (151)'] src=['mcp-registry']
- marcimastro98/Xenon [mcp-server] *161*  items=1 - Widgets, themes and animated backgrounds for the Xenon dashboard: SDK, install,  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- dillydog580/animate-roblox-characters [skill] *119*  items=1 - AI-driven Roblox R6/R15 animation skill for Codex and Claude, using authentic Bl reasons=['fails: pushed<=90d (171)'] src=['topic']
- Mindgard/ai-ide-skills [plugin] *65*  items=1 -  reasons=['fails: pushed<=90d (161)', 'fails: license (NOASSERTION)'] src=['code']
- felipebasurto/viajante [mcp-server] *74*  items=1 - Flight and hotel search for the terminal, Python, and AI assistants. reasons=['no corroborating signal'] src=['mcp-registry']
- tuist/tuist [skill,mcp-server] *5901* ['product-stars'] items=2 - Tuist builds infrastructure for faster, more reliable build and test workflows a reasons=['fails: license (NOASSERTION)'] src=['mcp-registry', 'topic']
- LeonChaoX/qinyan-academic-skills [skill] *1130*  items=1 - A curated, multilingual library of 182 installable AI agent skills for end-to-en reasons=['fails: pushed<=90d (165)'] src=['topic']
- popmechanic/VibesOS [plugin] *137*  items=1 - A GUI for Claude Code that makes it easy to vibe code simple, un-hackable apps reasons=['fails: pushed<=90d (158)'] src=['code']
- triuzzi/brave-devtools-mcp [mcp-server] *63*  items=1 - MCP server and CLI for Brave DevTools reasons=['no corroborating signal'] src=['mcp-registry']
- AThevon/genjutsu [skill] *1094*  items=1 - Design skills for Claude Code and other AI agents: motion, visual identity, whol reasons=['fails: license (NOASSERTION)'] src=['topic']
- SimplyLiz/ckb [mcp-server] *116*  items=1 - Code intelligence MCP server — 80+ tools for navigation, impact analysis, and ar reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- adand-91/gpt-6-astra-skill [skill] *128*  items=1 - Astra Skill Optimizer for GPT-6/Astra project Skill and workflow adaptation reasons=['fails: pushed<=90d (108)'] src=['topic']
- KimGLee/Cambium [plugin] *432*  items=1 - Governance standard and reference toolset for LLM-maintained knowledge corpora reasons=['fails: pushed<=90d (111)', 'fails: license (NOASSERTION)'] src=['topic']
- sverklo/sverklo [mcp-server] *83*  items=1 - Local-first MCP code intelligence: 37 tools — hybrid search, blast-radius, diff  reasons=['fails: pushed<=90d (142)'] src=['mcp-registry']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 5: no data None

## Rate limit
- REST calls this run (uncached): {"core": 54, "search": 43}; last seen: {"core": {"remaining": "4948", "limit": "5000"}, "search": {"remaining": "6", "limit": "30"}}
- GraphQL: 212 calls, cost 127, remaining 4844/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 5511; enriched this run: 52481