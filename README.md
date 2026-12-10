# YYLO Benchmark

A thin, trusted-host experiment runner for comparing coding models, agent harnesses, and workflows against historical Ledger tasks or custom prompts.

```text
reviewed case -> independent attempts -> retained outputs
                                          |   |   |
                                      checks  A   B  <- add new judges any time
                                          |   |   |
                                      comparison rows
```

Benchmark runs each treatment in a clean repository copy, retains the outputs and patches, and evaluates them independently with deterministic checks, LLM judges, or human reviews. It does not pick a winner, combine judge opinions with test results, or hide automatic retries.

- **Package:** [`@yylo/benchmark`](https://www.npmjs.com/package/%40yylo%2Fbenchmark)
- **Command:** `yylo-benchmark` (or `yy benchmark` via YYLO CLI)
- **Source:** [yylo-dev/yylo-benchmark](https://github.com/yylo-dev/yylo-benchmark)

## Prerequisites

Node.js 20.10+, Git, `tar`, and a POSIX shell (macOS/Linux; Windows is unsupported). Install and authenticate the agent harness(es) you plan to benchmark separately.

```bash
npm install --global '@yylo/benchmark@latest'
yylo-benchmark --help
```

## Quick start

### 1. Prepare a case

Optionally draft a case from an existing YYLO Ledger task (read-only; excludes completion responses):

```bash
yylo-benchmark case draft --ledger-task TASK_ID > /tmp/case-draft.json
```

Create a reviewed, immutable case bundle outside your source repository:

```bash
yylo-benchmark case create \
  --source /path/to/repository \
  --base PRE_SOLUTION_COMMIT \
  --reference SOLUTION_COMMIT \
  --prompt /tmp/requirements.md \
  --exclude private-answers \
  --output /tmp/cases/my-case \
  --reviewed
```

To score against a reusable checklist, pass `--project-criteria /external/project.yaml` and/or `--criteria /external/task.yaml`. Each YAML/JSON file defines `name`, `version`, optional `assumptions`, and `criteria` (`id` + `pass_when`). The case freezes the checklist digest so later edits cannot silently alter an existing case.

### 2. Run treatments

Define each treatment (model, harness, and configuration) in a JSON file:

```json
{
  "name": "pi-model-a",
  "model": "provider/model-a",
  "harness": "yylo_pi",
  "executable": "yy",
  "args": ["--thinking", "medium"],
  "timeout_ms": 1800000,
  "configuration": {}
}
```

Run one or more treatments into a fresh output directory:

```bash
yylo-benchmark run \
  --case /tmp/cases/my-case \
  --treatment /tmp/model-a.json \
  --treatment /tmp/model-b.json \
  --attempts 1 \
  --output /tmp/experiments/comparison-1
```

Supported harnesses:
- **`yylo_pi`**: Runs YYLO Pi with `--execution-envelope`, a file-backed prompt, and an isolated session directory.
- **`workflow_runner`**: Runs a tracked YYLO Workflow Runner YAML (optionally stopping after a step with `workflow.through`).
- **`command`**: Runs any custom executable, passing the prompt on stdin and `YYLO_BENCHMARK_REQUEST_JSON` in the environment.

### 3. Evaluate retained outputs

Evaluate retained candidate workspaces independently with automated checks, LLM judges, or human assessments — without rerunning candidates:

```bash
yylo-benchmark evaluate \
  --attempt /tmp/experiments/comparison-1/1-1 \
  --evaluator /tmp/judge-a.json
```

When a checklist is present, evaluators return `{ "criteria": [{ "id", "result": "pass|fail|unknown", "evidence": [...] }] }` for every criterion. Benchmark computes equal-weight `loss = failed / total` (any `unknown` yields `loss: null` with `insufficient_evidence`). You can re-evaluate with a revised checklist later using `--criteria` / `--project-criteria` without altering earlier results.

### 4. Report and disqualify

```bash
yylo-benchmark report --root /tmp/experiments/comparison-1 --table
yylo-benchmark report --root /tmp/experiments/comparison-1
yylo-benchmark disqualify --attempt /tmp/experiments/comparison-1/1-1 \
  --reason 'Confirmed reference solution exposure'
```

## Layout and hygiene boundaries

```text
case/case.json + source/
experiment/1-1/attempt.json + result.json + patch.diff
experiment/1-1/workspace/             # preserved attempt workspace
experiment/1-1/output/                # retained result files
experiment/1-1/evaluations/<id>/      # independent assessment + copied workspace
```

- **Clean baseline:** Each attempt runs in a fresh repository containing only the reviewed pre-solution files (not a linked worktree or future Git history). `.juno_task`, `.gitmodules`, `hidden-graders`, and `reference-solutions` are excluded by default; add case-specific exclusions with `--exclude`.
- **Workspace hygiene, not a sandbox:** Benchmark clears inherited routing/Git/Pi session overrides and gives Pi a private session directory, but processes still inherit host authentication and filesystem access.
- **No hidden retries:** Attempts run sequentially in declared order; interrupted runs are reported as `interrupted_or_running` rather than silently relaunched.

## Agent skill

The canonical **benchmark-yylo** skill (checklist judging guide and reusable examples) lives in [yylo-dev/yylo-skills](https://github.com/yylo-dev/yylo-skills/tree/main/skills/benchmark-yylo) and is not shipped inside this npm package. Install it with `yy skills install`.

## Development

```bash
npm ci
npm test
npm run typecheck
npm run build
```

## License

MIT
