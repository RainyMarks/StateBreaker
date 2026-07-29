# StateBreaker v0.2

StateBreaker is a black-box race-condition discovery tool for authorized security testing. You provide a single recording of a normal business workflow; the tool learns request dependencies and normal state changes, then runs controlled concurrency experiments. Findings, PoCs, JSON bundles, and HTML reports are emitted only when real trial evidence supports them.

One-line summary for status updates:

```text
record one normal flow -> learn dependencies and baselines automatically
-> run controlled concurrency experiments on high-risk actions
-> generate reports from real evidence
```

## One-Command Detection

The simplest default entry point is:

```bash
statebreaker run
```

It wires together project create/select, normal-flow capture or import, discovery preview, full scan, and report generation. Proxy capture is the recommended default:

```bash
statebreaker run --project my-target --proxy-capture
```

If you want to confirm each critical stage manually, use the interactive wizard:

```bash
statebreaker wizard --project my-target --proxy-capture
```

## What You Need to Do

1. Confirm the target is an authorized test environment. Do not run concurrency experiments against production or unauthorized systems.
2. Prepare test accounts, the target `base_url`, and a reset endpoint when needed so each experiment round can return to a clean state.
3. Run one-command detection; on first project creation, follow the prompts for project name and `Base URL`.
4. Provide one normal-operation trace via proxy or HAR/Postman, for example login then complete a redeem, order, claim, or debit flow once.
5. Review the discovery preview; `run` continues into automatic scanning by default. Use `wizard` if you want step-by-step confirmation.
6. After the scan finishes, inspect findings and report files.

## Language Settings

CLI help and critical prompts support lightweight bilingual output. JSON field names, artifact schemas, and machine-parseable keys inside report bundles are not translated.

```bash
# Default: English anchors + Chinese explanations
set STATEBREAKER_LANG=bilingual

# Chinese only
set STATEBREAKER_LANG=zh-CN

# English only
set STATEBREAKER_LANG=en
```

Invalid values fall back to `bilingual`. In Windows PowerShell you can set the current terminal with `$env:STATEBREAKER_LANG="zh-CN"`.

## Proxy Capture Steps

Proxy capture is the recommended default; you do not need to export a HAR by hand:

```bash
statebreaker run --project my-target --proxy-capture
```

Follow the terminal prompts:

1. The tool starts a local HTTP forward proxy, defaulting to `127.0.0.1:8088`.
2. Point the browser or client proxy at that address.
3. Perform the normal flow once on the target system. Avoid unrelated actions.
4. Return to the terminal and press Enter to stop recording; traffic is saved as a capture.
5. The program continues with discovery, scanning, and report generation. With `wizard`, you confirm before scanning.

If you already have a HAR or Postman collection, import it directly:

```bash
statebreaker run --project my-target --capture-file normal.har
```

## Safety Boundary

- Use only on authorized test environments. Concurrency experiments send real requests and may change test-account state.
- The proxy has no authentication and by default listens only on loopback. Do not expose it to untrusted networks.
- Binding the proxy to a non-loopback address requires the advanced flag `--unsafe-public-proxy`, and should be short-lived on trusted networks only.
- Proxy capture records cleartext HTTP. HTTPS CONNECT is forwarded blindly (so browsers can load CDNs) but is not decrypted or stored. To analyze HTTPS, import HAR/Postman.
- A `CONFIRMED` finding must not rest on HTTP 200 alone; it must trace to real `ExecutionTrial` evidence.
- Reports and CLI output apply presentation-layer redaction; stored evidence must not be rewritten by the reporting path.

## Report Output

After a problem is confirmed, reports are written to:

```text
.statebreaker/projects/<project>/reports/
```

Common outputs include:

- `<finding-id>.report.json`: evidence JSON bundle.
- `<finding-id>.html`: HTML report for browser viewing.
- `<finding-id>-poc.py`: executable PoC when a reproducible attack trial exists.

