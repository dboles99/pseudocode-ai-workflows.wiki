# Getting Started

The compiler, the linter, the eval harness and the test suite need only Python and a few packages, and nothing in them touches the network. The guardrail is the exception, because it calls a language model, so this page covers it last and keeps it apart from the rest.

## What it needs

| Need | For | Notes |
|---|---|---|
| Python 3.12 | everything | CI uses 3.12; the commands below ran on 3.12.10 |
| `pytest`, `pytest-cov`, `codespell` | tests and spelling | installed by `requirements.txt` |
| `nbformat`, `nbclient`, `ipykernel` | one notebook test | optional; without them that test skips itself |
| PowerShell 7 (`pwsh`) | one test of the PowerShell backend | optional; the test skips itself when `pwsh` is not on the path |
| Azure OpenAI credentials | `guardrail/` only | copy `.env.example` to `.env` and fill it in |

## Install

```bash
git clone https://github.com/dboles99/pseudocode-ai-workflows.git
cd pseudocode-ai-workflows
python -m venv .venv
. .venv/bin/activate            # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## First run: the tests

```bash
pytest -q
```

On 2026-11-06, with the optional notebook packages installed, the run ended with this line:

```text
39 passed, 1 skipped in 7.44s
```

Without `nbformat` and `nbclient` the same suite reports `38 passed, 2 skipped`, because the notebook test skips itself and nothing else changes. The one skip that remains with everything present is a timeout test whose own reason string reads "Timeout is static in generated code, hard to test without mocking ThreadPoolExecutor".

## Second run: lint and compile a specification

```bash
python src/python/pseudo_lint.py pseudocode/merge_intervals.pseudo
python src/python/pseudo2py_plus_v2.py pseudocode/merge_intervals.pseudo merged_out.py
```

The linter prints nothing and exits with 0 when a specification is clean; it prints `WARN` or `ERROR` lines otherwise. The compiler writes the generated module to the second path, and with no second path it prints the module to the terminal after a one-line banner.

## Third run: call the compiled function

The playground compiles a specification, executes the result, and evaluates any expression handed to `--call`. Without `--call` it opens a Python prompt with the functions in scope.

```bash
python docs/teaching/playground.py pseudocode/merge_intervals.pseudo \
  --call "merge_intervals([[1,3],[2,6],[8,10]])" \
  --call "merge_intervals([[3,1]])"
```

Expected output, taken from a real run:

```text
>>> merge_intervals([[1,3],[2,6],[8,10]])
[[1, 6], [8, 10]]
>>> merge_intervals([[3,1]])
ContractError: Pre-condition failed: all(pair[0] <= pair[1] for pair in intervals)
```

The second call does not return a wrong answer or fail somewhere deep in a loop; it is refused at the boundary, with the violated promise quoted in the message.

## Fourth run: the eval harness

```bash
python evals/run_evals.py
```

It prints a JSON list with one record per specification and exits with 0 only if every vector passed. The fields that matter are `passed`, `total`, `pass_rate`, `unexpected_contract_failures` and `unexpected_successes`; on 2026-11-06 all five records showed a pass rate of 1.0 and zero in both unexpected columns.

## The second backend

```bash
python src/python/pseudo2ps1.py pseudocode/parse_csv_safe.pseudo
```

This prints a PowerShell function with the same contract checks. Pointing it at `merge_intervals.pseudo` instead ends in a `NotImplementedError` that names the line it cannot translate (`SET last[1] := max(last[1], current[1])`), and that refusal is intended; [Design Decisions](Design-Decisions) explains why.

## The guardrail, which needs credentials

```bash
pip install -r guardrail/requirements.txt
cp .env.example .env            # then fill in the Azure OpenAI values
python guardrail/draft_spec.py "merge overlapping integer intervals" --name merge_intervals
python guardrail/review.py pseudocode/drafts/merge_intervals.pseudo
python guardrail/review.py pseudocode/drafts/merge_intervals.pseudo --approve --note "reason"
```

These commands come from `guardrail/README.md`. They did not run for this wiki, because no credentials were available; the only live run on record is the one of 2026-07-26 on the [Evidence](Evidence) page.
