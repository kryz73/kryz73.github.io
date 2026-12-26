# Design Plan: Pulkit Katariya (`kryz73`) Portfolio

## 1. Concept: The Compute Bench

Most developer portfolios fall into one of two tired templates: dark neon SaaS cards with glowing gradients, or a quiet static resume page in light mode. Neither fits work that sits across C printing filters, AVX2 register tiling, Kubernetes state machines, and grounded LLM applications.

**Direction:** Build the site as an **interactive engineering workbench**. It uses a high-contrast drafting-paper canvas (`#eef1f5`) with clean hairline-bordered interactive panels so the page leads directly with identity, status, actions, and real project artifacts. A working **Paper / Console** polarity toggle in the header flips the entire workbench with CSS custom properties.

Nothing moves purely for decoration. Every interactive surface maps directly to real engineering artifacts in the repositories.

## 2. Color Tokens

Two coherent polarities controlled via `data-theme="paper" | "console"` on `<html>`:

| Token | Paper (Default) | Console (Dark) | Role |
| :--- | :--- | :--- | :--- |
| `--bg` | `#eef1f5` | `#0b0e14` | Primary canvas with subtle coordinate grid |
| `--surface` | `#ffffff` | `#121721` | Interactive sheets, drawers, open-source bench |
| `--surface-2` | `#e4e9f0` | `#19202e` | Recessed tracks, segmented controls, code chips |
| `--ink` | `#0e131a` | `#edf2f8` | Primary typography and headings |
| `--ink-2` | `#3d4857` | `#b0bccd` | Body prose |
| `--ink-3` | `#596575` | `#7e8da3` | Secondary metadata and axis labels |
| `--rule` | `#cfd6e0` | `#242e40` | Hairline structural borders |
| `--accent` | `#1648e8` | `#5b8cff` | Primary interactive signal (active states, links, vector lanes) |
| `--signal-ok` | `#0a7d52` | `#2fd08f` | Merged PRs, live deployments, peak benchmark highlight |
| `--signal-warn` | `#a45b00` | `#f5a623` | Open PR status |

Avoiding cliché palettes: no warm cream/terracotta, no purple/cyan gradient washes, no single colored headline word, no acid-green terminal parody.

## 3. Typography

- **Display:** `Bricolage Grotesque` (600, 700, 800). Tight negative tracking (`-0.035em` on hero display) for crisp architectural authority.
- **Body & UI:** `IBM Plex Sans` (400, 500, 600). Tabular numerals (`font-variant-numeric: tabular-nums`) across all metrics, diffs, and chart axes. Line lengths capped below 70 characters.
- **Code & Telemetry:** `IBM Plex Mono` (400, 500) strictly for literal code paths (`pwgtopdf.c`, `pkg/controllers/jobflow/state/`), PR numbers, register labels (`YMM0-YMM14`), and command-palette shortcuts.

Headings stay in sentence case. No ALL-CAPS tracked eyebrows, no decorative `01 / 02 / 03` numbering on unordered lists, no em-dash connectors, no forced sales copy.

## 4. Layout Wireframe

