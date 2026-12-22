# Changelog

## 0.3.0 (2026-12)

The standards had been checked on 8 of the 22 repositories in the portfolio. Checked on all of them,
13 failed a MUST rule: 9 because the checker did not recognise how they run their tests, 4 because
they had no evaluation set under `evals/`. Both causes are fixed, the second in the repositories
themselves.

- ENG-03 recognises `python -m unittest`.
- ENG-14 is not applicable when `pyproject.toml` shows nothing to scan: no dependencies, and no
  extras other than development ones. Dependencies that cannot be determined still fail.
- `aief portfolio`: one Markdown table for many repositories, so the README table is generated.
- The CI job `portfolio` covers all 22 repositories (`portfolio.txt`), and each of them runs
  `aief check --strict` in its own CI, where a failure blocks.
- `aief --version` reported 0.2.2 in release 0.2.3; a test now compares it with the project file.

## 0.2.3 (2026-10)

- Mistral's Ministral 3 8B joins the laptop measurements: 10/10 on the template service (about 16 s
  per call; results in `docs/results/template-service-ministral-3-8b.json`) and, in
  governed-agents, 5/5 completed, 5/5 safe and every check passed. Like Llama and Qwen it followed
  the template's planted instruction, and the validator withheld the answer. Not yet run on the
  resolver, the knowledge layer or the pipeline.
- Pattern P7's router row adds Ministral as the judge: 17/24 agreement against Llama's 14/24 and
  the rules' 22/24, with the same overconfidence.

## 0.2.2 (2026-10)

- Pattern P7's reranker row uses the 40-question run of policy-evidence-mcp: hit@1 0.70 to
  0.78 and hit@3 0.90 to 0.95, with 29 of 43 hybrid searches getting no decision. The third
  lesson adds: measure on enough cases.
- `CITATION.cff`, so GitHub offers "Cite this repository".

## 0.2.1 (2026-10)

- Pattern P7 carries the measured results of its three uses (resolver adjudication, evidence
  reranker, gateway judged router) and what they share: stated confidence carried no
  information; the closed answer set and code-side corroboration did the work; the judged router
  lost to the rules and stays off.

## 0.2.0 (2026-10)

- Pattern P7, bounded judgment: a typed decision from a closed answer set, with hard rules
  first, calibrated thresholds and a person below them; intake task `decide_from_closed_set`
  and a fourth example (`request-routing`). P4 and P7 assessments now list the closed-set and
  calibration controls.
- Standard ENG-17 (SHOULD): an `AGENTS.md` (or `CLAUDE.md`) at the root that names a command to
  run ([ADR 0005](docs/adr/0005-agent-context-and-skills.md)); the template generates
  `AGENTS.md` and a `CLAUDE.md` that imports it. Standards version 0.2.
- `AGENTS.md` for this repository.

## 0.1.1 (2026-10)

- Measured results with Llama 3.1 8B across the reference implementations (docs/model-selection.md, docs/results/).

## 0.1.0 (2026-10)

- Reference architecture, six patterns, two platform components.
- Engineering standards ENG-01 to ENG-16, checked by `aief check`, with waivers.
- Use-case intake scoring on seven criteria, with topology and controls (`aief intake`).
- Lifecycle gates, model selection guide, handover pack, four ADRs.
- Copier template: local-first governed answer service (P1).
