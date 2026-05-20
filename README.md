# NIS-2 & EU AI Act Compliance Orchestrator – Automated TOM, DPA & GDPR Audit Engine

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://Professional091.github.io)

**Revolutionize your compliance posture with a unified, autonomous assessment pipeline for NIS-2, EU AI Act, GDPR, TOM, and DPA frameworks.** This repository provides a modular, AI-driven engine that ingests your security controls, data processing activities, and AI model documentation to generate real-time compliance reports, gap analyses, and remediation roadmaps.

## Table of Contents

- [Why This Exists](#why-this-exists)
- [Core Architecture (Mermaid Diagram)](#core-architecture-mermaid-diagram)
- [Key Features That Set This Apart](#key-features-that-set-this-apart)
- [Example Profile Configuration](#example-profile-configuration)
- [Example Console Invocation](#example-console-invocation)
- [Emoji OS Compatibility Table](#emoji-os-compatibility-table)
- [OpenAI & Claude API Integration](#openai--claude-api-integration)
- [Responsive UI & Multilingual Support](#responsive-ui--multilingual-support)
- [24/7 Customer Support & Disclaimer](#247-customer-support--disclaimer)
- [License](#license)

---

## Why This Exists

In the labyrinth of 2026 regulatory requirements, organizations face a hydra-headed monster: every new directive (NIS-2 for critical infrastructure, EU AI Act for algorithmic accountability, GDPR for data privacy) demands separate, often overlapping, compliance verification. Most tools treat them in silos, leading to duplicated effort, missed cross-references, and audit fatigue.

This project is the **Swiss Army knife of compliance** – a single engine that speaks the language of TOM (Technical and Organizational Measures), DPA (Data Processing Agreements), and AI risk classification. It automates the tedious crosswalk between, say, a NIS-2 incident response protocol and a GDPR data breach notification timeline, while also evaluating whether your AI model qualifies as "high-risk" under the AI Act. No more spreadsheets, no more manual gap analysis.

---

## Core Architecture (Mermaid Diagram)

Below is the high-level flow of data through the orchestra pipeline. The engine ingests raw configuration and policies, processes them through a rules engine and LLM-based reasoning, and outputs actionable compliance artifacts.

```mermaid
graph TD
    A[Ingest Profile Configuration] --> B[Control Mapper]
    B --> C[NIS-2 Rule Engine]
    B --> D[EU AI Act Classifier]
    B --> E[GDPR Article Parser]
    C --> F[TOM Gap Analyzer]
    D --> G[Risk Tier Calculator]
    E --> H[DPA Compliance Checker]
    F --> I[Consolidated Report Generator]
    G --> I
    H --> I
    I --> J[Remediation Roadmap]
    I --> K[Audit-Ready PDF/JSON]
    J --> L[Continuous Monitoring Loop]
    K --> L
    L --> B
```

The loop ensures that as controls change, the engine recalculates compliance posture in near real-time.

---

## Key Features That Set This Apart

- **Multi-Framework Crosswalking** – Automatically maps a single control (e.g., "access control") across NIS-2 Article 18, GDPR Article 32, and EU AI Act Article 10, highlighting where requirements diverge.
- **AI Risk Classification Engine** – Uses a hybrid of deterministic rules and LLM reasoning to classify AI systems (e.g., chatbots, biometric sorting, credit scoring) into prohibited, high-risk, limited, or minimal risk tiers per the AI Act.
- **TOM Maturity Scoring** – Evaluates your Technical and Organizational Measures against a 1–5 maturity model, with concrete recommendations for improvement.
- **DPA Clause Analyzer** – Integrates with your existing Data Processing Agreements, flagging missing or non-compliant clauses (e.g., absence of data retention schedules or sub-processor approval mechanisms).
- **Real-Time Alerts** – When a regulation is updated (via periodic web scraping of EUR-Lex or NIS Cooperation Group), the engine triggers a delta report against your current compliance profile.
- **Zero-Trust Architecture Support** – Designed to run fully air-gapped if needed, with local LLM inference using Ollama or similar.

### SEO-Optimized Keywords Integrated Naturally

This tool focuses on **automated GDPR compliance audit software**, **NIS-2 gap analysis tools for critical infrastructure**, **EU AI Act risk classifier for developers**, **TOM maturity assessment frameworks**, and **DPA clause validation engines**. It is built for DPOs, CISOs, AI ethics officers, and legal teams who need **one source of truth for multi-framework compliance**.

---

## Example Profile Configuration

Below is a sample `compliance-profile.yaml` file that feeds the engine. This defines your organization's controls, AI systems, and data processing activities.

```yaml
organization:
  name: "NovaTech Critical Infra GmbH"
  sector: "Energy"  # NIS-2 essential entity
  country: "Germany"
  dpa_signee: "2024-01-15"

ai_systems:
  - name: "SmartGridAnomalyDetector"
    description: "ML model for real-time load forecasting and anomaly detection in power distribution"
    training_data_origin: "EU citizens' consumption patterns"
    uses_biometric: false
    uses_profiling: true
    market_placement_date: "2026-02-01"
    intended_impact: "Critical infrastructure stability"

controls:
  - standard: "ISO 27001"
    mapped_to: ["NIS-2_Art18", "GDPR_Art32"]
    status: "implemented"
    evidence_link: "https://internal.audit/control-45"
  - standard: "CIS Control 6 (Access Control)"
    mapped_to: ["NIS-2_Art21", "EU_AIA_Art12"]
    status: "planned"
    planned_remediation_date: "2026-06-30"

tom_measures:
  - category: "Encryption at Rest"
    maturity_level: 4
    description: "AES-256 for all databases; key rotation every 90 days"
  - category: "Incident Response"
    maturity_level: 2
    description: "Manual playbook only; no automated containment yet"
```

---

## Example Console Invocation

Once installed, run the compliance engine from your terminal. Below is a typical invocation that generates a full report.

```bash
# Run a comprehensive audit based on your profile and output a results directory
compliance-orchestrator --profile nova-tech-complete.yaml \
                        --frameworks nis2,gdpr,eu_ai_act \
                        --output-format json,pdf \
                        --ai-risk-threshold high \
                        --api-key openai:sk-... \
                        --stream-logs
```

**Sample output (truncated JSON):**

```json
{
  "organization": "NovaTech Critical Infra GmbH",
  "timestamp": "2026-07-15T14:30:00Z",
  "framework_summaries": {
    "nis2": {"control_compliance_percentage": 72, "critical_gaps": ["IR automation"]},
    "gdpr": {"dpa_validity": "breached", "missing_clauses": ["sub-processor notification"]},
    "eu_ai_act": {"risk_classification": "high_risk", "required_actions": ["human oversight mechanism"]}
  },
  "tom_score": 3.2,
  "total_recommendations": 14
}
```

---

## Emoji OS Compatibility Table

The orchestration engine and its UI are tested across all major platforms. Below is the compatibility matrix as of 2026.

| OS | CLI Tool | Dashboard UI | PDF Export | Automated Alerts |
|---|---|---|---|---|
| Windows 11 | ✅ Native | ✅ Browser | ✅ Adobe plugin | ✅ Service runs as daemon |
| macOS (Sequoia) | ✅ Darwin binary | ✅ Safari/Chrome | ✅ Native macOS print | ✅ LaunchAgent integration |
| Ubuntu 24.04 LTS | ✅ Package install | ✅ Any modern browser | ✅ via LibreOffice | ✅ systemd service |
| Alpine Linux | ✅ Static binary | ✅ Lightweight SPA | ✅ Headless mode | ✅ cron-based |
| iOS/iPadOS | ❌ No CLI | ✅ Responsive web | ✅ Print-to-PDF | ❌ No background execution |
| Android | ❌ No CLI | ✅ Responsive web | ✅ Print-to-PDF | ❌ No background execution |

---

## OpenAI & Claude API Integration

Harness the power of large language models to interpret ambiguous regulatory language and generate human-readable justifications for your compliance status. The engine supports both OpenAI's GPT-4o and Anthropic's Claude 3.5 Sonnet as reasoning backends.

**How it works:** When the deterministic rules engine finds a borderline case (e.g., whether a certain access log retention qualifies as "reasonable" under NIS-2 Article 23), it queries the LLM with a structured prompt containing the relevant legal text, your control evidence, and a question. The LLM returns a reasoned opinion, which is then included in the audit report as a separate, auditable note.

**Configuration example (environment variables):**

```bash
export COMPLIANCE_LLM_PROVIDER="openai"
export OPENAI_API_KEY="sk-..."
# OR
export COMPLIANCE_LLM_PROVIDER="anthropic"
export ANTHROPIC_API_KEY="sk-ant-..."
```

You can also run entirely open-source models (like `Mixtral 8x22B`) via a local endpoint for air-gapped deployments.

---

## Responsive UI & Multilingual Support

The dashboard is built on a reactive framework (React 19 + Next.js 15) that adapts seamlessly from a 4K desktop monitor to a 6-inch phone screen. Every chart, table, and filter collapses into a mobile-friendly stack without losing functionality.

**Multilingual capabilities:** The report generator currently supports English, German, French, Spanish, and Italian. Regulatory summaries are available in the official EU language of the directive. For example, when auditing against the German version of GDPR (BDSG), the engine can produce a fully localized German report with proper legal terminology. Additional languages can be added via a simple JSON locale file.

![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://Professional091.github.io)

---

## 24/7 Customer Support & Disclaimer

### Support

This project is maintained by a community of compliance engineers and legal tech enthusiasts. For urgent issues, open a GitHub Discussion tagged `support`. For non-critical questions, use the `Q&A` category. We aim to respond within 24 hours on business days. There is no official 24/7 phone support – this is an open-source tool, not a managed compliance platform.

### Disclaimer

**Important:** This software is provided as a compliance assistance tool, not as a substitute for professional legal advice. Regulatory interpretations vary by jurisdiction and evolve rapidly. The automated gap analysis, AI risk classification, and DPA clause validation are based on publicly available texts of NIS-2 (Directive 2022/2555), EU AI Act (Regulation 2024/1689), and GDPR (Regulation 2016/679) as of mid-2026. Always consult with a qualified data protection officer or legal counsel before acting on any output from this tool. The authors assume no liability for fines, penalties, or other damages resulting from reliance on this software.

---

## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://Professional091.github.io)