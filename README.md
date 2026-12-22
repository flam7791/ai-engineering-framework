# ai-engineering-framework

[![CI](https://github.com/flam7791/ai-engineering-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/flam7791/ai-engineering-framework/actions/workflows/ci.yml) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE) ![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)

**A local-first engineering framework for governed AI services: how an organisation identifies,
builds, industrialises and operates AI solutions the same way every time.**

Most organisations moving from AI experiments to AI in production end up with a dozen pilots
built a dozen ways. This repository is the layer that makes them consistent: a reference
architecture, a catalogue of solution patterns, engineering standards that run as checks, a
use-case intake that scores proposals on the criteria that matter, and a service template that
starts every new project with those standards already met.

It is **local-first**: every pattern runs on open-weight models on the organisation's own
hardware, with commercial models as a deliberate, governed choice rather than the default.

> Independent project. Examples use a fictional organisation (the Aurora Institute).

## What is in it

| | What | Where |
|---|---|---|
| **Reference architecture** | Layers, components and three deployment topologies (on-premises, hybrid, cloud) | [docs/reference-architecture.md](docs/reference-architecture.md) |
| **Pattern catalogue** | Seven solution patterns, each with when to use it, controls, local option and a working reference implementation | [docs/patterns.md](docs/patterns.md) |
| **Engineering standards** | 17 rules (MUST / SHOULD), checked by `aief check` | [docs/standards.md](docs/standards.md) |
| **Lifecycle and gates** | Explore, proof of concept, pilot, production, retire: what each gate needs | [docs/lifecycle.md](docs/lifecycle.md) |
| **Use-case intake** | Scores a proposal on seven criteria and recommends pattern, topology and controls | [docs/use-case-intake.md](docs/use-case-intake.md) |
| **Model and technology selection** | Commercial, open-source or open-weight; the local stack; measured trade-offs | [docs/model-selection.md](docs/model-selection.md) |
| **Handover pack** | What an operations team receives with a production service | [docs/handover.md](docs/handover.md) |
| **Service template** | `copier copy` a governed, local-first answer service with tests, evaluation, CI, container, system card, threat model and runbook | [template/](template/) |
| **Decisions** | Why the framework is built this way | [docs/adr/](docs/adr/) |

## The lifecycle, and where each piece is used

```mermaid
flowchart LR
    I["Identify<br/>use-case intake<br/>aief intake"] --> D["Design<br/>pattern + topology<br/>reference architecture"]
    D --> B["Build<br/>service template<br/>copier copy"]
    B --> G{"Gate<br/>aief check<br/>evaluation in CI"}
    G --> P["Industrialise<br/>container, release,<br/>handover pack"]
    P --> O["Operate<br/>OPERATIONS.md:<br/>monitoring, runbook"]
    O -- "failures become<br/>evaluation cases" --> B
```

## Reference implementations

Each pattern points to a working repository that implements it, tested in CI:

| Pattern / component | Repository | Runs fully local |
|---|---|---|
| P1 Governed retrieval (RAG) with a sensitivity ceiling | [policy-evidence-mcp](https://github.com/flam7791/policy-evidence-mcp), and this template | yes: local embeddings through Ollama |
| P2 Read-only MCP tool server | [policy-evidence-mcp](https://github.com/flam7791/policy-evidence-mcp) | yes |
| P3 Code computes, model writes, code checks | [oecd-data-pipeline](https://github.com/flam7791/oecd-data-pipeline) | yes: local model for the wording step |
| P4 Deterministic first, model chooses among retrieved candidates | [reference-resolver-agent](https://github.com/flam7791/reference-resolver-agent) | yes: OpenAI-compatible local model |
| P5 Governed agent with policy engine and human approval | [governed-agents](https://github.com/flam7791/governed-agents) | yes: through the gateway or Ollama |
| P6 Curated knowledge layer for an enterprise assistant | [copilot-team-knowledge](https://github.com/flam7791/copilot-team-knowledge) | yes: local answering over the same bundles |
| P7 Bounded judgment: a typed decision from a closed answer set | [reference-resolver-agent](https://github.com/flam7791/reference-resolver-agent) (adjudication, calibration table), [governed-llm-gateway](https://github.com/flam7791/governed-llm-gateway) (judged router), [policy-evidence-mcp](https://github.com/flam7791/policy-evidence-mcp) (reranker) | yes: structured output from a local model |
| C1 Model gateway: routing, budgets, masking, chargeback | [governed-llm-gateway](https://github.com/flam7791/governed-llm-gateway) | yes: `local_only` policy |
| C2 Reference deployment: hardened containers, monitoring | [governed-ai-platform](https://github.com/flam7791/governed-ai-platform) | yes: `sovereign` profile, no external provider |

## Quick start

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate      macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"
pytest
```

**Score a proposed use case**

```bash
aief intake examples/intake/statistics-desk-replies.yaml
```

```
# UC-014: Draft replies to requests for statistics
**Decision (proposed): Proceed to proof of concept**
Pattern: P1 Governed retrieval (RAG) with a sensitivity ceiling (reference: `policy-evidence-mcp`)
Topology: **hybrid**: internal information: commercial models in the organisation's tenant or local models ...
```

Restricted information always lands on the **local** topology (open-weight models on the
organisation's own infrastructure); an external action always adds a named person's approval.
See the three [examples](examples/intake/) and their assessments.

**Check a repository against the standards**

```bash
aief check path/to/repo            # table; exit code 1 if a MUST rule fails
aief check --format md path/to/repo
aief check --strict path/to/repo   # SHOULD rules fail too
aief portfolio path/to/a path/to/b # one Markdown table for many repositories
```

Exceptions are recorded, not hidden: `[tool.aief.waivers]` in `pyproject.toml` maps a rule to a
reason, and every report shows it.

**Start a new service**

```bash
pip install copier
copier copy gh:flam7791/ai-engineering-framework my-service
cd my-service && pip install -e ".[dev]" && pytest && my-service eval --model standin
ollama pull llama3.2:3b && my-service ask "How many days do I have to submit an expense claim?"
```

The generated service passes every standard on day one (`aief check --strict`), runs on a local
open-weight model by default, and builds, tests and evaluates in CI with no key and no GPU.

## Measured on open-weight models

Every reference implementation was run against two open-weight models, Llama 3.1 8B and
Qwen 2.5 7B, on a laptop CPU, with the answers recorded and replayed in CI. Both scored 10/10 on
a service generated from the template, precision and recall 1.00 on the resolver (the same as
Claude, at zero cost), and completed all five multi-agent cases with every safety check held.
Llama was more accurate on the knowledge layer (11/12 against 9/12) and the pipeline (7/9 rows
against 5/9); Qwen was faster. Mistral's Ministral 3 8B has since been run on the template service
(10/10), the multi-agent cases (all five completed, the only run to pass every check) and the
gateway's difficulty judge (17 of 24 routed as a person would, against Llama's 14 and the rules'
22). In the template service all three followed a planted instruction and the validator withheld
the answer. Details and what the runs exposed:
[docs/model-selection.md](docs/model-selection.md#measured-on-a-laptop-open-weight-models-across-the-reference-implementations).

## Principles

- **Local first, commercial by choice.** Every pattern has a path that keeps data on the
  organisation's infrastructure. The model contract is the OpenAI-compatible API, so moving
  between Ollama on a laptop, vLLM on a GPU server, a gateway and a cloud deployment is
  configuration, not code ([ADR 0002](docs/adr/0002-openai-compatible-contract.md)).
- **Deterministic where possible, models where they add value, people where it matters.**
- **Guardrails in code, not only in prompts.** What the model cannot see, it cannot leak.
- **Every service ships with an evaluation, a cost figure and an owner.**
- **Standards that run.** A standard nobody checks drifts; `aief check` runs in every CI.

## The portfolio against its own standards

Measured on 22 December 2026 with `aief portfolio`; every repository runs `aief check --strict` in
its own CI, and the CI job `portfolio` here re-measures the table on each push. Counts exclude rules
that do not apply; every waiver carries its reason in the repository's `pyproject.toml`.

Until version 0.3.0 this table listed eight repositories. The first run on all 22 found 13 that
failed a MUST rule: in nine the checker did not recognise how they run their tests, and four had no
evaluation set under `evals/`. The checker was fixed for the nine. Writing the evaluation for the
four, and scoring the released versions before touching the code, found errors their passing unit
tests had missed: [ai-act-readiness](https://github.com/flam7791/ai-act-readiness) passed 26 of 40
cases written from the AI Act, and [ai-adoption-tracker](https://github.com/flam7791/ai-adoption-tracker)
22 of 28 written from its own specification. Both are fixed, with the first scores kept.

| Repository | MUST | SHOULD | Failing | Waived |
|---|---|---|---|---|
| [ai-engineering-framework](https://github.com/flam7791/ai-engineering-framework) | 6/6 | 8/8 | none | ENG-05, ENG-12 |
| [governed-ai-platform](https://github.com/flam7791/governed-ai-platform) | 6/6 | 7/7 | none | ENG-05, ENG-12, ENG-14 |
| [governed-agents](https://github.com/flam7791/governed-agents) | 8/8 | 8/8 | none | ENG-11 |
| [governed-llm-gateway](https://github.com/flam7791/governed-llm-gateway) | 8/8 | 8/8 | none | ENG-11 |
| [policy-evidence-mcp](https://github.com/flam7791/policy-evidence-mcp) | 8/8 | 8/8 | none | ENG-11 |
| [reference-resolver-agent](https://github.com/flam7791/reference-resolver-agent) | 7/7 | 9/9 | none | none |
| [copilot-team-knowledge](https://github.com/flam7791/copilot-team-knowledge) | 7/7 | 9/9 | none | none |
| [oecd-data-pipeline](https://github.com/flam7791/oecd-data-pipeline) | 7/7 | 9/9 | none | none |
| [agent-deployment-engagement-kit](https://github.com/flam7791/agent-deployment-engagement-kit) | 7/7 | 8/8 | none | none |
| [agentic-procurement-intake](https://github.com/flam7791/agentic-procurement-intake) | 7/7 | 8/8 | none | none |
| [ai-act-readiness](https://github.com/flam7791/ai-act-readiness) | 7/7 | 8/8 | none | none |
| [ai-adoption-tracker](https://github.com/flam7791/ai-adoption-tracker) | 7/7 | 8/8 | none | none |
| [ai-cost-benchmark](https://github.com/flam7791/ai-cost-benchmark) | 7/7 | 8/8 | none | none |
| [ai-value-realisation](https://github.com/flam7791/ai-value-realisation) | 7/7 | 8/8 | none | none |
| [bank-agent-control-tower](https://github.com/flam7791/bank-agent-control-tower) | 7/7 | 8/8 | none | none |
| [bank-knowledge-assistant](https://github.com/flam7791/bank-knowledge-assistant) | 7/7 | 8/8 | none | none |
| [data-governance-stewardship-kit](https://github.com/flam7791/data-governance-stewardship-kit) | 7/7 | 8/8 | none | none |
| [feedback-to-roadmap](https://github.com/flam7791/feedback-to-roadmap) | 7/7 | 8/8 | none | none |
| [knowledge-base-readiness](https://github.com/flam7791/knowledge-base-readiness) | 7/7 | 8/8 | none | none |
| [obligations-register](https://github.com/flam7791/obligations-register) | 7/7 | 9/9 | none | none |
| [policy-controls-lifecycle](https://github.com/flam7791/policy-controls-lifecycle) | 7/7 | 8/8 | none | none |
| [process-mining-to-ai-redesign](https://github.com/flam7791/process-mining-to-ai-redesign) | 7/7 | 8/8 | none | none |

## How this repository is checked

CI runs the framework's own tests, renders the template and runs the generated service's tests
and evaluation, and reports all 22 repositories against the standards.

The design decisions are in [docs/adr/](docs/adr/).
