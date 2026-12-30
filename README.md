<div align="center">

# Kent (`kentKH245`)
### Deterministic, Auditable, and Zero-Bloat AI Systems

Building verifiable AI agent workflows, document intelligence pipelines, and CPU-only engineering tools.<br/>
Focused on solving the production **last mile**: eliminating hallucinations, enforcing citation integrity, and shipping lean Python systems without GPU burn.

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-kentKH245-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kentKH245)
![Status](https://img.shields.io/badge/Open_To-AI_Agent_Engineering_%7C_FinTech_%26_RegTech_AI_%7C_Consulting-10B981?style=for-the-badge)

</div>

## 🪪 About My Works


https://github.com/user-attachments/assets/50d32e26-66fb-4b28-82e8-e534a85fe1d8


---

## ⚙️ The Forge Suite: End-to-End Agent Pipeline

![The Forge Suite Pipeline](./assets/forge-pipeline.gif)

Instead of disconnected prompts, the **Forge Suite** (fronted by `intake-gate` and governed by `harness-guard`) is a modular, zero-dependency toolkit covering the full lifecycle from ambiguity triage and raw ingestion to verified executive delivery:

```mermaid
flowchart LR
    I["🚦 intake-gate<br/>Triage & Contract"] --> HG

    subgraph HG ["🔒 harness-guard (Execution Control Plane & Verification Harness)"]
        direction LR
        A["📄 doc-forge<br/>Ingest"] --> B["🔍 diff-forge<br/>Compare"]
        A --> C["📚 research-forge<br/>Investigate"]
        S["🕸️ scraper-forge<br/>Extract"] --> C
        B --> D["🛡️ audit-forge<br/>Verify"]
        C --> D
        D <--> M["🧠 memory-forge<br/>Govern"]
        D --> E["📊 brief-forge<br/>Deliver"]
        D --> F["🎬 frame-forge<br/>Render"]
    end

    style I fill:#f1f5f9,stroke:#475569,color:#0f172a
    style HG fill:#fff1f2,stroke:#e11d48,stroke-width:2px,stroke-dasharray: 6 4,color:#881337
    style A fill:#eef2ff,stroke:#4f46e5,color:#1e1b4b
    style S fill:#eef2ff,stroke:#4f46e5,color:#1e1b4b
    style B fill:#f0fdf4,stroke:#16a34a,color:#14532d
    style C fill:#f0fdf4,stroke:#16a34a,color:#14532d
    style D fill:#fef3c7,stroke:#d97706,color:#78350f
    style M fill:#f3e8ff,stroke:#9333ea,color:#3b0764
    style E fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style F fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
```

| Stage | Repository | What It Solves |
| :--- | :--- | :--- |
| **Ingest** | **[doc-forge](https://github.com/kentKH245/doc-forge)** | Converts PDF, Office, HTML, audio, and web pages into clean, structure-preserving Markdown for LLM/RAG pipelines. |
| **Extract** | **[scraper-forge](https://github.com/kentKH245/scraper-forge)** | Zero-dependency web reverse-engineering and repeatable scraper builder for data extraction and internal JSON/API discovery. |
| **Compare** | **[diff-forge](https://github.com/kentKH245/diff-forge)** | Deterministic contract, spreadsheet, and regulatory circular (HKEX/SFC/HKMA) redlining with numeric delta checks. |
| **Investigate** | **[research-forge](https://github.com/kentKH245/research-forge)** | Multi-source research CLI with 4-tier source gating, arXiv/DOI/PubMed deduplication, and evidence ledgers. |
| **Verify** | **[audit-forge](https://github.com/kentKH245/audit-forge)** | Institutional fact-checking and citation/URL integrity auditor across open-web and local-document modes. |
| **Govern** | **[memory-forge](https://github.com/kentKH245/memory-forge)** | Project-local SQLite + FTS5 bi-temporal agent memory, drift detection, and reusable playbook governance. |
| **Deliver** | **[brief-forge](https://github.com/kentKH245/brief-forge)** | Compiles executive memos, SOPs, and 16:9 slide decks (DOCX/PPTX/HTML/EML) with built-in PII redaction. |
| **Render** | **[frame-forge](https://github.com/kentKH245/frame-forge)** | 100% CPU-only Python motion-graphics engine rendering deterministic MP4/GIF explainers with synced narration. |

---

## 🎯 Control, Reasoning & Decision Skills

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🚦 <a href="https://github.com/kentKH245/intake-gate">intake-gate</a></h3>
      <p>Layer 00 bilingual intake triage, blocking ambiguity gate, and contract compiler. Separates missing inputs from safe defaults, picks the minimum downstream pipeline, and emits a ready-to-run JSON contract for <code>harness-guard</code>.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🔒 <a href="https://github.com/kentKH245/harness-guard">harness-guard</a></h3>
      <p>Deterministic offline execution-control CLI and adaptive-depth reasoning loop. Enforces dual-confidence gating, readonly scope, auto-rollback ratchets, strategy pivots, and offline contract verification.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔬 <a href="https://github.com/kentKH245/reasoning-xray">reasoning-xray</a></h3>
      <p>Pure-Markdown epistemic calibration skill for Gemini, Claude, ChatGPT, and DeepSeek. Forces adversarial testing and deterministic <code>VETO</code> escalation to block blind LLM approvals.</p>
    </td>
    <td width="50%" valign="top">
      <h3>⚡ <a href="https://github.com/kentKH245/jev-mode">jev-mode</a></h3>
      <p>Pure-Markdown System-1 typed decision skill inspired by TypeSafe AI's Jev model. Turns chat into a strict JSON-only classifier supporting <code>noul</code>, <code>choice</code>, and <code>score</code> primitives with fail-closed <code>proceed</code>/<code>review</code>/<code>abstain</code> gating.</p>
    </td>
  </tr>
</table>

---

## 🛠️ Core Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-Zero_Dependency_CLIs-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite_%26_FTS5-Agent_Memory-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers_%26_KV-Serverless-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![CPU Video](https://img.shields.io/badge/CPU--Only_Video-Motion_Graphics-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![Markdown](https://img.shields.io/badge/Agent_Skills-Pure_Markdown-111827?style=flat-square&logo=markdown&logoColor=white)

</div>