To regenerate or inspect a finding:

```bash
statebreaker findings list --project my-target
statebreaker report FINDING-ID --project my-target
statebreaker reproduce FINDING-ID --project my-target
```

## Advanced Mode

Use staged commands when you need precise control over a single phase:

```bash
statebreaker project init my-target
statebreaker capture import normal.har --project my-target
statebreaker capture proxy --project my-target
statebreaker capture browser --project my-target
statebreaker discover --project my-target
statebreaker scan --project my-target --auto
statebreaker findings list --project my-target
statebreaker report FINDING-ID --project my-target
statebreaker reproduce FINDING-ID --project my-target
```

Command meanings:

- `discover` analyzes the normal flow only; it does not launch concurrency attack experiments.
- `scan` runs the automatic pipeline: baseline, candidates, plans, real trials, verdicts, and findings. Reports still require `report`, or use `run`/`wizard` to generate them automatically.
- `capture proxy` starts local HTTP proxy recording alone, useful when debugging capture in isolation.
- `report` builds PoC, JSON, and HTML from a stored finding.
- `reproduce` prints the executable PoC for a finding.

## Reading Order for Newcomers

1. Start here and complete one full one-command detection run.
2. Read `docs/architecture.md` to see which modules a scan passes through.
3. Read `docs/blackbox-boundaries.md` for what StateBreaker can and cannot observe.
4. Read `docs/advanced-labs.md` for the 20 advanced local labs and the default representative scan sample.
5. Use `docs/concepts.md` when you hit terminology.
6. For classroom presentation material, read `docs/presentation-report.md`.
7. For publishability and research roadmap notes, read `docs/paper-research.md`.
8. To change code, read `docs/developer-guide.md` and find the entry point by feature type.
9. After every change, run `python check.py`; it runs ruff, mypy strict, and pytest in order.

## Inputs and Outputs

Inputs:

- One normal-flow traffic recording, such as HAR, Postman collection, or a constructed `CapturedTrace` in tests.
- `project.yaml`, including target `base_url`, allowed hosts, test accounts, reset strategy, and execution budget.
- Optional reset endpoint so each experiment round returns to a clean state.

Outputs:

- `.statebreaker/projects/<project>/graphs/`: inferred workflow graph.
- `.statebreaker/projects/<project>/baselines/`: normal behavior and learned invariants.
- `.statebreaker/projects/<project>/plans/`: automatically generated attack plans.
- `.statebreaker/projects/<project>/trials/`: real control/attack trials that were executed.
- `.statebreaker/projects/<project>/findings/`: final verdicts and evidence references.
- `.statebreaker/projects/<project>/reports/`: PoC, JSON bundle, HTML report.

## Development and Quality Gate

```bash
python check.py
```

This command must pass:

- `ruff check src tests`
- `mypy --strict`
- `pytest tests -q`

Core constraints:

- `src/statebreaker/` must stay business-agnostic; target business terms are not allowed.
- Every `CONFIRMED` finding must trace to a real `ExecutionTrial`.
- Learned invariants and baselines must retain supporting trial ids.
- Do not introduce a Web UI before the auto-discovery loop is solid.

## Directory Overview

- `src/statebreaker/models/`: strict Pydantic contracts; all artifacts are based here.
- `src/statebreaker/intelligence/`: recover variables, templates, workflow graphs, and probes from the normal flow.
- `src/statebreaker/baseline/`: learn normal behavior, state changes, and invariants.
- `src/statebreaker/discovery/` + `planning/`: generate candidates and attack plans from learned behavior.
- `src/statebreaker/execution/`: reset, sessions, request rendering, and scheduler backends.
- `src/statebreaker/oracle/`: compare control/attack trials and emit verdicts.
- `src/statebreaker/orchestration/`: wire the stages into `discover` and `scan`.
- `labs/`: vulnerable teaching targets that may use business names; those names must not appear in the core package.
- `tests/`: the primary behavioral specification of the system.
