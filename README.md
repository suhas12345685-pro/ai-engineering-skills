# AI Engineering Agent Skills (28-Skill Production Suite)

A vendor-neutral, production-grade suite of **28 Agent Skills** (`SKILL.md` + `references/`) covering the complete AI Engineering lifecycle—from foundational primitives to scalable, observable, secure, and evaluated production systems.

Every skill follows a strict, non-overlapping contract ([`templates/SKILL.template.md`](./templates/SKILL.template.md)) built around progressive disclosure: concise imperative `SKILL.md` workflows paired with deep checklists, schema rules, and failure matrices under `references/`.

---

## Repository Layout

```text
.
├── skills/
│   ├── <skill-slug>/
│   │   ├── SKILL.md           # Trigger frontmatter + imperative workflow + verification
│   │   └── references/        # Deep checklists, rubrics, schemas & edge-case rules
│   └── ... (28 skills)
├── templates/
│   └── SKILL.template.md      # Master contract template for new skills
├── LICENSE                    # MIT License
└── README.md                  # This catalog & installation guide
```

---

## Installation

### Antigravity / Workspace Discovery
Copy individual skills (or the entire `skills/` directory) into `.agents/skills/` inside your target repository:

```bash
# Install the entire 28-skill suite into a project
mkdir -p .agents/skills
cp -r skills/* .agents/skills/

# Install a single skill
cp -r skills/retrieval-engineering .agents/skills/
```

### Global Install (Machine-Local)
```bash
# Antigravity global skills directory (adjust path for other compatible tools)
mkdir -p ~/.gemini/config/skills
cp -r skills/* ~/.gemini/config/skills/
```

### Other Agent Tools (Claude Code, Cursor, OpenCode, etc.)
Each `skills/<slug>/SKILL.md` is self-contained Markdown with standard YAML `name` and `description` frontmatter and relative `./references/` links. Symlink or copy any skill folder into your tool's skills/commands directory.

---

## 28-Skill Manifest (Conflict-Aware Trigger Matrix)

Skills are grouped into **4 conflict-aware categories** so sibling skills with adjacent concepts maintain crisp, mutually exclusive trigger boundaries.

### Batch 1 — LLM Interface, Contracts & Customization (7 Skills)

| Slug | Category | Distinct Trigger Condition |
| :--- | :--- | :--- |
| [`prompt-engineering`](./skills/prompt-engineering/SKILL.md) | LLM Interface | Authoring, refactoring, or compiling system/task prompts as parameterized signatures with versioned examples (not runtime context packing). |
| [`calling-llm-apis`](./skills/calling-llm-apis/SKILL.md) | LLM Interface | Implementing HTTP/SDK clients, streaming, auth, and vendor-neutral API wrappers against LLM provider endpoints (not model routing policies). |
| [`building-chatbots`](./skills/building-chatbots/SKILL.md) | LLM Interface | Designing conversational chat UIs, thread/message state, streaming rendering, abort/retry UX, and tool-call display components. |
| [`using-langchain`](./skills/using-langchain/SKILL.md) | LLM Interface | Working inside LangChain/LangGraph repositories—explicit state graphs, checkpointers, and deciding when to drop abstractions. |
| [`fine-tuning-models`](./skills/fine-tuning-models/SKILL.md) | Customization | Preparing SFT/DPO datasets and training LoRA/QLoRA adapters when prompting and retrieval fail form/style/latency targets. |
| [`structured-outputs`](./skills/structured-outputs/SKILL.md) | Contracts | Enforcing strict JSON Schema / grammar-constrained decoding and client-side semantic validation on model responses. |
| [`tool-calling`](./skills/tool-calling/SKILL.md) | Contracts | Designing external tool RPC specs (MCP tools, JSON Schemas, permissions, idempotency, retries, error envelopes) exposed to a model. |

### Batch 2 — Data, Retrieval, Context & Governance (7 Skills)

| Slug | Category | Distinct Trigger Condition |
| :--- | :--- | :--- |
| [`data-pipelines`](./skills/data-pipelines/SKILL.md) | Data | Ingesting, layout-parsing, OCR-ing, cleaning, chunking, and enriching raw documents before indexing at batch scale. |
| [`vector-databases`](./skills/vector-databases/SKILL.md) | Data | Selecting, provisioning, indexing (HNSW/IVF/quantization), migrating, and tuning vector stores (`pgvector`, Qdrant, etc.). |
| [`rag-basics`](./skills/rag-basics/SKILL.md) | Retrieval | Standing up an initial end-to-end document Q&A / RAG pipeline (baseline embed → retrieve → ground → cite). |
| [`retrieval-engineering`](./skills/retrieval-engineering/SKILL.md) | Retrieval | Upgrading retrieval quality via hybrid lexical+dense search, RRF fusion, ACL/metadata pre-filtering, query rewriting, and reranking. |
| [`context-engineering`](./skills/context-engineering/SKILL.md) | Context | Curating, formatting, budgeting, compacting, and retrieving runtime memory/history/events inside the attention window per turn. |
| [`data-governance`](./skills/data-governance/SKILL.md) | Governance | Enforcing PII detection/redaction, retention, lineage (`OpenLineage`), policy-as-code (`OPA`/Rego), and audit logs across AI data flows. |
| [`human-in-the-loop`](./skills/human-in-the-loop/SKILL.md) | Governance | Designing async human approvals, edit/reject interrupts, escalation queues, webhook resumes, and review annotation workflows. |

