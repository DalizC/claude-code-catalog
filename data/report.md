# Catalog report 2026-12-21
Mode: **token**; run time 1658s
Repos (deduped): 3722; flat entries before dedup: 31692

## Tier x type BEFORE dedup (flat entries)
- new/mcp-server: 20703
- watch/mcp-server: 3180
- listed/plugin: 2272
- verified/mcp-server: 1582
- verified/skill: 510
- watch/skill: 482
- watch/marketplace: 447
- verified/marketplace: 398
- official/plugin: 374
- watch/plugin: 289
- watch/agent: 253
- verified/collection: 192
- new/skill: 187
- new/marketplace: 180
- new/plugin: 160
- verified/plugin: 157
- anthropic/plugin: 150
- verified/agent: 56
- new/agent: 40
- anthropic/marketplace: 14
- watch/collection: 5
- anthropic/collection: 4
- anthropic/agent: 1

## Tier AFTER dedup (repos)
- verified: 2146
- watch: 558
- new: 455
- official: 254
- listed: 161
- anthropic: 148

## Type AFTER dedup (items)
- mcp-server: 2195
- plugin: 1189
- skill: 824
- marketplace: 574
- collection: 123
- agent: 57

## Primary type AFTER dedup (repos)
- mcp-server: 1490
- plugin: 814
- skill: 764
- marketplace: 522
- collection: 88
- agent: 44

## Repos by discovery source family
- mcp-registry: 1663
- topic: 1458
- anthropic: 458
- anthropic-org: 188
- curated: 157
- code: 154
- marketplace-expansion: 33

## Flags (all tiers)
- product-stars: 266
- star-spike: 13
- star-anomaly: 1

## star-anomaly by tier
- new: 1

## Metadata gaps
- repos without metadata: 155
- reasons: {'unfetched': 154, 'repo not found': 1}

## MCP-only repos excluded: 56
- n8n-io/n8n *214809* ['automation', 'ipaas', 'n8n', 'workflow', 'typescript'] - Fair-code workflow automation platform with native AI capabilities. Combine visu
- assafelovic/gpt-researcher *31264* ['ai', 'python', 'agent', 'automation', 'research'] - An autonomous agent that conducts deep research on any data using any LLM provid
- mrexodia/ida-pro-mcp *13828* ['ida-plugin', 'ida-pro', 'mcp', 'mcp-server', 'modelcontextprotocol'] - AI-powered reverse engineering assistant that bridges IDA Pro with language mode
- Agents365-ai/drawio-skill *11352* ['drawio', 'diagram', 'agent-skills', 'architecture-diagram', 'flowchart'] - Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI
- mcp-use/mcp-use *11086* ['mcp', 'model-context-protocol', 'apps-sdk', 'mcp-apps', 'mcp-inspector'] - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Serve
- qybaihe/bla *9045* ['adversarial-ai', 'claude-code', 'cursor', 'electron-security', 'llm-security'] - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & C
- 21st-dev/magic-mcp *7156* ['21st', 'claude', 'cursor', 'mcp', 'model-context-protocol'] - It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/
- jordan-gibbs/hyperresearch *5436* ['agents', 'agentskills', 'claude-code', 'deep-research', 'deep-research-agent'] - Convert Claude Code or Codex into the most intelligent Deep Research Agent. Coll
- Minglink/dsh-infinite-gen-5 *5186* ['deepseek', 'deepseek-harness', 'ai-agent', 'antigravity', 'binary-analysis'] - 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek 
- duty1g/x64dbg-mcp-server *3018* ['ai-agents', 'ai-debugging', 'binary-analysis', 'claude', 'claude-code'] - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg tha
- alpic-ai/skybridge *2227* ['agent', 'ai', 'apps-sdk', 'chatgpt', 'claude'] - Skybridge is a full-stack TypeScript framework for MCP Apps and ChatGPT Apps. Ty
- dansugc/reverse-engineer-marketing *1660* ['ad-library', 'ai-agents', 'claude-code', 'codex', 'competitor-analysis'] - Paste a link, get the whole marketing machine behind it: paid ads, organic socia
- chen9965/shift *1392* ['agent-harness', 'ai-agents', 'claude-code', 'codex', 'coding-agent'] - Open-source coding agent harness. Run competing patches in parallel, design test
- study8677/repobrain *1377* ['claude-code', 'codex-cli', 'developer-tools', 'mcp-server', 'windsurf'] - Local code context for AI coding agents. Trace HTTP, gRPC and event dependencies
- VikashLoomba/copilot-mcp *507* ['copilot', 'copilot-chat', 'mcp-server', 'modelcontextprotocol', 'vscode-extension'] - A VSCode extension that lets you find and install Agent Skills and MCP Apps to u

