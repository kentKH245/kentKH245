<div align="center">
  <img src="./assets/avatar.jpg" width="120" alt="kentKH245 Forged K-Shield" />
  <h1>kentKH245</h1>
  <p><strong>Auditable, Zero-Bloat AI Engineering Systems</strong><br/>Building verifiable agent workflows, document intelligence pipelines, and CPU-only studio tools in Python.</p>
  <p>
    <img src="https://img.shields.io/badge/Python_3-Stdlib_First-58A6FF?style=for-the-badge&logo=python&logoColor=0D1117" alt="Python 3 Stdlib-First" />
    <img src="https://img.shields.io/badge/Runtime-CPU_Only-3FB950?style=for-the-badge" alt="CPU Only" />
    <img src="https://img.shields.io/badge/Open_Source-13_Repositories-A371F7?style=for-the-badge" alt="13 Repositories" />
  </p>
</div>



https://github.com/user-attachments/assets/cf9d4762-ce92-428f-a5e7-d3f277ff61f5




Focused on the production **last mile**: eliminating hallucinations, enforcing citation integrity, and shipping lean, auditable Python systems without GPU burn.

<p align="center">
  <img src="./assets/forge-pipeline.gif" width="840" alt="kentKH245 Thinking Bundle and Forge Suite Film Mode Preview" />
</p>
<!-- Tip: Drag and drop assets/kentKH245-film-sparkbot.mp4 into GitHub's README editor to replace or supplement the GIF above with the full 1080p60 narrated video player. -->

## 🚀 Where to Start