### Batch 3 — Agents, Safety, Evaluation & Architecture (7 Skills)

| Slug | Category | Distinct Trigger Condition |
| :--- | :--- | :--- |
| [`ai-agents`](./skills/ai-agents/SKILL.md) | Agents | Designing a single autonomous agent loop (reasoning, tool selection, bounded iterations, stopping criteria, MCP integration). |
| [`agent-orchestration`](./skills/agent-orchestration/SKILL.md) | Agents | Coordinating durable multi-step workflows, sub-agents, cross-service handoffs (A2A), persistent state, and crash recovery. |
| [`guardrails-safety`](./skills/guardrails-safety/SKILL.md) | Safety | Adding programmable input/output rails, prompt-injection defenses, content filters, and adversarial red-teaming (`garak`/OWASP LLM01). |
| [`security`](./skills/security/SKILL.md) | Safety | Hardening auth (OAuth 2.1/DPoP/WIF), secrets, sandboxed micro-VM execution, supply-chain posture, and threat modeling (`MITRE ATLAS`). |
| [`model-evaluation`](./skills/model-evaluation/SKILL.md) | Quality | Designing offline/online eval datasets, component metrics (RAG faithfulness/recall), calibrated LLM-as-a-judge, and statistical error analysis. |
| [`cicd-for-ai`](./skills/cicd-for-ai/SKILL.md) | Quality | Wiring automated prompt/model/workflow PR gates, regression diffs, flake-tolerant repeats, and artifact/data versioning in CI/CD. |
| [`system-design`](./skills/system-design/SKILL.md) | Architecture | Architecting end-to-end scalable AI products—buy-vs-build, defensive UX, feedback flywheels, SLA/cost trade-offs, and blast radius. |

### Batch 4 — Routing, Performance, Reliability & Infrastructure (7 Skills)

| Slug | Category | Distinct Trigger Condition |
| :--- | :--- | :--- |
| [`model-routing`](./skills/model-routing/SKILL.md) | Economics | Choosing models dynamically by task difficulty, capability tier, SLA, cache warmth, and provider failover rules. |
| [`latency-optimization`](./skills/latency-optimization/SKILL.md) | Performance | Reducing TTFT (prefill) and TPOT (decode) via prefix caching, FlashAttention, speculative decoding, streaming, and parallel execution. |
| [`cost-optimization`](./skills/cost-optimization/SKILL.md) | Economics | Cutting cost per successful task using token budgets, prompt/KV caching, semantic caching, batch APIs, and smaller-model cascades. |
| [`reliability-engineering`](./skills/reliability-engineering/SKILL.md) | Resilience | Implementing bounded timeouts, exponential backoff with jitter, circuit breakers, bulkheads, fallbacks, and retry-storm protection. |
| [`observability`](./skills/observability/SKILL.md) | Operations | Instrumenting traces, spans, token/reasoning/cache metrics, and events using OpenTelemetry `gen_ai.*` or OpenInference conventions. |
| [`production-monitoring`](./skills/production-monitoring/SKILL.md) | Operations | Detecting live data/embedding drift, quality degradation, refusal spikes, PII leakage masking, and incident alerting post-deployment. |
| [`ai-infrastructure`](./skills/ai-infrastructure/SKILL.md) | Infrastructure | Deploying, autoscaling, and load-balancing self-hosted model serving on containers/Kubernetes (vLLM stack, Gateway Inference Extension, KServe, KubeRay, Triton). |

---

## Contributing New Skills
1. Copy [`templates/SKILL.template.md`](./templates/SKILL.template.md) to `skills/<new-slug>/SKILL.md`.
2. Ensure `name` matches the folder slug and `description` states both **when to trigger** and **when to defer** to existing skills.
3. Offload lengthy checklists, schemas, and rubrics into `skills/<new-slug>/references/`.
4. Include an **Executable Verification** block with concrete pass criteria and zero hardcoded local paths.

## License
Released under the [MIT License](./LICENSE).
