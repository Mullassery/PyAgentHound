# PyAgentHound

Evidence-based debugging and root-cause analysis for AI agents and LLM applications — trace, analyze, replay, and explain why a run produced its result.

<!-- badges:start -->
[![PyPI Version](https://img.shields.io/pypi/v/pyagenthound?logo=pypi&logoColor=white)](https://pypi.org/project/pyagenthound/)
[![PyPI Downloads](https://img.shields.io/pypi/dm/pyagenthound?label=downloads%2Fmonth&logo=pypi&logoColor=white)](https://pypistats.org/packages/pyagenthound)
[![Python Versions](https://img.shields.io/pypi/pyversions/pyagenthound?logo=python&logoColor=white)](https://pypi.org/project/pyagenthound/)
[![License](https://img.shields.io/github/license/Mullassery/PyAgentHound)](https://github.com/Mullassery/PyAgentHound/blob/main/LICENSE)

[![CI](https://github.com/Mullassery/PyAgentHound/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyAgentHound/actions/workflows/ci.yml)

[![GitHub Stars](https://img.shields.io/github/stars/Mullassery/PyAgentHound?style=social)](https://github.com/Mullassery/PyAgentHound/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/Mullassery/PyAgentHound?style=social)](https://github.com/Mullassery/PyAgentHound/forks)
[![Last Commit](https://img.shields.io/github/last-commit/Mullassery/PyAgentHound)](https://github.com/Mullassery/PyAgentHound/commits/main)
[![Open Issues](https://img.shields.io/github/issues/Mullassery/PyAgentHound)](https://github.com/Mullassery/PyAgentHound/issues)
<!-- badges:end -->

> **Status: Phase 1–9 MVP (Pre-Alpha).** Trace capture, storage, inspection, a
> queryable execution graph, a deterministic rule engine (5 built-in rules),
> root-cause ranking, historical baseline comparison, safe replay, file-based
> evaluation/regression testing, a server-rendered web UI, and an optional
> LLM-powered explanation layer (local Ollama, evidence-grounded) work end to end
> and are tested — see [docs/internal/ROADMAP_HONEST.md](docs/internal/ROADMAP_HONEST.md) for the exact
> built-vs-not line.

> **Not to be confused with [PyVectorHound](../PyVectorHound):** PyAgentHound traces and root-causes AI *agent* failures; PyVectorHound diagnoses *RAG retrieval* failures.

## Which project do I need?

Part of the Mullassery open-source family. These tools have similar names — here is the short version of who does what:

| If you need to… | Use |
| --- | --- |
| Build a repository's dependency graph and match it against vulnerability advisories (Python, Rust, Node, containers) | [PyDeepMesh](../PyDeepMesh) |
| Understand *why* a Python dependency exists, who added it, and whether it is actually used | [PyDependencyCheck](../PyDependencyCheck) |
| Statically analyze a **dbt** project (risky tests, test blast radius, cost) | [PyDBTGuard](../PyDBTGuard) |
| Statically analyze **Apache Beam / Dataflow** pipelines (cost, hot keys, reliability) | [PyBeamGuard](../PyBeamGuard) |
| Validate **Airflow** DAGs and dbt runs | [PyAirflowTester](../PyAirflowTester) |
| Simulate cascading-failure **blast radius** across infrastructure, data pipelines, and AI systems | [PyBlastRadius](../PyBlastRadius) |
| Check the **quality of the data itself** at runtime (schema, drift, anomalies) | [StatGuardian](../StatGuardian) |
| Discover **devices, services, and vulnerabilities on a network** | [PyNetworkIntel](../PyNetworkIntel) |
| Discover and score **API security** risk (real traffic, agent/MCP, Cedar policy) | [PyAPICheck](../PyAPICheck) |
| Trace and root-cause **AI agent** failures | [PyAgentHound](../PyAgentHound) |
| Diagnose **RAG retrieval** failures | [PyVectorHound](../PyVectorHound) |
| Orchestrate **local, dependency-aware tasks** (DAG scheduler + content-addressed cache) | [PyTaskWireCheck](../PyTaskWireCheck) |

[Browse all projects →](../Mullassery-profile)

## What it is

PyAgentHound answers a specific question conventional observability does not:

> **Why did my AI application produce this result?**

not just "what happened during this request?" It captures execution evidence
across the full path (request → agent → prompt → retriever → vector DB →
tools/MCP → model → response), assembles it into a causal execution graph, and
runs deterministic analysis over that graph. Every finding distinguishes
**observed facts** from **detected anomalies** from **inferred causes** from
**recommendations**, and every conclusion carries an evidence reference — an
inference is never presented as a fact.

It is local-first: traces write straight to a local SQLite database, and an
optional local Ollama model can narrate findings. No cloud dependency.

## Features / Highlights

- **OpenTelemetry-compatible tracing model** — traces, spans with AI-specific
  `SpanType`s (`LLM`, `RETRIEVAL`, `TOOL`, `MCP`, ...), events, attributes,
  input/output, and error capture, via the `pyagenthound` Python SDK.
- **Local-first capture** — no server required; traces write to a local SQLite
  database. An optional API server (`pyagenthound serve`) + REST ingestion
  centralizes traces from multiple processes.
- **Queryable execution graph** — spans linked by parent/child structure, plus
  retrieved documents as their own nodes for basic data lineage.
- **Deterministic rule engine** — 5 built-in rules covering retrieval, tool, and
  configuration failures; each returns evidence-backed findings, with no LLM
  involved.
- **Root-cause ranking** — turns findings into `likely_cause` /
  `contributing_factor` hypotheses with a confidence score decomposed into
  visible components (evidence strength, causal proximity, temporal
  correlation, historical frequency).
- **Historical baseline comparison** — diffs a trace against the most recent
  prior successful execution of the same named workflow; never claims causality,
  only states what changed.
- **Safe replay** — clone a trace, override span attributes, and check whether a
  finding clears; a `READ_ONLY`/`WRITE`/`DESTRUCTIVE`/`UNKNOWN` safety
  classification refuses to override a non-`READ_ONLY` span without
  `--allow-unsafe`.
- **Evaluation / regression testing** — file-based JSON test cases asserting
  properties of a captured trace, CI-gateable via a non-zero exit on failure.
- **Web UI** — server-rendered (FastAPI + Jinja2, no npm/build step): requests
  list, request detail with an interactive execution graph, findings, root-cause
  hypotheses, and a replay form.
- **Optional LLM explanation** — a local Ollama model narrates existing findings
  in plain English; it never invents evidence, and any unsupported citation is a
  hard rejection.

## Who it's for / Use cases

- **Agent/LLM developers** debugging an AI-shaped failure — stale retrieval, the
  wrong tool selected, a silently changed prompt, truncated context.
- **Teams adding AI regression tests** that assert a captured trace still
  behaves (status, output content, absence of a finding, tools not called) in CI.
- **Anyone who needs a local, private, single-machine debugging loop** — the
  whole pipeline runs on your machine.
- **Practitioners who want to test a hypothesized fix** without re-invoking live
  models or tools, using replay.

## What it is not

- **Not a full observability platform.** It is early-stage, CLI/web-UI, and
  single-machine — not a replacement for a mature, widely-deployed tracing
  backend at scale.
- **Not cloud-provider supported for explanations.** The explanation layer is
  local Ollama only; cloud providers (OpenAI, Anthropic, etc.) are deliberately
  not built rather than built-and-unverified. `LLMProvider` is a small Protocol.
- **No multi-hop failure chains yet.** A chain like
  `stale_document → incorrect_context → incorrect_output` is not implemented.
- **Not a live re-runner.** Replay clones a captured trace and overrides
  attributes; it never re-invokes a real model or tool.
- **Not yet production-hardened.** Pre-Alpha: expect rough edges and evolving
  interfaces.

## Project status

**Pre-Alpha (v0.1.0).** Phases 1–9 are implemented and tested end to end. What's
still missing (cloud LLM providers for the explanation layer, multi-hop failure
chains) is documented rather than stubbed. See
[docs/internal/ROADMAP_HONEST.md](docs/internal/ROADMAP_HONEST.md) for the current built-vs-planned line and
[docs/architecture.md](docs/architecture.md) for the full design.

## What is tested

**Well**: automated tests run the real code, including failures, against the real database or service it needs. **Partly**: only some paths are tested, or a local stand-in replaces the outside service. **No**: no automated test runs it. Try anything not marked **Well** with your own setup before you rely on it.

| Area | Tested | How | Not tested |
|---|---|---|---|
| Recording runs, the graph and the five rules | **Well** | 138 tests | No known gap |
| Ranking causes, comparing with earlier runs | **Well** | Unit tests with recorded runs | Large numbers of runs |
| Replay | **Well** | Changes a recorded run and applies the rules again; unsafe steps are refused | It never runs the agent again, so it cannot show what the agent would do |
| OpenTelemetry import, Inspect AI | **Partly** | Unit tests with example files | A live collector |
| Web interface | **Partly** | Its pages, with a test client | In a browser |
| Explanations by a language model | **Partly** | A stand-in, and one test with a real Ollama model | That test fails, instead of being skipped, when Ollama runs without the model |

Last checked: 2026-12-23.

## Inspect AI evaluation interop

Turn recorded traces into Inspect AI samples and run an Inspect task:

```bash
pip install "pyagenthound[inspect]"
```

```python
from pyagenthound import traces_to_dataset

samples = traces_to_dataset(store.list_traces())  # ids/input/target/metadata
```

`trace_to_sample()` uses span inputs and the last span output as the target,
with trace id/status/tags as metadata. `evaluate_with_inspect(traces, task,
model=...)` runs Inspect's `eval()` over the converted dataset. No target is
fabricated: traces without outputs produce an empty target.

## OpenTelemetry / OpenInference ingestion

Point an existing OTLP exporter at PyAgentHound instead of rewriting your
instrumentation:

```bash
# JSON (no extra dependency)
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:8787/v1/traces \
OTEL_EXPORTER_OTLP_TRACES_PROTOCOL=http/json your-agent

# Protobuf (install the optional proto package)
pip install "pyagenthound[otlp]"
```

`POST /v1/traces` accepts OTLP/HTTP JSON and protobuf, groups spans by
`traceId`, and maps OpenInference/GenAI span kinds (`LLM`, `TOOL`,
`RETRIEVER`, `EMBEDDING`, `RERANKER`, `AGENT`) plus attributes such as
`gen_ai.request.model`, `input.value` and `output.value` into PyAgentHound's
native model. Run `pyagenthound serve` and open the dashboard as usual.

## Installation

Python 3.10+:

```bash
pip install pyagenthound
pyagenthound init
```

For development, clone and install the editable development dependencies:

```bash
git clone ../PyAgentHound
cd PyAgentHound
pip install -e ".[dev]"
```

## Quick start

```python
from pyagenthound import AgentHound, SpanType

hound = AgentHound()  # local-only, writes to ~/.pyagenthound/pyagenthound.db

with hound.trace("customer-support-request") as trace:
    with trace.span("retrieval", span_type=SpanType.RETRIEVAL) as span:
        span.set_attribute("query", "cancellation policy")
        span.set_attribute("documents", ["policy-2024", "policy-2026"])

    with trace.span("llm", span_type=SpanType.LLM) as span:
        span.set_attribute("model", "gpt-4o")
        span.set_output("You can cancel within 30 days...")
```

```bash
pyagenthound inspect <trace_id>
pyagenthound analyze <trace_id>
pyagenthound replay <trace_id> --set 'retrieval.documents=[]'   # try a fix
pyagenthound analyze <trace_id> --explain   # optional: local-LLM narrative (needs Ollama)
pyagenthound serve   # then open http://localhost:8787 for the web UI
```

## Usage

CLI commands:

| Command | Purpose |
|---|---|
| `pyagenthound init` | Initialize local storage/config. |
| `pyagenthound inspect <trace_id>` | Inspect a captured trace. |
| `pyagenthound analyze <trace_id>` | Run the rule engine; add `--explain` for the optional local-LLM narrative. |
| `pyagenthound replay <trace_id> --set '<attr>=<value>'` | Clone and override a span; refuses non-`READ_ONLY` spans unless `--allow-unsafe`. |
| `pyagenthound test <tests_dir>` | Run file-based JSON evaluation/regression cases (non-zero exit on failure). |
| `pyagenthound serve` | Start the API server and web UI (`http://localhost:8787`). |

Evaluation test case example:

```json
{
  "name": "cancellation_policy_mentions_window",
  "trace_id": "cf8f6b96514d4e1e89c946e7140b2d5b",
  "assertions": [
    {"type": "STATUS_OK", "target": null},
    {"type": "OUTPUT_CONTAINS", "target": "cancel"},
    {"type": "NO_FINDING", "target": "stale_retrieval_documents"},
    {"type": "NO_TOOL_CALLED", "target": "charge_card"}
  ]
}
```

```bash
pyagenthound test ./tests
```

## Documentation

- [docs/quickstart.md](docs/quickstart.md) — full walkthrough, including the API
  server.
- [docs/architecture.md](docs/architecture.md) — execution graph, evidence
  model, and the root-cause confidence design.
- [docs/internal/ROADMAP_HONEST.md](docs/internal/ROADMAP_HONEST.md) — what's shipped vs. planned, with the
  honest limitations spelled out.
- [CHANGELOG.md](CHANGELOG.md) — release history.
- [CONTRIBUTING.md](CONTRIBUTING.md) — contribution guidelines.
- [SECURITY.md](SECURITY.md) — how to report a vulnerability.

## Known issues and deferred work

**Blocked / failed:**
- Cloud LLM explanations, multi-hop chains. (PyPI publication and OTLP/OpenInference
  ingestion have since shipped: `pyagenthound` 0.2.0 is on PyPI.)

**Rejected / deferred:**
- Hosted observability UI; integrate with OTel/Langfuse/Phoenix.

Full shipped/blocked/rejected detail: [`docs/internal/QUEUE_STATUS.md`](docs/internal/QUEUE_STATUS.md).

## Contributing

Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Run the same
checks CI runs:

```bash
pip install -e ".[dev]"
ruff check pyagenthound tests examples
mypy pyagenthound
pytest -q
```

## Part of LLM Tooling & Intelligence

PyAgentHound is one of ten tools in the [LLM Tooling & Intelligence](https://github.com/Mullassery#llm-tooling--intelligence) family. Each tool runs on its own and owns one job. Shared contracts between them are being added; this section says plainly which connections exist today and which are planned.

| Layer | Repo | Owns |
|---|---|---|
| Core infrastructure | [PyTokenCalc](https://github.com/Mullassery/PyTokenCalc) | Token counts, the price list, usage reconciliation |
|  | [PyInferenceManager](https://github.com/Mullassery/PyInferenceManager) | Routing model calls across hosted and local providers |
|  | [OpenAnchor](https://github.com/Mullassery/OpenAnchor) | Attributing token usage and cost inside your app |
|  | [PyStreamAI](https://github.com/Mullassery/PyStreamAI) | Serving and deploying your own models |
| Context engineering | [PyContextFold](https://github.com/Mullassery/PyContextFold) | Folding content to fit a token budget, with loss labels |
|  | [PyStreamMCP](https://github.com/Mullassery/PyStreamMCP) | Query planning and source discovery for agents |
|  | [PyStreamPDF](https://github.com/Mullassery/PyStreamPDF) | Turning PDFs into token-budgeted chunks |
| RAG intelligence | [PyVectorHound](https://github.com/Mullassery/PyVectorHound) | Why retrieval is weak |
| Agent observability | **PyAgentHound** (this repo) | Why an agent run failed |
| Applied AI | [PyInterviewBot](https://github.com/Mullassery/PyInterviewBot) | Voice AI interviews on local models |

### What this repo owns

**Owns**

- Storing per-run agent traces and building the causal graph
- Failure rules, ranked root causes, baseline diffs, replay and trace-based regression tests

**Does not own** (and who does)

- Computing cost: [PyTokenCalc](https://github.com/Mullassery/PyTokenCalc); it reads `llm-usage.v1`
- Spend reports: [OpenAnchor](https://github.com/Mullassery/OpenAnchor)
- Judging retrieval quality: [PyVectorHound](https://github.com/Mullassery/PyVectorHound)
- Emitting telemetry for other tools: each tool emits its own spans
- PII detection and redaction: [PyPrivacyCore](https://github.com/Mullassery/PyPrivacyCore)

Where this repo's code still overlaps another tool's job, the owner's version is the reference and this repo will delegate to it.

### Works with today

- The OTLP ingest reads OpenTelemetry GenAI (`gen_ai.*`) and OpenInference (`llm.*`) attributes, so spans from [OpenAnchor](https://github.com/Mullassery/OpenAnchor) or any OTel-instrumented app can be loaded. The OpenAnchor hand-off has not been tested end to end.
- [PyContextFold](https://github.com/Mullassery/PyContextFold) has an optional benchmark adapter (`pycontextfold[agents]`).

### Planned family integrations

- Read `llm-usage.v1` to show cost per trace and per failing step.

### Privacy, PII and consent

- **Today PyAgentHound stores full prompts and completions in SQLite, with no redaction, no retention limit and no per-person deletion.** Do not point it at production traffic that contains personal data until this is fixed.
- Planned: store a hash and length by default and the text only by opt-in, redacting with [PyPrivacyCore](https://github.com/Mullassery/PyPrivacyCore); a retention window with a `prune` command; and a [PyDSR](https://github.com/Mullassery/PyDSR) connector that exports or erases one person's traces.
- The family's privacy plumbing is planned to use [PyConsent](https://github.com/Mullassery/PyConsent) (consent decisions), [PyPrivacyCore](https://github.com/Mullassery/PyPrivacyCore) (PII detection and redaction, records of processing, retention, DPIA screening) and [PyDSR](https://github.com/Mullassery/PyDSR) (access and erasure requests), shared with the MarTech tools.

[Browse all projects →](https://github.com/Mullassery)

## License

Apache-2.0 — see [LICENSE](LICENSE).