- **Think before committing effort:** [**cortex-os**](https://github.com/kentKH245/cortex-os) brings Calibrated Candor, Reframe, Diverge, and Pre-Mortem modules to stress-test assumptions before writing code.
- **Guard multi-step execution:** [**harness-guard**](https://github.com/kentKH245/harness-guard) wraps downstream workflows in dual-confidence gates, auto-rollback ratchets, and offline verification.
- **Render video without a GPU:** [**frame-forge**](https://github.com/kentKH245/frame-forge) compiles 1080p60 Film Mode MP4s, motion graphics, and interactive WebGPU HTML5 scenes on pure CPU.

## 🧠 Thinking & Control Bundle (Outside the Forge Suite)

Before any tool executes, a three-part **Thinking & Control Bundle** frames the problem, locks scope into a contract, and encloses the runtime in strict guardrails:

| Role | Repository | What It Solves |
| :--- | :--- | :--- |
| **Think** | [**cortex-os**](https://github.com/kentKH245/cortex-os) | Standalone cognitive micro-kernel built on Calibrated Candor with on-demand Reframe, Diverge, Pre-Mortem, and Evolve modules to stress-test assumptions before committing effort. |
| **Triage** | [**intake-gate**](https://github.com/kentKH245/intake-gate) | Front-door ambiguity gate and contract compiler that separates blocking unknowns from safe defaults, selects the minimum pipeline, and emits a strict JSON execution contract. |
| **Control** | [**harness-guard**](https://github.com/kentKH245/harness-guard) | Enclosing execution control plane and verification harness wrapping downstream workflows with dual-confidence gating, Sem/Log/Fix process oracle, auto-rollback ratchets, and offline checks. |

## 🏗️ End-to-End Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'lineColor': '#8b949e', 'textColor': '#f0f6fc'}}}%%
flowchart TB
    subgraph THINK ["🧠 Thinking & Control Bundle (Outside the Forge Suite)"]
        direction LR
        COS["🧭 cortex-os<br/>Reframe • Diverge • Pre-Mortem"] --> IG["🚪 intake-gate<br/>Layer 00 Triage & JSON Contract"]
    end

    IG -->|contract.json| HG

    subgraph HG ["🔒 harness-guard (Execution Control Plane & Verification Harness)"]
        direction TB
        subgraph INGEST ["Ingest & Extract"]
            direction LR
            A["📄 doc-forge<br/>Universal Docs -> MD"]
            S["🕸️ scraper-forge<br/>Web Reverse-Engineering"]
        end
        subgraph ANALYZE ["Compare, Investigate & Verify"]
            direction LR
            B["🔍 diff-forge<br/>Multi-Format Delta"]
            C["📚 research-forge<br/>4-Tier Evidence Ledger"]
            D["🛡️ audit-forge<br/>Citation & Fact Gate"]
            M["🧠 memory-forge<br/>SQLite + FTS5 Brain"]
        end
        subgraph DELIVER ["Deliver & Render"]
            direction LR
            E["📊 brief-forge<br/>Exec Packs (HTML/DOCX/PPTX)"]
            F["🎬 frame-forge<br/>CPU-Only 1080p60 Studio"]
        end

        A --> B
        A --> C
        S --> C
        B --> D
        C --> D
        D <--> M
        D --> E
        D --> F
    end

    subgraph CORE ["🎯 Standalone Dual-Core Engines (Lightweight Single-Skill Modules)"]
        direction LR
        RX["🔬 reasoning-xray<br/>System-2 Epistemic Calibration & VETO"]
        JM["⚡ jev-mode<br/>System-1 Strict JSON-Only Decisions"]
    end

    style THINK fill:#0d1117,stroke:#a371f7,stroke-width:2px,color:#f0f6fc
    style COS fill:#161b22,stroke:#a371f7,color:#f0f6fc
    style IG fill:#161b22,stroke:#58a6ff,color:#f0f6fc
    style HG fill:#0d1117,stroke:#3fb950,stroke-width:2px,stroke-dasharray:6 4,color:#f0f6fc
    style INGEST fill:#0d1117,stroke:#30363d,color:#8b949e
    style ANALYZE fill:#0d1117,stroke:#30363d,color:#8b949e
    style DELIVER fill:#0d1117,stroke:#30363d,color:#8b949e
    style CORE fill:#0d1117,stroke:#58a6ff,stroke-width:1.5px,stroke-dasharray:4 4,color:#f0f6fc
    style A fill:#161b22,stroke:#58a6ff,color:#f0f6fc
    style S fill:#161b22,stroke:#38bdf8,color:#f0f6fc
    style B fill:#161b22,stroke:#d29922,color:#f0f6fc
    style C fill:#161b22,stroke:#a371f7,color:#f0f6fc
    style D fill:#161b22,stroke:#3fb950,color:#f0f6fc
    style M fill:#161b22,stroke:#58a6ff,color:#f0f6fc
    style E fill:#161b22,stroke:#d29922,color:#f0f6fc
    style F fill:#161b22,stroke:#38bdf8,color:#f0f6fc
    style RX fill:#161b22,stroke:#a371f7,color:#f0f6fc
    style JM fill:#161b22,stroke:#3fb950,color:#f0f6fc
    linkStyle default stroke:#8b949e,stroke-width:2px
```

## ⚙️ The Forge Suite (8 Modular Python Tools)

Wrapped inside `harness-guard`, the **Forge Suite** covers the workflow from raw ingestion to verified executive and visual delivery. Core CLI engines run on Python stdlib with zero external dependencies; `frame-forge` uses CPU-only Cairo and FFmpeg.

| Stage | Repository | What It Solves |
| :--- | :--- | :--- |
| **Ingest** | [**doc-forge**](https://github.com/kentKH245/doc-forge) | Converts PDF, Office, HTML, audio, and web pages into clean, structure-preserving Markdown for LLM and RAG pipelines. |
| **Extract** | [**scraper-forge**](https://github.com/kentKH245/scraper-forge) | Stdlib Python web reverse-engineering and repeatable scraper CLI with headless CDP capture and auto-repair. |
| **Compare** | [**diff-forge**](https://github.com/kentKH245/diff-forge) | Multi-format contract, policy, and spreadsheet redlining with numeric delta math and polarity-flip audits. |
| **Investigate** | [**research-forge**](https://github.com/kentKH245/research-forge) | Multi-source research CLI with 4-tier source gating, canonical arXiv/DOI/PubMed deduplication, and evidence ledgers. |
| **Verify** | [**audit-forge**](https://github.com/kentKH245/audit-forge) | Fact-checking and citation/URL integrity auditor across open-web and local-document modes. |
| **Govern** | [**memory-forge**](https://github.com/kentKH245/memory-forge) | Project-local SQLite + FTS5 bi-temporal agent memory, drift detection, and stack-native Second Brain governance. |
| **Deliver** | [**brief-forge**](https://github.com/kentKH245/brief-forge) | Compiles executive memos, incident reports, SOPs, and 16:9 slide decks (HTML/DOCX/PPTX/EML) with built-in PII redaction. |
| **Render** | [**frame-forge**](https://github.com/kentKH245/frame-forge) | 100% CPU-only Python film-mode and motion-graphics engine rendering MP4, GIF, and WebGPU HTML5 visuals. |

## 🎯 Standalone Dual-Core Engines

Lightweight, single-skill cognitive modules that run independently when you want fast structured calibration or typed decisions without spinning up the full bundle:

| Engine | Repository | What It Solves |
| :--- | :--- | :--- |
| **System-2 Calibration** | [**reasoning-xray**](https://github.com/kentKH245/reasoning-xray) | Pure-Markdown metacognitive audit skill forcing adversarial verification, blind process checks, and hard `VETO` escalation to block rubber-stamp approvals. |
| **System-1 Typed JSON** | [**jev-mode**](https://github.com/kentKH245/jev-mode) | Strict JSON-only typed decision engine (`noul`, `choice`, `score`) routing every decision cleanly into `proceed`, `review`, or `abstain` with zero prose drift. |

## 🛠️ Core Stack

<p align="center">
  <img src="https://img.shields.io/badge/Python_3-Stdlib_First-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3" />
  <img src="https://img.shields.io/badge/SQLite_+_FTS5-Local_Memory-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite FTS5" />
  <img src="https://img.shields.io/badge/Cairo_+_FFmpeg-CPU_Film_Mode-007808?style=flat-square&logo=ffmpeg&logoColor=white" alt="Cairo FFmpeg" />
  <img src="https://img.shields.io/badge/Mermaid-Architecture_Graphs-FF3670?style=flat-square&logo=mermaid&logoColor=white" alt="Mermaid" />
  <img src="https://img.shields.io/badge/Three.js-WebGPU_%2F_WebGL2-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js WebGPU" />
</p>