## Degradation
- registry complete: True (1005 pages, 100495 entries)
- MCP servers merged from the previous catalog (not re-fetched): 0
- GraphQL 403s: 0 (secondary rate limit: 0); retries: 5; queries that gave up: 1
- HTTP retries (5xx/network): 0
- repos with stale metadata reused from the previous catalog (meta_stale): 0

## MCP Registry
- {"pages": 1005, "fetched": 100495, "kept": 98959, "dropped": 1536, "bad": 0, "complete": true, "excluded_remote_only": 39653, "excluded_low_signal": 33841, "fallback_merged": 0, "records": 1663, "attached_existing": 179, "new_repo": 1484, "remote_only": 0, "tiers": {"official": 28, "listed": 21, "verified": 1160, "new": 211, "watch": 243}}

## Top 20 by trend_7d
- wrong-nebula/sculta +10145 (41.89%) ['star-spike', 'product-stars']
- heygen-com/hyperframes +8942 (8.75%) []
- BitterSecurity/Decepticon +8928 (72.54%) ['star-spike', 'product-stars']
- mattpocock/skills +7463 (2.15%) []
- morluto/rea +7223 (1.45%) []
- Leonxlnx/cinetic +5474 (296.21%) ['star-spike']
- DietrichGebert/ponytail +4991 (2.35%) []
- shanraisshan/claude-code-best-practice +4653 (6.66%) []
- obra/superpowers +3970 (1.18%) []
- mksglu/context-mode +3960 (10.05%) []
- affaan-m/ECC +3315 (1.03%) []
- tt-a1i/archify +3006 (2.74%) []
- hindsightai/hindsight +2770 (3.81%) ['product-stars']
- pbakaus/impeccable +2733 (2.16%) []
- Leonxlnx/taste-skill +2725 (2.11%) []
- nextlevelbuilder/ui-ux-pro-max-skill +2702 (1.65%) []
- Graphify-Labs/graphify +2623 (1.63%) []
- OpenMontageInc/OpenMontage +2618 (2.99%) ['product-stars']
- blader/humanizer +2554 (3.18%) []
- cursor/plugins +2540 (10.5%) []

## Code search vs topic search
- repos found by code search: 154
- also in topic search: 10
- code-only: 134; tiers: {'verified': 65, 'watch': 50, 'new': 19}

