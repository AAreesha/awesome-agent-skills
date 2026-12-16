<div align="center" id="readme-top">

[![][banner-image]](#readme-top)

# Awesome Agent Skills

Hand-picked, verified skill packs for AI coding agents. One short catalog, refreshed twice a month.

Built for Cursor, Claude Code, Codex, and any harness that speaks the open [Agent Skills](https://agentskills.io/specification) format.

[Start here](#start-here) · [Pick your path](#pick-your-path) · [This week](#this-week) · [Catalog](#catalog) · [Archive](weeks/) · [Contribute](#contributing)

<br/>

[![][awesome-shield]][awesome-link]
[![][weekly-shield]](#this-week)
[![][skills-shield]](#catalog)
[![][edition-shield]](weeks/2026-12-15.md)
[![][prs-shield]](#contributing)
[![][license-shield]](#license)

<br/>

**Skills that compound. Agents that level up.**

</div>

<br/>

| `01` Find | `02` Install | `03` Stay current |
| :-- | :-- | :-- |
| Choose a row in [Pick your path](#pick-your-path), or scan the [Catalog](#catalog) by label. | Most GitHub packs install with `npx skills add owner/repo`. Read the `SKILL.md` first. | A new edition lands on the 1st and 15th of each month. Past editions live in [`weeks/`](weeks/). |

<details>
<summary><kbd>Table of contents</kbd></summary>

#### TOC

- [Start here](#start-here)
  - [Pick your path](#pick-your-path)
  - [Reading an entry](#reading-an-entry)
- [This week](#this-week)
- [Catalog](#catalog)
  - [Standards and discovery](#standards-and-discovery)
  - [Coding workflows](#coding-workflows)
  - [Browser and testing](#browser-and-testing)
  - [Security and platforms](#security-and-platforms)
  - [Writing and design](#writing-and-design)
  - [Catalogs](#catalogs)
- [How it works](#how-it-works)
- [Ecosystem](#ecosystem)
- [Contributing](#contributing)
- [License](#license)

####

</details>

<br/>

---

## Start here

A skill is a folder of instructions, and sometimes scripts or assets, that an agent loads only when a task calls for it. Good skills change how an agent works: how it plans, checks its own output, and uses its tools. This list keeps the short, verified set worth installing, and leaves out prompt pastebins, mirrors, and unmaintained dumps.

> [!IMPORTANT]
> Skills run with your agent's permissions. Read the `SKILL.md` and any bundled scripts before you install, and prefer official org packs. `gh skill preview owner/repo skill` shows a skill's files without installing it, and for third-party packs a scanner such as [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) is worth running.

### Pick your path

| If you are... | Start with | Then browse |
| :-- | :-- | :-- |
| **New to skills** | [agentskills.io Specification](https://agentskills.io/specification), then [anthropics/skills](https://github.com/anthropics/skills) | [Standards and discovery](#standards-and-discovery) |
| **Shipping code every day** | [obra/superpowers](https://github.com/obra/superpowers) for method, [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) for production gates | [Coding workflows](#coding-workflows) |
| **Putting your agent on the web** | [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) for automation, [anthropics/webapp-testing](https://officialskills.sh/anthropics/skills/webapp-testing) for local QA | [Browser and testing](#browser-and-testing) |
| **Hardening code or infrastructure** | [trailofbits/skills](https://github.com/trailofbits/skills) for security review, [cloudflare/skills](https://github.com/cloudflare/skills) for the edge | [Security and platforms](#security-and-platforms) |
| **Making documents, UI, or launches** | [Anthropic document skills](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview), [anthropics/frontend-design](https://officialskills.sh/anthropics/skills/frontend-design) | [Writing and design](#writing-and-design) |
| **Surveying the whole field** | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | [Catalogs](#catalogs) |

### Reading an entry

Every entry follows one shape: name and canonical link, one sentence on what it does, then labels.

```md
- **[Name](https://github.com/owner/repo)** - What it does, in one sentence. `label` `label`
```

| Group | Label | Meaning |
| :-- | :-- | :-- |
| Source | `official` | Published by the vendor or foundation that owns the product |
| Harness | `multi` | Works across more than one agent harness |
| Harness | `claude` / `cursor` | Strongest fit for that harness |
| Domain | `browser` | Web navigation, scraping, or UI testing |
| Domain | `security` | Hardening, review, or security research |
| Type | `spec` | Standards and skill-format documentation |
| Type | `catalog` | An index of many skills, not a single pack |

<details>
<summary><kbd>Inclusion bar</kbd></summary>

<br/>

An entry makes the list only if all four hold:

- Public repo or clear install docs
- A real skill pack, plugin, or reusable agent workflow (`SKILL.md` or equivalent)
- Describable in one honest sentence
- Canonical URL only: no mirrors, no invented links

Paid or API-backed tools are allowed when the entry says so.

</details>

<div align="right">

[![][back-to-top]](#readme-top)

</div>

---

## This week

<div align="center">

[![][week-badge]](weeks/2026-12-15.md)
[![][date-badge]](weeks/2026-12-15.md)
[![][focus-badge]](weeks/2026-12-15.md)
[![][picks-badge]](#this-week)

<br/>

### Edition 10: Before it lands

The best new skills this edition stop a problem at the door, before a package is installed, a race reaches production, a key leaves in a commit, or a cipher outlives the data it protects.

</div>

A testing kit from the OpenCode team drives your real app through thousands of action orders, concurrent ones included, and shrinks any failure to a short case you can replay exactly. A small Rust gate blocks a typosquatted or hallucinated package before your agent installs it, a migration skill moves a codebase to post-quantum cryptography without breaking the data it already wrote, and Anthropic's security review plugin added post-quantum cipher warnings and a local scan for live keys in every commit. A codebase map lights up what each agent turn changed, and Warp published an open spec for writing a team's whole agent setup, gates and scorers included, as code. On the making side, a pixel art engine computes the light instead of painting it, and checks the frame in timed rounds before it hands over. The thread: the cheapest place to catch a mistake is before it lands.

| # | Track | The shift | Featured |
| :-: | :-- | :-- | :-- |
| 1 | **Model-based tests** | Drive the real app through seeded and concurrent action orders, shrink the failure, replay it exactly | [anomalyco/tear](https://github.com/anomalyco/tear) |
| 2 | **Package gate** | Block a typosquatted or hallucinated package before the install command runs | [sahenjp/mekiki](https://github.com/sahenjp/mekiki) |
| 3 | **Post-quantum** | Inventory classical crypto, migrate to hybrid ML-KEM and ML-DSA, and keep old data readable | [DrCintas/quantum-safe](https://github.com/DrCintas/quantum-safe) |
| 4 | **Security review** | Warnings on each edit, a model review of each turn, and a local key scan on each commit | [anthropics/claude-plugins-official: security-guidance](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance) |
| 5 | **Codebase maps** | See the code as boxes you open in place, and what each commit and agent turn changed | [papapitufo/atlas](https://github.com/papapitufo/atlas) |
| 6 | **Factories as code** | One versioned definition for a team's workers, skills, human gates, scorers, and benchmarks | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) |
| 7 | **Pixel art** | An engine computes the light, and timed look rounds check the frame before handover | [xikhar/pixelcore](https://github.com/xikhar/pixelcore) |

Also new to the catalog: [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles), 630 code-drawn 3D film styles with a skill that adapts one to your story; [Jaksenc/icon-design](https://github.com/Jaksenc/icon-design) for icons that match the set you already ship; and [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta), a small Rust 3D modeling engine with a skill and an MCP server.

> [!TIP]
> Before you install a tool your agent suggests, check its advisories as well as its README. This edition we left out a new spec tool after GitHub's advisory database listed one of its npm packages as malware; the write-up has the details.

**Full write-up:** [weeks/2026-12-15.md](weeks/2026-12-15.md), with cost and safety notes, the platform news since December 1, and honorable mentions. Edition 11 lands on or about Friday, January 1, 2027.

<div align="right">

[![][back-to-top]](#readme-top)

</div>

---

## Catalog

105 entries across six shelves, alphabetical within each shelf. Entries stay until they stop meeting the [inclusion bar](#reading-an-entry).

| Shelf | Entries | Reach for it when |
| :-- | :-: | :-- |
| [Standards and discovery](#standards-and-discovery) | 9 | You are learning the format, want the agent to find skills itself, want to check or enforce a skill before it ships, want to turn a good session into a skill, or want to define a team's agent setup as code |
| [Coding workflows](#coding-workflows) | 34 | You want method, review gates, formal checks, model-based tests, codebase maps, CI speed, web platform, Android, framework, robotics, or game engine guidance, verified Rust ports and game rebuilds, local inference tuning, or help rolling skills out to a team |
| [Browser and testing](#browser-and-testing) | 5 | The agent needs to navigate, extract from, or test the web, or operate desktop apps |
| [Security and platforms](#security-and-platforms) | 17 | You are auditing or reverse-engineering software, gating packages before install, moving to post-quantum cryptography, or building on a specific cloud, database, or commerce platform |
| [Writing and design](#writing-and-design) | 38 | The output is a document, a note, a financial model, an interface, an icon set, a diagram, a shader, a video, a 3D scene or model, pixel art, sound effects, marketing, prose, a conference rebuttal, or a lesson |
| [Catalogs](#catalogs) | 2 | You want a wider index than this list keeps |

### Standards and discovery

*The format itself, the reference examples, the skill that finds other skills, the CLI that previews them, the linters and evaluator that check them, a skill that distills one, and a spec for a team's whole agent setup.*

- **[agent-sh/agnix](https://github.com/agent-sh/agnix)** - Linter and language server that validates `SKILL.md`, `AGENTS.md`, `CLAUDE.md`, hooks, and MCP configs, with auto-fix. `multi`
- **[agentskills.io Specification](https://agentskills.io/specification)** - Open `SKILL.md` standard for progressive disclosure, scripts, and assets. `spec`
- **[anthropics/skills](https://github.com/anthropics/skills)** - Official Anthropic examples plus `skill-creator`; the reference pattern. `official` `claude`
- **[find-skills](https://www.skills.sh/vercel-labs/skills/find-skills)** - Search and install skills mid-session from the open ecosystem. `cursor`
- **[GitHub CLI: gh skill](https://cli.github.com/manual/gh_skill)** - Search, preview, install, pin, and update skills from any GitHub repo for Copilot, Claude Code, Cursor, Codex, and more (public preview). `official` `multi`
- **[itsthecsguy/ratchet](https://github.com/itsthecsguy/ratchet)** - Lints `SKILL.md`, `AGENTS.md`, and `CLAUDE.md` for stale paths and unchecked claims, then compiles their rules into hooks that block a forbidden command before it runs, across nine harnesses with no model involved. `multi`
- **[NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator)** - NVIDIA's checker for skills and plugins: 500+ static quality and security rules with no model key, overlap detection, and live runs with and without a skill to measure its effect, plus CI templates. `official` `multi`
- **[sybil-solutions/skill-distill](https://github.com/sybil-solutions/skill-distill)** - Turns a good Claude Code or Codex session into a skill an open-weight model can follow, then runs that model three times per version and fixes the skill until its results match the original (needs tmux). `multi`
- **[warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec)** - Warp's open spec for defining a team's whole agent setup as versioned files: workers, shared skills, stage-by-stage blueprints with human gates, sandboxes, scorers, and benchmarks replayed from your own tasks. `official` `spec`

### Coding workflows

*Engineering method, quality gates, evals, formal checks, model-based tests, codebase maps, design and code review, CI speed, verified Rust ports and game rebuilds, local inference tuning, and web platform, Android, framework, robotics, and game engine guidance, much of it from the teams that maintain them.*

- **[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)** - Production workflows with quality gates for review, APIs, performance, and shipping. `multi`
- **[AI-ModCon/genesis-skills](https://github.com/AI-ModCon/genesis-skills)** - U.S. Department of Energy Genesis Mission skills for HPC, literature search, plasma simulation, scientific data, and AI safety and evaluation, with a `skill-search` entry point. `official` `multi`
- **[alibaba/open-code-review](https://github.com/alibaba/open-code-review)** - Alibaba's code review CLI, with plugins and skills for Claude Code, Codex, Cursor, and more, that wraps an agent in fixed file selection and rule matching and favors precision over noise (bring your own model, or delegate to the host agent). `official` `multi`
- **[android/skills](https://github.com/android/skills)** - Official Android skills for the work where evaluations show models fall short, from AGP 9 upgrades and R8 to Wear, XR, on-device AI, digital credentials, and JNI security. `official` `multi`
- **[anomalyco/tear](https://github.com/anomalyco/tear)** - Property and model-based tests from the OpenCode team that drive your real app through thousands of action orders, concurrent ones included, and shrink any failure to the shortest case with an exact replay token. `multi`
- **[anthropics/claude-plugins-official: champion-kit](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/champion-kit)** - Plans hack days and office hours from your real backlog, finds patterns worth turning into skills, and scores team AI maturity with evidence. `official` `claude`
- **[anthropics/single-agent-loop-kit](https://github.com/anthropics/single-agent-loop-kit)** - Audits a multi-agent system, then folds subagents into skills and tools one at a time, with an eval run before and after each change (reference kit, not maintained). `official` `claude`
- **[caldoai/skills](https://github.com/caldoai/skills)** - `untangle-codebase` lists every hidden link, needless link, and dead piece in a codebase before it changes anything, then refactors the whole thing so agents read less and break less. `multi`
- **[confident-ai/eval-skills](https://github.com/confident-ai/eval-skills)** - Eval workflow from first inspectable trace to calibrated graders, repeatable runs, and regression gates. `multi`
- **[cursor/plugins: pstack](https://github.com/cursor/plugins/tree/main/pstack)** - Lauren Tan's daily engineering skills at Cursor: restate, plan, dig in, and verify, run through `poteto-mode`. `official` `cursor`
- **[DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill)** - Splits a job into small blocks, model-checks each block and the seams between them, has a second model review the code and screens, and refuses to report done without evidence (beta; a full run takes hours). `multi`
- **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** - Profiles an app in one of 12 languages, has your agent port only the slowest functions to Rust, and switches a port on only after it matches every recorded call (needs a Rust toolchain). `multi`
- **[erkamyaman/rea-games](https://github.com/erkamyaman/rea-games)** - Records a game with a fixed clock and seeded randomness, writes a behavior spec, and has your agent rebuild it for the web, Godot, Rust, or Unity until every recorded step matches. `multi`
- **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)** - Records what an app does today, then has your agent rewrite it in Rust one piece at a time, replaying the recording at every step until the app is pure Rust. `multi`
- **[expo/skills](https://github.com/expo/skills)** - Official Expo and EAS skills for native UI, Router, deployment, and upgrades. `official`
- **[gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)** - 79 game development skills for 12 engines plus a router that loads the right two or three, each checked against current engine releases and blind-tested. `multi`
- **[google-deepmind/robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin)** - Google DeepMind robotics skills that write a controller, test it in MuJoCo, and run the same code on a real arm, or stay in simulation (some skills call the Gemini API). `official` `multi`
- **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** - Design plugin where an agent with full context drafts the spec and fresh-context reviewers critique it before any code is written. `official` `multi`
- **[GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)** - 203 offline guides to modern web platform features from the Chrome, Edge, Firefox, and MDN teams, with a `legacy-scan` that maps old patterns to their modern replacements. `official` `multi`
- **[hirosassa/lean-verify](https://github.com/hirosassa/lean-verify)** - Models small functions in the Lean 4 theorem prover to find overflow and boundary bugs with concrete counterexamples, or to prove an optimized version equals the naive one for all inputs. `claude`
- **[K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)** - 177 validated skills and 100+ scientific databases for biology, chemistry, medicine, and drug discovery. `multi`
- **[mattpocock/skills](https://github.com/mattpocock/skills)** - Practical engineering skills led by relentless plan stress-testing. `multi`
- **[microsoft/agent-framework: builder skills](https://github.com/microsoft/agent-framework/tree/main/skills)** - Official .NET and Python skills that help agents choose between plain agents, harness agents, and workflows, then build, evaluate, and host them. `official` `multi`
- **[MiniMax-AI/mcode-stack](https://github.com/MiniMax-AI/mcode-stack)** - 17 skills from the MiniMax Code team, led by an `independent-review` that sees only the diff, the requirement, and the test results. `multi`
- **[morganlinton/BeautifulRust](https://github.com/morganlinton/BeautifulRust)** - Write, review, and port idiomatic Rust, distilled from five style guides, with a tested clippy config for CI. `multi`
- **[nestjs/agent-skills](https://github.com/nestjs/agent-skills)** - Official NestJS 12 skills for features, auth, data, testing, and production, with recipes run on the released packages and the mistakes that still pass tests. `official` `multi`
- **[obra/superpowers](https://github.com/obra/superpowers)** - Agentic methodology: brainstorm, plan, TDD, and verify before shipping. `claude`
- **[papapitufo/atlas](https://github.com/papapitufo/atlas)** - Maps a codebase as nested boxes you open in place, with real imports, tables, and outside services, and lights up what each commit and each agent turn changed. `multi`
- **[robonuggets/be-ambitious](https://github.com/robonuggets/be-ambitious)** - Rewrites a task at a higher altitude, depth, or range, following Felix Rieseberg's framework, and ends with an outside check. `claude`
- **[sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill)** - Hill-climbs local LLM serving speed: computes the hardware ceiling first, changes one thing at a time against interleaved controls, and gates every win on long-context retrieval. `multi`
- **[t3dotgg/tstack](https://github.com/t3dotgg/tstack)** - PR skills that prove, review, file, babysit, and merge a change, with a three-provider `council` review. `multi`
- **[twostraws/SwiftUI-Agent-Skill](https://github.com/twostraws/SwiftUI-Agent-Skill)** - Modern SwiftUI guidance on APIs, performance, and accessibility, aimed at the mistakes LLMs actually make. `multi`
- **[usejog/joggernaut](https://github.com/usejog/joggernaut)** - Seven GitHub Actions skills that rank why your pull requests wait from your own run history, make the fix you pick, and measure it, with every test kept running. `multi`
- **[vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)** - Official React and Next.js best practices, composition, and design guidelines. `official`

### Browser and testing

*Navigate, extract, and test the web, and operate native desktop apps.*

- **[anthropics/webapp-testing](https://officialskills.sh/anthropics/skills/webapp-testing)** - Playwright-based local webapp testing from the Anthropic examples. `official` `claude` `browser`
- **[firecrawl/cli](https://github.com/firecrawl/cli)** - Scrape, search, crawl, and interact skills via Firecrawl (API usage may be paid). `browser`
- **[squirrelscan/skills](https://github.com/squirrelscan/skills)** - Website audit loop over 300+ SEO, performance, security, and accessibility rules: fix in batches, re-audit until it passes (needs the squirrel CLI). `browser`
- **[vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)** - Browser automation CLI and skills to navigate, fill, extract, and screenshot. `official` `browser`
- **[vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)** - Computer use CLI for macOS, Windows, and Linux that acts through the accessibility tree and snapshots again to check each step. `official` `multi`

### Security and platforms

*Security research and review, reverse engineering, package gates, and post-quantum migration, plus official guidance for the clouds, databases, and commerce platforms agents build on.*

- **[anthropics/claude-plugins-official: security-guidance](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance)** - Anthropic's security review plugin for Claude Code: pattern warnings on each edit, a model review of each turn's diff, an agentic commit review, and a local scan for live keys, now with post-quantum cipher warnings. `official` `security`
- **[ariga/atlas](https://github.com/ariga/atlas)** - Official Atlas skills: the agent edits the desired schema, and Atlas plans, lints, and tests the migration across 10+ databases. `official` `multi`
- **[aws/agent-toolkit-for-aws](https://github.com/aws/agent-toolkit-for-aws)** - Official AWS skills, plugins, and MCP servers for building, deploying, and running on AWS, including SageMaker AI and Airflow. `official` `multi`
- **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** - Six-phase security audit where isolated agents hunt, then fresh verifiers try to disprove every finding. `official` `security`
- **[cloudflare/skills](https://github.com/cloudflare/skills)** - Workers, Durable Objects, Wrangler, and Agents SDK best practices. `official`
- **[DrCintas/quantum-safe](https://github.com/DrCintas/quantum-safe)** - Inventories a codebase's classical cryptography, migrates it to hybrid ML-KEM and ML-DSA behind one crypto-agile module with tests for old data, and records what is still classical and why. `security` `multi`
- **[google/skills](https://github.com/google/skills)** - Official skills and plugins for Google Cloud, BigQuery, the gcloud CLI, and other Google developer products. `official` `multi`
- **[microsoft/azure-skills](https://github.com/microsoft/azure-skills)** - Official Azure plugin pairing deploy, diagnostics, and cost skills with the Azure MCP Server. `official` `multi`
- **[morluto/rea](https://github.com/morluto/rea)** - Reverse Engineer Anything: an MCP server and skill for analyzing apps, runtime behavior, and native binaries. `security` `multi`
- **[neondatabase/agent-skills](https://github.com/neondatabase/agent-skills)** - Neon Serverless Postgres patterns for branching, egress, and claimable databases. `official`
- **[NVIDIA/skills](https://github.com/NVIDIA/skills)** - Verified NVIDIA catalog for CUDA-X, robotics, simulation, and RAG workflows, synced daily from product repos. `official` `multi`
- **[openai/codex-security](https://github.com/openai/codex-security)** - Codex Security plugin skills and CLI that scan a repo or diff, triage findings against the source, patch them, and verify the fix (needs Codex access or an OpenAI API key). `official` `security`
- **[prisma/skills](https://github.com/prisma/skills)** - Prisma ORM 7 CLI reference, v6-to-v7 upgrade path, and client API guidance. `official`
- **[sahenjp/mekiki](https://github.com/sahenjp/mekiki)** - Read-only package gate: a hook blocks typosquatted or hallucinated packages before your agent installs them, and the skill compares candidate libraries on live registry and repository evidence. `security` `multi`
- **[Shopify/shop](https://github.com/Shopify/shop)** - Official Shop skill and MCP for catalog search, carts, Shop Pay checkout after shopper approval, and order tracking. `official` `multi`
- **[supabase/agent-skills](https://github.com/supabase/agent-skills)** - Postgres and Supabase guidance with a focus on RLS and performance. `official`
- **[trailofbits/skills](https://github.com/trailofbits/skills)** - Security research: static analysis, Semgrep, and differential review. `official` `security`

### Writing and design

*Documents, notes, and financial models, interface craft, icons, diagrams, shaders, pixel art, papercraft, motion, sound, marketing, video, 3D scenes and models, prose, research rebuttals, and tutoring.*

- **[alchaincyf/huashu-motion](https://github.com/alchaincyf/huashu-motion)** - Product launch films with a locally generated score and a browser editor where you click a frame to change it. `multi`
- **[Anthropic document skills](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview)** - Pre-built pptx, xlsx, docx, and pdf creation and editing on Claude. `official` `claude`
- **[anthropics/financial-services](https://github.com/anthropics/financial-services)** - Finance agents and skills for comps, DCF, LBO, and three-statement models in Excel, with formula and balance audits (some data connectors are paid). `official` `claude`
- **[anthropics/frontend-design](https://officialskills.sh/anthropics/skills/frontend-design)** - High-signal frontend and UI skill with strong install traction. `official` `claude`
- **[benjitaylor/skills: Stageshow](https://github.com/benjitaylor/skills)** - Product stills, cursor demos, and phone flows built as React components, with scripts that film and check the result. `multi`
- **[boringmarketer/boring-marketing-skills](https://github.com/boringmarketer/boring-marketing-skills)** - 32 free marketing skills for research, positioning, local SEO, AI search, reviews, ads, and email, which start by writing brand files from the business's own site and reviews. `multi`
- **[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)** - SaaS marketing stack: SEO, CRO, copy, launch, pricing, and ads. `multi`
- **[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)** - Turns four pixel art views into a fake-3D sprite you can spin, with a viewer and a 16-direction sprite sheet export (needs Python with Pillow and NumPy). `multi`
- **[diego3g/craft](https://github.com/diego3g/craft)** - Design skills that write a `DESIGN.md` brief, draw every state a screen can be in from your design system, and critique their own work before showing it. `multi`
- **[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer)** - Removes 26 AI writing tells, then rebuilds sentences 80% of the way to ASD-STE100 Simplified Technical English, and lists every edit by rule number. `multi`
- **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** - 22 Blender 5.2 skills covering modeling, UVs, PBR, rigging, animation, export, and QA, each script tested in real Blender. `multi`
- **[emilkowalski/skills](https://github.com/emilkowalski/skills)** - Animation and interface craft from a design engineer, listing the small mistakes agents make and how to fix them. `multi`
- **[erkamyaman/unslopovich](https://github.com/erkamyaman/unslopovich)** - Finds and fixes AI-looking UI and broken UX in mobile apps, web apps, and sites, with 31 detector rules ordered by what 5 million app reviews actually complain about. `multi`
- **[gokayfem/shader-skills](https://github.com/gokayfem/shader-skills)** - 186 tested GLSL functions for Shadertoy-style shaders, with a dependency bundler and a checker that compiles the result. `multi`
- **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)** - HTML-to-MP4 video framework with 21 skills covering planning, animation, media, and rendering. `official` `multi`
- **[Jaksenc/icon-design](https://github.com/Jaksenc/icon-design)** - Matches the icons your app already uses or draws a new set, fixes optical centering, and checks each icon beside text at UI sizes on light and dark backgrounds. `multi`
- **[jakubkrehel/skills](https://github.com/jakubkrehel/skills)** - Fourteen interface skills for typography, color, WCAG 2.2 accessibility, layout, and copy, plus PR review and every-state rendering. `multi`
- **[janestreet/agent_skills](https://github.com/janestreet/agent_skills)** - `socratic-tutor` teaches any topic by questioning: a diagnostic, a 0-5 skill map, one question at a time, spaced review, and a final assessment. `multi`
- **[juliobsz/skills](https://github.com/juliobsz/skills)** - `/awwwards` builds a site from one line and checks it in a real browser; `/jury` scores any site like an awards jury. `multi`
- **[JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video)** - Reverse-engineers a video shot by shot into filmed, AI-generated, or coded, with a remake plan and an HTML report (needs ffmpeg). `multi`
- **[Jurio0304/Rebuttal-Skills](https://github.com/Jurio0304/Rebuttal-Skills)** - An eight-stage conference rebuttal workflow: map each review to the paper, plan the experiments that settle each question, draft replies, and rehearse them against simulated reviewers. `multi`
- **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** - Anti-slop frontend skills that push agents past generic layouts toward premium interfaces. `multi`
- **[lovisdotio/motion2code](https://github.com/lovisdotio/motion2code)** - Rebuilds a motion design video as looping SVG and GSAP code, checked frame by frame against the source. `multi`
- **[Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill)** - Narrated documentary films drawn entirely in code: script, voice, licensed public-domain photos, and one continuous camera timed to each word (needs ffmpeg and Python). `multi`
- **[Nutlope/hallmark](https://github.com/Nutlope/hallmark)** - Anti-slop web design skill with 50 themes, a browser linter at eight widths, and a fresh-context reviewer, plus redesign and audit modes. `multi`
- **[obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)** - Obsidian's official skills for Markdown, Bases, JSON Canvas, the Obsidian CLI, Headless sync, Defuddle, and Knap, now one plugin for Claude Code, Codex, and Cursor. `official` `multi`
- **[owoevan-dev/sfx-skill](https://github.com/owoevan-dev/sfx-skill)** - Designs game sound effects as editable layers of synthesis and CC0 field recordings, with no audio-generation model, and names the licence of every recording used (needs Python with NumPy). `multi`
- **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** - 244 pixel art effects as code, with a skill that makes new ones through a draft, render, look, refine loop and exports sprite sheets. `claude`
- **[pbakaus/impeccable](https://github.com/pbakaus/impeccable)** - One design skill with 24 commands and 59 deterministic detector rules for AI-generated frontends. `multi`
- **[petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles)** - 630 code-drawn 3D film styles, each a six-second clip with a recipe and the C++ behind it, plus a skill that adapts one to your story, then renders and reviews the film. `multi`
- **[petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop)** - Removes 20+ AI writing patterns while keeping your voice, and lists every change. `multi`
- **[pritamux/gridlines](https://github.com/pritamux/gridlines)** - Alignment pass that draws guide lines down an interface, lists every item that misses its line, and fixes the padding. `multi`
- **[remotion-dev/skills](https://github.com/remotion-dev/skills)** - Programmatic video-with-React skills from the Remotion team. `official`
- **[tt-a1i/archify](https://github.com/tt-a1i/archify)** - Turns an idea, plan, or codebase into an interactive, source-linked HTML diagram you can refine and share. `multi`
- **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** - Explains an idea by building it as an interactive isometric machine in SVG, WebGL, or 3D, and zooms in on every joint to check it. `multi`
- **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** - Pure-Rust headless 3D modeling engine with a skill, CLI, and MCP server: a short pipe language builds watertight parts and exports GLB, STEP, STL, previews, and dimensioned blueprints (GPL-3.0). `multi`
- **[xikhar/papercraft](https://github.com/xikhar/papercraft)** - Builds games, scenes, pages, and videos in one pop-up papercraft style, from hinged cardstock pieces to a tilt-shift lens, with a measure-and-critique loop. `multi`
- **[xikhar/pixelcore](https://github.com/xikhar/pixelcore)** - Lit, layered pixel art for games, loops, stills, UI screens, and characters, rendered by a bundled WebGL2 engine that computes the light, with timed look rounds and checks before handover. `multi`

### Catalogs

*Indexes of many skills. Start here when this list is too narrow.*

- **[heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills)** - Tutorials, a platform docs map, and discovery pointers. `catalog`
- **[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)** - Large curated index of official team skills across major vendors. `catalog`

<div align="right">

[![][back-to-top]](#readme-top)

</div>

---

## How it works

> [!NOTE]
> The README is the living catalog. Each edition is archived as a dated file under [`weeks/`](weeks/), so history stays readable and the catalog stays short.

```text
  discover ──► filter ──► publish ──► archive
     │            │           │           │
  skills.sh    installable  README     weeks/
  official     documented   + labels   YYYY-MM-DD.md
  org packs    canonical
```

| Stage | What happens | Output |
| :-- | :-- | :-- |
| **Discover** | Watch skills.sh, official org packs, and trusted indexes | Candidate list |
| **Filter** | Keep installable, documented skills; drop pastebins and mirrors | Curated shortlist |
| **Publish** | Update the catalog and pick the week's featured tracks | This README |
| **Archive** | Ship a dated edition with narrative, sources, and cost notes | [`weeks/`](weeks/) |

<div align="right">

[![][back-to-top]](#readme-top)

</div>

---

## Ecosystem

The sources behind each edition, checked every edition.

| Source | Role | Link |
| :-- | :-- | :-- |
| skills.sh | Install leaderboard and discovery | [skills.sh](https://www.skills.sh/) |
| agentskills.io | Open skill format specification, now under the Agentic AI Foundation | [Specification](https://agentskills.io/specification) |
| officialskills.sh | Index of official org skills | [officialskills.sh](https://officialskills.sh/) |
| VoltAgent awesome list | Curated official team packs | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| Cursor docs | Platform skill APIs and built-ins | [cursor.com/docs/skills](https://cursor.com/docs/skills) |
| Anthropic docs | Agent Skills product overview | [docs.anthropic.com](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview) |

<div align="right">

[![][back-to-top]](#readme-top)

</div>

---

## Contributing

Know a skill that belongs here? Open a pull request that adds **one entry** to the right shelf, in alphabetical order:

```md
- **[Name](https://github.com/owner/repo)** - One precise sentence. `label` `label`
```

Link the canonical source, use labels from [Reading an entry](#reading-an-entry), and say in the PR why it clears the inclusion bar. The full checklist is in [CONTRIBUTING.md](CONTRIBUTING.md).

[![][pr-welcome-shield]](CONTRIBUTING.md)

<div align="right">

[![][back-to-top]](#readme-top)

</div>

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

The list is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Each linked skill keeps its own license.

---

<div align="center">

**New edition on the 1st and 15th** · Archive in [weeks/](weeks/) · Inspired by [sindresorhus/awesome](https://github.com/sindresorhus/awesome) · Style nods to [lobehub/lobe-chat](https://github.com/lobehub/lobe-chat)

</div>

<!-- MARKDOWN LINKS & IMAGES -->

[awesome-link]: https://github.com/sindresorhus/awesome
[awesome-shield]: https://cdn.jsdelivr.net/gh/sindresorhus/awesome@d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg
[back-to-top]: https://img.shields.io/badge/-BACK_TO_TOP-3D0B29?style=flat-square
[banner-image]: ./assets/banner-dark.svg
[date-badge]: https://img.shields.io/badge/DATE-2026.12.15-E8A4B8?style=for-the-badge&labelColor=black
[edition-shield]: https://img.shields.io/badge/edition-10_%C2%B7_2026.12.15-7C2547?style=for-the-badge&labelColor=black
[focus-badge]: https://img.shields.io/badge/FOCUS-before_it_lands-BB4E6F?style=for-the-badge&labelColor=black
[license-shield]: https://img.shields.io/badge/license-CC0--1.0-FFF9F4?style=for-the-badge&labelColor=black
[picks-badge]: https://img.shields.io/badge/PICKS-07-FFF9F4?style=for-the-badge&labelColor=black
[pr-welcome-shield]: https://img.shields.io/badge/submit_a_skill-%E2%86%92-BB4E6F?style=for-the-badge&labelColor=black
[prs-shield]: https://img.shields.io/badge/PRs-welcome-BB4E6F?style=for-the-badge&labelColor=black
[skills-shield]: https://img.shields.io/badge/skills-105-E8A4B8?style=for-the-badge&labelColor=black
[week-badge]: https://img.shields.io/badge/EDITION-10-7C2547?style=for-the-badge&labelColor=black
[weekly-shield]: https://img.shields.io/badge/cadence-twice_monthly-BB4E6F?style=for-the-badge&labelColor=black