```text
┌──────────────────────────────────────────────────────────────────────┐
│ kryz73   [Open source] [Systems lab] [Projects] [About]   [⌘K] [◐] PDF│
│ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ (2px scroll-linked progress rail)                 │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│ Pulkit Katariya                                                      │
│ Systems code, open-source patches, and ML tools that ship.           │
│                                                                      │
│ ┌──────────────────────────────────────────────────┬───────────────┐ │
│ │ Status, concise intro, Resume / GitHub / Copy    │ PaperSpec     │ │
│ │ email actions                                    │ ACAD-ERP      │ │
│ │                                                  │ OpenPrinting  │ │
│ │                                                  │ CNCF Volcano  │ │
│ └──────────────────────────────────────────────────┴───────────────┘ │
│                                                                      │
├──────────────────────────────────────────────────────────────────────┤
│ Open source bench                                                    │
│  [Tab: OpenPrinting / libcupsfilters]  [Tab: CNCF Volcano]           │
│  • OpenPrinting: interactive C filter pipeline diagram               │
│    (PDF/PWG -> universal -> pdftopdf -> ghostscript/pwgtopdf -> ...) │
│    Click PR #465 / #513 / #569 to illuminate exact filters touched   │
│    and inspect real file count + line delta.                         │
│  • Volcano: interactive SVG state-machine graph                      │
│    Click states (Pending, Running, Succeed, Failed, Terminating)     │
│    or switch to Queue state machine (Open, Closing, Closed, Unknown) │
│                                                                      │
├──────────────────────────────────────────────────────────────────────┤
│ Interactive data labs                                                │
│  ┌──────────────────────────────┬──────────────────────────────────┐ │
│  │ Viral ablation explorer      │ Harvest 13-checkpoint sampler    │ │
│  │ Tabs: Exp 6 / Exp 4 / Exp 2  │ Interactive 0.5h-60h timeline    │ │
│  │ Real animated SVG PR-AUC bars│ Click checkpoints to inspect     │ │
│  │ Hover/click for ROC-AUC & F1 │ dense early sampling & Stage 1/2 │ │
│  └──────────────────────────────┴──────────────────────────────────┘ │
│                                                                      │
├──────────────────────────────────────────────────────────────────────┤
│ Selected projects      Filter: [All] [Systems] [AI & ML] [Web]       │
│  Asymmetric bento grid (zero identical card spam):                   │
│  • PaperSpec (span 2, live animated pipeline + Render live demo)     │
│  • ACAD-ERP (span 1, Vercel live demo)                               │
│  • Scalable URL Shortener (span 1)                                   │
│  • GEMM Engine (span 1)  • ResolvER (span 1)  • ST-GRAD (span 1)     │
│  Every card opens a slide-over Inspector Drawer with architecture    │
│  notes, benchmarks, tradeoffs, and direct links.                     │
│                                                                      │
├──────────────────────────────────────────────────────────────────────┤
│ Background ledger (2 columns: technical skills + IIITM/WQU/AXIS)     │
│ Contact band (direct email, Copy button with toast, GitHub, LinkedIn)│
└──────────────────────────────────────────────────────────────────────┘
```

## 5. Signature Dynamic & Interactive Systems

1. **OpenPrinting Filter Pipeline Tracer:** Clicking PR `#465`, `#513`, or `#569` illuminates the exact C filter nodes modified by that commit/PR, animates the active signal path, and updates the inspection panel with exact diff counts (`+1,375/-59`, `pwgtopdf.c +338/-183`, `17 files +1,556/-244`) and GitHub PR links.
2. **CNCF Volcano Interactive State-Machine Explorer:** Clickable SVG graph toggling between `JobFlow` (`Pending`, `Running`, `Succeed`, `Failed`, `Terminating`) and `Queue` (`Open`, `Closing`, `Closed`, `Unknown`). Selecting a state highlights reachable transitions and displays the real tested Go package.
3. **Viral Ablation Chart Explorer:** Animated SVG bar chart driven by verified metrics from `viral/README.md` across three real suites (`Experiment 6: Model families`, `Experiment 4: Comment dynamics`, `Experiment 2: Feature modalities`). Hover or click bars to read exact PR-AUC, ROC-AUC, and F1 scores.
4. **Harvest 13-Checkpoint Sampling Timeline:** Interactive non-uniform timeline (`0.5, 1, 1.5, 2, 3, 4, 5, 6, 12, 24, 36, 48, 60h`) displaying why early sampling is dense, marking Stage 1 (`1h`) and Stage 2 (`6h`) comment harvests, and calculating active checkpoint metadata cleanly on click/hover.
5. **Command Palette (`Cmd/Ctrl + K` or `/`):** Instant keyboard-navigable launcher with live filtering to jump to sections, open project inspector drawers, launch live demos (`PaperSpec`, `ACAD-ERP`), open `resume.pdf`, switch `Paper / Console` theme, or copy email.
6. **Slide-Over Project Inspector Drawer:** Clicking any project opens a crisp side sheet (`Esc` to close, backdrop click, restored focus) showing architecture breakdown, verified facts, design tradeoffs, stack, and live/source URLs.

## 6. Motion & Accessibility Contract