## Top 30 by stars: anthropic
- anthropics/skills [marketplace,collection] *210314*  items=2 - Anthropic example skills
- anthropics/claude-code [marketplace,agent] *159924*  items=2 - Anthropic's Claude Code plugins, installed from the claude-plugins-official repo
- anthropics/claude-plugins-official [plugin,marketplace,collection] *50323*  items=15 - Directory of popular Claude Code extensions including development tools, product
- anthropics/financial-services [marketplace] *42107*  items=1 - 
- anthropics/knowledge-work-plugins [marketplace] *38499*  items=1 - 
- anthropics/claude-code-action [collection] *10396*  items=1 - The official GitHub Action for running Claude Code in CI: mention @claude in iss
- anthropics/claude-for-legal [marketplace] *10292*  items=1 - Reference agents, skills, and data connectors for the legal workflows we see mos
- anthropics/claude-code-security-review [collection] *7418*  items=1 - An official AI-powered security-review GitHub Action that uses Claude to analyze
- anthropics/claude-plugins-community [marketplace] *5020*  items=1 - 
- anthropics/commerce-agents [marketplace] *3616*  items=1 - Claude Commerce Agents: the commerce-builder plugin for building shopping and me
- anthropics/k12-teacher-skills [marketplace] *706*  items=1 - Plugin marketplace for K-12 Education and Claude for Teachers.
- anthropics/life-sciences [marketplace] *692*  items=1 - Skills for life sciences research, data analysis, and discovery
- anthropics/healthcare [marketplace] *488*  items=1 - Claude for Healthcare — one plugin bundling payer, provider, pharma, and general
- anthropics/oncall-kit [marketplace] *293*  items=1 - 
- anthropics/claude-for-financial-advisors [plugin,marketplace] *221*  items=2 - Ready-to-run workflows for financial advisors in Claude Cowork, drawing live dat
- anthropics/claude-tag-plugins [marketplace] *87*  items=1 - Plugins that connect Claude Tag to common SaaS services, plus charting and confi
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
- mattpocock/skills [plugin] *354004*  items=2 - Matt Pocock's agent skills for real engineering — grilling, spec/ticket flows, T
- obra/superpowers [plugin,skill] *341413*  items=3 - Superpowers teaches Claude brainstorming, subagent driven development with built
- heygen-com/hyperframes [plugin,mcp-server] *111165*  items=4 - HyperFrames by HeyGen. Write HTML, render video. Compositions, GSAP and runtime 
- ChromeDevTools/chrome-devtools-mcp [plugin,mcp-server] *64021*  items=4 - Control and inspect a live Chrome browser from your coding agent. Record perform
- GoogleChrome/modern-web-guidance [plugin] *31305* ['product-stars'] items=2 - Keep your coding agent up to date with the latest web best practices
- confident-ai/deepeval [plugin] *20367* ['product-stars'] items=1 - Skills for adding DeepEval evaluations, tracing, datasets, Confident AI reports,
- huggingface/skills [plugin] *11543*  items=2 - Build, train, evaluate, and use open source AI models, datasets, and spaces.
- wonderwhy-er/DesktopCommanderMCP [plugin,mcp-server] *10668*  items=4 - MCP server for terminal commands, process management, and file operations across
- Eigenwise/atomic-agents [plugin,marketplace] *6372* ['product-stars'] items=3 - Comprehensive development workflow for building AI agents with the Atomic Agents
- exa-labs/exa-mcp-server [plugin,mcp-server] *5360*  items=3 - Exa AI web search, deep research, and content extraction. Provides MCP tools and
- NVIDIA/skills [plugin] *4566*  items=2 - Find the right NVIDIA skill for GPU acceleration, CUDA, AI agents, data loading,
- expo/skills [plugin] *4432*  items=2 - Official Expo skills for building, deploying, upgrading, and debugging React Nat
- aws/agent-toolkit-for-aws [plugin] *3849*  items=8 - Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with 
- cloudflare/skills [plugin] *3747*  items=2 - Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents S
- modelcontextprotocol/ext-apps [plugin] *3275*  items=3 - Skills for creating MCP Apps with the MCP Apps SDK
- figma/mcp-server-guide [plugin,mcp-server] *2648*  items=4 - Figma design platform integration. Access design files, extract component inform
- EpicGames/unreal-engine-skills-for-claude-code-plugin [plugin] *2200*  items=2 - Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools expos
- stripe/ai [plugin,mcp-server] *2150*  items=3 - Stripe development plugin for Claude
- MicrosoftDocs/mcp [plugin,mcp-server] *2061*  items=3 - Access official Microsoft documentation, API references, and code samples for Az
- forcedotcom/sf-skills [plugin] *1784*  items=2 - Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, te
- microsoft/azure-skills [plugin] *1723*  items=2 - Transform Claude into an Azure expert. This plugin integrates the Azure MCP serv
- atlassian/atlassian-mcp-server [plugin,mcp-server] *1221*  items=3 - Connect to Atlassian products including Jira and Confluence. Search and create i
- superdesigndev/superdesign-skill [plugin,skill] *1181*  items=2 - Design or redesign frontend UI and marketing graphics on the Superdesign infinit
- awslabs/agent-plugins [plugin] *967*  items=10 - Guide developers through adding maps, places search, geocoding, routing, and oth
- Unity-Technologies/unity-agent-plugin [plugin] *757*  items=2 - Unity's official plugin for Claude Code, with curated skills for game developmen
- Shopify/Shopify-AI-Toolkit [plugin] *677*  items=2 - Shopify's AI Toolkit provides 18 development skills for building on the Shopify 
- duckdb/duckdb-skills [plugin] *634*  items=2 - DuckDB-powered skills for Claude Code: read any data file, attach and query Duck
- gitroomhq/postiz-agent [plugin] *628*  items=3 - Social media automation CLI for scheduling posts, managing integrations, uploadi
- TheQtCompanyRnD/agent-skills [plugin] *601*  items=3 - Agentic engineering skills for Qt software development — Qt C++/QML code review,
- ClickHouse/agent-skills [plugin] *588*  items=2 - 28 best practice rules for ClickHouse schema design, query optimization, and dat

