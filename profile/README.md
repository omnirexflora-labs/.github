<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/omnirexflora-labs/omnicoreagent/main/assets/brand/omnicoreagent-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/omnirexflora-labs/omnicoreagent/main/assets/brand/omnicoreagent-logo-light.svg" alt="OmniCoreAgent" width="420"/>
  </picture>
</p>

<p align="center">
  <strong>OmniCoreAgent: The Python runtime for unattended, governed agents</strong><br />
  <em>Policy-checked before every action, idempotency-safe across crashes, and trace-backed for continuous learning.</em>
</p>

<p align="center">
  <a href="https://github.com/omnirexflora-labs/omnicoreagent"><img src="https://img.shields.io/badge/Flagship-OmniCoreAgent-black?style=flat-square&logo=github" alt="OmniCoreAgent"></a>
  <a href="https://docs-omnicoreagent.omnirexfloralabs.com/docs"><img src="https://img.shields.io/badge/Docs-Read-blue?style=flat-square" alt="Docs"></a>
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/Python-3.12+-blue?style=flat-square&logo=python" alt="Python 3.12+"></a>
  <a href="https://github.com/omnirexflora-labs/omnicoreagent/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License"></a>
</p>

---

## Install

```bash
pip install omnicoreagent            # Python 3.12–3.14
export LLM_API_KEY=your_api_key
```

[Quickstart](https://docs-omnicoreagent.omnirexfloralabs.com/docs/getting-started/quickstart) ·
[Docs](https://docs-omnicoreagent.omnirexfloralabs.com/docs) ·
[Production Proving](https://github.com/omnirexflora-labs/omnicoreagent/blob/main/engineering/validation/production-proving.md) ·
[How It Compares](https://docs-omnicoreagent.omnirexfloralabs.com/docs/comparison)

---

## One Runtime, Four Layers

| Layer | What it gives you |
| --- | --- |
| **Harness** | Native tool loop, MCP client, Monty code mode (`run_code`), workspace, skills, sub-agents, and worker profiles. |
| **Control** | Pre-action policies (`allow`, `ask`, `deny`), human approvals, pre-call dollar/token budgets, and isolated sandboxes (Docker, E2B, Modal, Daytona, Vercel). |
| **Durability** | Checkpointed runs that pause for approvals or top-ups, survive process crashes without re-running non-idempotent side effects, and run as background workers or `OmniServe` replicas. |
| **Evidence** | Full step-by-step trajectories, redacted by default, OTLP/LangSmith/Opik/JSONL export, delayed `record_outcome` rewards, and `training_records` for evaluation and RL/fine-tuning. |

---

## Repositories

| Repository | Role |
| --- | --- |
| [**`omnicoreagent`**](https://github.com/omnirexflora-labs/omnicoreagent) | **Flagship runtime & Python SDK** — includes the CLI (`omnicoreagent`), REST/SSE server (`omniserve`), Harbor benchmark adapter, and production proving apps ([`apps/steward`](https://github.com/omnirexflora-labs/omnicoreagent/tree/main/apps/steward), [`apps/support_desk`](https://github.com/omnirexflora-labs/omnicoreagent/tree/main/apps/support_desk)). |
| [**`omnicoreagent-steward-demo`**](https://github.com/omnirexflora-labs/omnicoreagent-steward-demo) | **Flagship reference demo** — cloneable Autonomous Breach Containment Steward proving live Redis Streams DLQ, Monty `run_code`, poisoned MCP firewall, pre-action `ASK` override, real OS `SIGKILL (-9)` recovery, and live exploit re-probe. |
| [**`fpcl-paper`**](https://github.com/omnirexflora-labs/fpcl-paper) & [**`fpcl-benchmarks`**](https://github.com/omnirexflora-labs/fpcl-benchmarks) | **Research & reproducibility proof** — Policy-Constrained Financial Execution for Autonomous Agents (FPCL). |

> **Consolidation note:** Both [`omnimemory`](https://github.com/omnirexflora-labs/omnimemory) and [`OmniDaemon`](https://github.com/omnirexflora-labs/OmniDaemon) are now archived. Event-driven Redis Streams triggers (`omnicoreagent[events]`) and governed, crash-safe background execution live under one unified runtime inside **`omnicoreagent`**.

---

Built by [Abiola Adeshina](https://github.com/Abiorh001) ([@abiorhmangana](https://x.com/abiorhmangana)) · [omnirexfloralabs.com](https://omnirexfloralabs.com)