- All motion serves user interaction. No bouncing scroll reveals on every section.
- Respect `prefers-reduced-motion: reduce`: disables animated signal pulses, progress bar easing, and drawer slides.
- Full keyboard accessibility: skip link, `:focus-visible` cobalt ring, `aria-pressed` on filters/modes, `aria-selected` on tabs, `role="dialog"` with `aria-modal="true"` on the command palette and inspector drawer, `Escape` dismissal, focus return to trigger.
- Responsive from `360px` phones through `1440px+` wide displays. Single-file zero-build HTML/CSS/JS deployed directly to GitHub Pages.

## 7. Verified Fact Inventory (Zero Invented Numbers)

- **OpenPrinting/libcupsfilters:** PR `#465` merged (`12 files, +1,375/-59`, print-as-image support `#279`, 3 new regression suites), PR `#513` merged (`pwgtopdf.c, +338/-183`, cached ICC streams, PDF 1.7 streaming, `test-pwgtopdf-icc`), PR `#569` merged (`17 files, +1,556/-244`, `inputfd`/`outputfd` leaks and aliasing fixes).
- **CNCF Volcano:** `pkg/controllers/queue/state/`, `pkg/controllers/job/state/`, `pkg/controllers/jobflow/state/` (7 files, 423 lines, 100% statement coverage).
- **GEMM:** Naive triple-loop to 3-level cache blocking (`NC -> KC -> MC`) and Goto packing to `6x16` AVX2/FMA micro-kernel (15 of 16 YMM registers, 12 FMAs / 96 FLOPs per step), `70+ GFLOPS` peak (intermediate modes illustrate access pattern, never fabricated GFLOPS numbers).
- **PaperSpec:** Live at `https://paperspec.onrender.com/`, repo `kryz73/paperspec`, OpenAlex/Crossref/arXiv/OpenReview/Semantic Scholar, SSRF DNS/CIDR blocking + 4-hop redirect checks, Gemini Pydantic v2 JSON with `12s` timeout and `partial_no_llm` fallback, PyMuPDF up to 14 pages / 28,000 chars, optional PostgreSQL 24h TTL cache (Render runs in-memory with Gemini enabled), `43 passed` pytest tests.
- **Viral:** `65,881` matched videos, `4.1M+` comments (Kaggle dataset `pulkitkr/youtube-virality-temporal-dynamics`), 7 ablations, exact tables from `viral/README.md` (`Exp 2`, `Exp 4`, `Exp 6`).
- **Harvest:** `24/7` Go daemon on AWS EC2 `t4g.micro` (ARM64), `10,000 units/day` YouTube API quota across `3,500+` channels (`0.02 units/snapshot`), 13 checkpoints (`0.5h..60h`), Stage 1 (`1h`) & Stage 2 (`6h`) comments, SQLite WAL + Snappy Parquet, ~`20 MB` multi-stage `scratch` Docker image.
- **ACAD-ERP:** Live at `https://acad-erp.vercel.app`, 9 domains, PostgreSQL, JWT HTTPBearer + Argon2 RBAC, fee status tracking with student privacy isolation, Strawberry GraphQL + Next.js/React.
- **Scalable URL Shortener:** Go (`Chi`), Base62 encoding, PostgreSQL (`pgxpool`), Redis Cache-Aside (`<1ms`), fail-open per-IP rate limiting, Nginx reverse proxy, 4-container Docker Compose, GitHub Actions CI (`-race` + Buildx).
- **ResolvER:** `50,000+` multimodal records, Sentence-Transformers on Dual Tesla T4 GPUs, FAISS (`>95%` candidate reduction), LightGBM ranker.
- **ST-GRAD:** PyTorch MVCA & bidirectional diffusion, Integrated Gradients, 42 automated tests, local `Qwen2.5-3B-Instruct` (GGUF via `llama-cpp-python`), non-causal grounding prompts, `3.7 GB` VRAM swapping.
- **Background:** IIITM Gwalior B.Tech Mathematics & Scientific Computing (`2024-2028`, CGPA `8.11/10`), WorldQuant University Applied Data Science Lab (Credly), Founder & Executive Lead at AXIS.