## Top 30 by stars: listed
- DietrichGebert/ponytail [plugin] *217325*  items=2 - Lazy senior dev mode. Forces the simplest, shortest solution that actually works
- pbakaus/impeccable [plugin] *128971*  items=1 - Great design prompts require design vocabulary. Most people don't have it. You c
- JuliusBrussee/caveman [plugin,skill] *127902*  items=2 - Auto-activation works differently per agent: Claude Code uses SessionStart hooks
- thedotmack/claude-mem [plugin,marketplace,skill] *123632*  items=4 - Persistent memory system for Claude Code - seamlessly preserve context across se
- KnowifyLab/Understand-Anything [plugin,skill] *97208*  items=2 - Understand Anything is a Claude Code plugin that analyzes your project with a mu
- mvanhorn/last30days-skill [plugin,skill] *86243*  items=3 - last-30-days is a Claude Code skill that searches the web and delivers a structu
- mem0ai/mem0 [plugin] *70764* ['product-stars'] items=1 - Connect Mem0 to Claude to give your agent persistent memory across sessions. Cla
- coreyhaines31/marketingskills [plugin,skill] *67480*  items=3 - coreyhaines31
- mksglu/context-mode [plugin] *43360*  items=1 - MCP is the protocol for tool access. We're the virtualization layer for context.
- DayuanJiang/next-ai-draw-io [plugin,mcp-server] *37644*  items=2 - AI-powered Draw.io diagram generation with real-time browser preview. Create flo
- AgriciDaniel/claude-seo [plugin] *36426*  items=1 - Comprehensive SEO analysis plugin for Claude Code. Performs full site audits wit
- alirezarezvani/claude-skills [plugin,skill] *31487*  items=2 - Playwright Pro turns your AI coding agent into a senior test automation engineer
- jarrodwatts/claude-hud [plugin,collection] *29425*  items=2 - Real-time statusline HUD for Claude Code - context health, tool activity, agent 
- promptfoo/promptfoo [plugin] *28676*  items=1 - Teaches AI coding agents to create and maintain promptfoo eval suites. Encodes b
- browser-use/browser-harness [plugin] *19550*  items=1 - Open-source browser agent driven via CDP — direct browser control, 79K stars, YC
- Jeffallan/claude-skills [plugin,skill,collection] *12760*  items=3 - 66 specialized skills for full-stack development: 12 language experts (Python, T
- nicobailon/visual-explainer [plugin,collection] *11851*  items=3 - An agent skill that turns complex terminal output into styled HTML pages you act
- revfactory/harness [plugin,agent] *9477*  items=3 - Harness leverages Claude Code's agent team system to decompose complex tasks int
- Eventual-Inc/Daft [plugin] *5906* ['product-stars'] items=1 - Skills for working with Daft, a high-performance data engine for AI and multimod
- clidey/whodb [plugin] *5085* ['product-stars'] items=1 - Database management tools for Claude Code. Query databases, explore schemas, ana
- nyldn/claude-octopus [plugin] *4597*  items=2 - Multi-LLM orchestration for Claude Code and Cowork. Coordinates 8 AI providers (
- giancarloerra/SocratiCode [plugin,mcp-server] *3401*  items=2 - Enterprise-grade (40m+ lines) codebase intelligence in a zero-setup, private and
- fabio-rovai/open-ontologies [plugin] *3326*  items=1 - AI-native ontology engineering with 39 MCP tools backed by an in-memory Oxigraph
- Chachamaru127/claude-code-harness [plugin,agent] *3249*  items=2 - Autonomous Plan → Work → Review cycle for Claude Code. Go-native engine with 25×
- AgriciDaniel/claude-blog [plugin] *3167*  items=1 - AI-powered blog creation and optimization skill with 20 commands, 4 specialized 
- AminForou/mcp-gsc [plugin] *2455*  items=1 - Connect Google Search Console to Claude Code. Query rankings, inspect URLs, audi
- nizos/tdd-guard [plugin,collection] *2411*  items=2 - Enforces Test-Driven Development by intercepting file operations in Claude Code.
- kenryu42/cc-safety-net [plugin,collection] *2264*  items=3 - Block destructive git and filesystem commands before execution
- aklofas/kicad-happy [plugin,skill] *2112*  items=2 - KiCad electronics design skills. Analyze schematics, review PCB layouts, downloa
- severity1/claude-code-prompt-improver [plugin] *1985*  items=1 - Intelligent prompt optimization using skill-based architecture. Enriches vague p

## Top 30 by stars: verified
- morluto/rea [marketplace,mcp-server] *505866*  items=2 - Reverse engineer anything, Reimagine everything. RE anything from app behavior d
- affaan-m/ECC [collection] *325846*  items=1 - Top-notch, well-written resources covering "just about everything" from core eng
- firecrawl/firecrawl [skill] *222420* ['product-stars'] items=1 - Firecrawl is the knowledge infrastructure to make your agents smarter. It connec
- nextlevelbuilder/ui-ux-pro-max-skill [marketplace] *166132*  items=1 - An AI skill that provides design intelligence for building professional UI/UX ac
- Graphify-Labs/graphify [marketplace] *163297*  items=1 - Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryab
- garrytan/gstack [agent] *145173*  items=1 - Garry Tan's (Y Combinator) Claude Code setup and "open source software factory" 
- vercel/next.js [marketplace] *144091* ['product-stars'] items=1 - The React Framework
- debpalash/VoiceStudio [skill] *131842* ['product-stars'] items=1 - VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloni
- Leonxlnx/taste-skill [marketplace] *131763*  items=1 - Agent skills that give coding agents taste: art direction, reference images and 
- addyosmani/agent-skills [marketplace] *125969*  items=1 - Production-grade engineering skills for AI coding agents.
- browser-use/browser-use [mcp-server] *124008*  items=1 - Stealth browser infrastructure for AI agents: run web tasks, fill forms, extract
- paperclipai/paperclip [skill,mcp-server] *123375*  items=2 - The open-source app everyone uses to manage agents at work
- nexu-io/open-design [marketplace] *112933*  items=1 - The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Cr
- tt-a1i/archify [skill,collection] *112794*  items=2 - An Agent Skill for Claude Code that generates interactive architecture, workflow
- D4Vinci/Scrapling [mcp-server] *110103*  items=1 - Web scraping with stealth HTTP, real browsers, and Cloudflare bypass. CSS select
- ruvnet/RuView [marketplace] *107888*  items=1 - π RuView turns commodity WiFi signals into real-time spatial intelligence, vital
- mui/material-ui [marketplace] *99516* ['product-stars'] items=1 - Material UI: Comprehensive React component library that implements Google's Mate
- koala73/worldmonitor [skill,mcp-server] *95887* ['product-stars'] items=2 - Open-source real-time global intelligence dashboard, REST API, and MCP server — 
- cheaper-inference/OmniRoute [skill] *95311*  items=1 - ~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models.
- storybookjs/storybook [marketplace] *92013* ['product-stars'] items=1 - Storybook is the industry standard workshop for building, documenting, and testi
- OpenMontageInc/OpenMontage [skill] *90070* ['product-stars'] items=1 - Create and edit videos with AI agents. OpenMontage is an open-source video produ
- career-ops-hq/career-ops [plugin,skill] *89732*  items=2 - A job-search pipeline that runs as a Claude Code skill and plugin. It scans comp
- cloudflare/security-audit-skill [skill] *89255*  items=1 - A coding-agent skill for multi-phase security audits with independently verified
- hugohe3/ppt-master [marketplace] *85883* ['product-stars'] items=1 - AI turns documents or topics into real, native PowerPoint decks—with native shap
- ruvnet/ruflo [marketplace,mcp-server] *84839*  items=3 - 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate
- rohitg00/ai-engineering-from-scratch [skill] *83764* ['product-stars'] items=1 - Learn AI Engineering! Learn it. Build it. Ship it for others.
- cathrynlavery/diagram-design [collection] *83270*  items=1 - Another welcome contribution to the domain of making Claude Code output look sty
- blader/humanizer [marketplace] *82971*  items=1 - Agent skill that removes signs of AI-generated writing from text
- headroomlabs-ai/headroom [marketplace] *82398*  items=1 - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20
- netdata/netdata [mcp-server] *81972*  items=1 - Real-time infrastructure monitoring with metrics, logs, alerts, and ML-based ano

## Top 30 by stars: watch
- Significant-Gravitas/AutoGPT [mcp-server] *188653*  items=1 - Find, build and run your AutoGPT agents from any AI assistant.
- f/prompts.chat [marketplace] *180450* ['product-stars'] items=1 - f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the co
- modelcontextprotocol/servers [mcp-server] *93052*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa
- opendatalab/MinerU [skill] *85481* ['product-stars'] items=1 - Transforms complex documents like PDFs and Office docs into LLM-ready markdown/J
- ComposioHQ/awesome-claude-skills [skill] *81985*  items=1 - A curated list of awesome Claude Skills, resources, and tools for customizing Cl
- code-yeongyu/oh-my-openagent [skill] *71610* ['product-stars'] items=1 - OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of gr
- Imbad0202/academic-research-skills [plugin] *61329*  items=1 - Academic Research Skills for Claude Code: research → write → review → revise → f
- bmad-code-org/BMAD-METHOD [skill] *57096* ['product-stars'] items=1 - Breakthrough Method for Agile Ai Driven Development
- tldraw/tldraw [mcp-server] *51915*  items=1 - Draw and visually collaborate with your agents on tldraw's canvas.
- metabase/metabase [mcp-server] *51034*  items=1 - Lets AI clients search, explore, query, and visualize data in a Metabase instanc
- abhigyanpatwari/GitNexus [marketplace] *49246* ['product-stars'] items=1 - GitNexus: The Zero-Server Code Intelligence Engine
- serverless/serverless [skill] *46933* ['product-stars'] items=1 - ⚡ Serverless Framework – Effortlessly build apps that auto-scale, incur zero cos
- PostHog/posthog [mcp-server] *41677*  items=1 - Query analytics, manage feature flags and experiments, and investigate errors in
- Yeachan-Heo/oh-my-claudecode [marketplace] *41407*  items=1 - Teams-first Multi-agent orchestration for Claude Code
- openai/codex-plugin-cc [marketplace] *36068*  items=1 - Use Codex from Claude Code to review code or delegate tasks.
- zarazhangrui/frontend-slides [marketplace] *34838*  items=1 - Create beautiful slides on the web using a coding agent's frontend skills
- hypit-ai/hypit [skill] *33267* ['product-stars'] items=1 - Clone any viral video with AI agents. Not just a script, the whole workflow: swa
- oraios/serena [mcp-server] *32409*  items=1 - A powerful toolkit for coding, providing semantic retrieval and editing capabili
- openai/skills [skill] *30585*  items=1 - Skills Catalog for Codex
- vercel/ai [skill] *28668* ['product-stars'] items=1 - The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a fre
- eyaltoledano/claude-task-master [marketplace] *28640*  items=1 - An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf
- getpaseo/paseo [skill] *28524*  items=1 - Orchestrate multiple coding agents from desktop and mobile
- CapSoftware/Cap [mcp-server] *26903*  items=1 - Manage your Cap recordings: search, transcripts, comments, folders, sharing and 
- clockworklabs/SpacetimeDB [marketplace] *25619* ['product-stars'] items=1 - Development at the speed of light
- nocobase/nocobase [skill] *25320* ['product-stars'] items=1 - NocoBase is the open-source platform for building, running, and evolving busines
- different-ai/openwork [mcp-server] *24833*  items=1 - Your OpenWork org's skills, plugins, workflows, and connections through one OAut
- HKUDS/AI-Trader [skill] *23680* ['product-stars'] items=1 - "AI-Trader: 100% Fully-Automated Agent-Native Trading"
- longbridge/gpui-kit [marketplace] *23623* ['product-stars'] items=1 - Rust GUI components for building fantastic cross-platform desktop application by
- screenpipe/screenpipe [mcp-server] *22826*  items=1 - Search your local screen recordings, audio transcripts, and computer activity fr
- greensock/gsap-skills [marketplace] *20230*  items=1 - Official AI skills for GSAP. These skills teach AI coding agents how to correctl

## Random sample of 20 watch repos (of 558)
- jumodada/Drissionpage-MCP-Server [mcp-server] *434*  items=1 - Local browser automation for MCP clients powered by DrissionPage. reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- marcomoauro/substack-mcp [mcp-server] *99*  items=1 - Manage Substack publishing, subscribers, analytics, reader feeds, comments, and  reasons=['fails: pushed<=90d (108)'] src=['mcp-registry']
- js713-lab/sonic-match-mcp [mcp-server] *153*  items=1 - Analyze video mood and pace, then recommend license-safe BGM with a mix spec. reasons=['no corroborating signal'] src=['mcp-registry']
- sfrangulov/minirag-mcp [mcp-server] *58*  items=1 - Local-first RAG MCP server: hybrid search over a folder of your own documents reasons=['no corroborating signal'] src=['mcp-registry']
- Songzhi-lab/chinese-font-selector [skill] *86*  items=1 - 全网首个中文字体专业知识包：可商用中文字体库（授权三级分类）、场景×气质选字矩阵、中英混排与排版规则。让 AI 选中文设计字体不再甩给你一堆 Inter / C reasons=['fails: pushed<=90d (124)', 'no corroborating signal'] src=['topic']
- Agents365-ai/365-skills [marketplace] *115*  items=1 - Agent skills for daily use reasons=['fails: license (None)'] src=['topic']
- srmorete/mobile-device-mcp [mcp-server] *59*  items=1 - Control iOS and Android devices with multi-device and seamless Native/WebView su reasons=['fails: pushed<=90d (140)'] src=['mcp-registry']
- modelcontextprotocol/servers [mcp-server] *93052*  items=7 - Reference server that exercises every MCP feature: tools, resources, prompts, sa reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- aaaronmiller/create-viral-content [skill] *112*  items=1 - Agent Skill for viral social content that reads as human: hooks, titles, thumbna reasons=['fails: license (None)'] src=['topic']
- aicoincom/coinos-skills [plugin] *61*  items=1 - AiCoin crypto toolkit for AI agents — 40+ tools for real-time prices, K-lines, A reasons=['fails: pushed<=90d (113)'] src=['code']
- jgravelle/jdatamunch-mcp [mcp-server] *84*  items=1 - Tabular data retrieval. Index CSV/Excel, query rows, aggregate. 99%+ savings vs  reasons=['fails: license (NOASSERTION)'] src=['mcp-registry']
- AIScientists-Dev/academic-humanizer [skill] *7845*  items=1 - Strip AI-writing tells from papers and grant proposals (NSF/NIH), while keeping  reasons=['fails: license (NOASSERTION)'] src=['topic']
- Jane-xiaoer/claude-skill-web-clone [skill] *1158*  items=1 - Methodology for faithfully cloning any website (static / React / WebGL) — withou reasons=['fails: pushed<=90d (173)'] src=['topic']
- santimattius/structured-coroutines [plugin] *168*  items=1 - The definitive toolkit for enforcing safety, predictability, and efficiency in K reasons=['no corroborating signal'] src=['code']
- jsdelivr/globalping-mcp-server [mcp-server] *72*  items=1 - Interact with a global network measurement platform.Run network commands from an reasons=['fails: license (None)'] src=['mcp-registry']
- LinklyAI/best-skills [skill] *858*  items=1 - Daily-updated Top 100 Agent Skills rankings — installs, growth, and social buzz  reasons=['fails: license (NOASSERTION)'] src=['topic']
- Socialpranker/agentburn [mcp-server] *77*  items=1 - Local profiler: which usage window took you out, and where your agent's money go reasons=['no corroborating signal'] src=['mcp-registry']
- adand-91/gpt-6-astra-skill [skill] *127*  items=1 - Astra Skill Optimizer for GPT-6/Astra project Skill and workflow adaptation reasons=['fails: pushed<=90d (96)'] src=['topic']
- kerlos/pordee [plugin] *331*  items=1 - ตอบสั้นๆ ก็เข้าใจแบบพอดีๆ reasons=['fails: pushed<=90d (164)'] src=['topic']
- wende/cicada [mcp-server] *52*  items=1 - Code intelligence MCP server for 17+ programming languages. reasons=['fails: pushed<=90d (91)'] src=['mcp-registry']

## Errors
- graphql: HTTP 504 after 4 retries <!DOCTYPE html>
<!--

Hello future GitHubber! I bet you're here to remove tho
- broad verify subfolders chunk 3: no data None

## Rate limit
- REST calls this run (uncached): {"core": 24, "search": 43}; last seen: {"core": {"remaining": "4979", "limit": "5000"}, "search": {"remaining": "27", "limit": "30"}}
- GraphQL: 175 calls, cost 112, remaining 4858/5000, stopped early: False
- REST stopped early: False
- repos lacking metadata: 5264; enriched this run: 48058