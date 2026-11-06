# Evidence

The evidence for this project comes in two kinds that must stay apart: what the test suite and eval harness show about the code as it stands, and what building the code revealed about the method. Anyone with Python can repeat the first; the second is a record of one maintainer's sessions, and this page presents it as a record and not as a rate.

## Tests

Every figure below comes from a run on 2026-11-06 in a fresh virtual environment (Python 3.12.10, pytest 9.2.0, pytest-cov 7.1.0) with the optional notebook packages present and `pwsh` on the path.

```text
$ pytest -q
39 passed, 1 skipped in 7.44s
```

| Test file | What it checks |
|---|---|
| `test_sort_with_invariants.py`, `test_parse_csv_safe.py`, `test_merge_intervals.py`, `test_enhanced_example.py`, `test_document_verification_gates.py` | One compiled module each: correct results, and `ContractError` on deliberately invalid input |
| `test_compiler_drift.py` | The committed `enhanced_v2_example.py` has the same abstract syntax tree as the compiler's output today |
| `test_pseudo2ps1.py`, `test_parse_csv_safe_ps1.ps1` | The expression translator, the compiled PowerShell structure, and a live `pwsh` run that must print "All cases passed." |
| `test_playground.py` | The teaching playground compiles and evaluates a spec |
| `test_teaching_notebook.py` | The tutorial notebook executes end to end without an error cell |
| `test_sanity.py` | A placeholder that asserts `1 + 1 == 2` |

The single skip is `test_enhanced_example.py` line 60, with the reason "Timeout is static in generated code, hard to test without mocking ThreadPoolExecutor". The timeout decorator is therefore the least exercised part of the generated code.

Coverage, measured with `pytest -q --cov=. --cov-report=term`, reached 88% over 652 statements, against a floor of 80% in CI. The figures by module show where the weight lies:

| Module | Statements | Coverage |
|---|---|---|
| `pseudo2py_plus_v2.py` (Python backend) | 152 | 84% |
| `pseudo2ps1.py` (PowerShell backend) | 147 | 86% |
| Compiled modules, five files | 20 to 34 each | 79% to 83% |
| Test files | | 100%, except `test_enhanced_example.py` at 88% and the notebook test, which reads 20% while its optional packages are absent and 100% once they are present |

## The eval harness

`evals/run_evals.py` imports each compiled module and runs a table of input vectors, some valid and some deliberately invalid. It counts two failure kinds separately: an *unexpected contract failure*, where a precondition or postcondition fires on valid input, and an *unexpected success*, where invalid input returns a value instead of being refused. Output from 2026-11-06:

| Specification | Vectors | Passed | Pass rate | Unexpected contract failures | Unexpected successes |
|---|---|---|---|---|---|
| `sort_with_invariants` | 5 | 5 | 1.0 | 0 | 0 |
| `parse_csv_safe` | 4 | 4 | 1.0 | 0 | 0 |
| `enhanced_v2_example` | 3 | 3 | 1.0 | 0 | 0 |
| `merge_intervals` | 6 | 6 | 1.0 | 0 | 0 |
| `document_verification_gates` | 4 | 4 | 1.0 | 0 | 0 |

The harness measures one deterministic compiled implementation per specification, so the pass rate is pass@1 with no generation variance; the file's docstring says as much, and adds that the same shape would carry over to pass@k once several independently drafted specs exist for one task.

## Eight defects found by execution

The 2026 paper reports eight defects that code review had not found. Running something exposed each one, and `docs/DEFECT_LOG.md` (entries D6, D7, D9, D12, D13) records each with its reproduction.

| # | Where | Defect | Found by | Log |
|---|---|---|---|---|
| 1 | Python compiler | `UnboundLocalError` on `CONTINUE` inside a plain `FOR EACH`, because `current_parallel_iter` was only assigned in the `PARALLEL` branch | Writing a new specification for the harness | D6 |
| 2 | Python compiler | `with_retry` retried `ContractError`, so every invalid-input vector paid about 2.2 seconds of backoff; one case took 4.414 s and dropped to 0.001 s after the fix | Timing the harness, not reading the code | D7 |
| 3 | Python compiler | `SET` accepted only bare identifiers, so `SET last[1] := ...` fell through and left the word `SET` in the generated Python | The first live guardrail run | D9 |
| 4 | Linter | `UnicodeEncodeError` on a `cp1252` console, from an arrow character in a warning | Fixing defect 3, which made the linter print for the first time | D9 |
| 5 to 7 | Legacy PowerShell prototype | Three defects, each hiding the next: `-split` used as a cmdlet, `$Input` used as a parameter name, and `-join` parsed as a parameter of `ForEach-Object`; the script had never run | Reading it to scope the second backend | D12 |
| 8 | Second backend | A negative lookahead after a greedy `\w*` let `len(` match as `le` plus `n(`, corrupting `len` into `$len` | Building the expression translator | D13 |

The log also corrects a description. Earlier documents called the legacy script a wrapper around the Python compiler, whereas it is a separate, older implementation that emits Python, has no contract support, and cannot compile any current specification.

## The guardrail run

On 2026-07-26 the guardrail was given the task "merge overlapping integer intervals" and a commercial model returned a specification on the first attempt. A person reviewed it and found it plausible, and the compiler then failed to translate one line. After the grammar fix, the reviewer checked the specification by hand against eight vectors (seven functional, one contract violation), including adjacent intervals that do not overlap and unsorted input, and approved it. The record in `guardrail/approvals.jsonl` holds the timestamp, the SHA-256 `5ff6b409...49065be7` of the specification, a lint exit code of 0, and the reviewer's note.

## Citations in the earlier paper

The 2026 paper re-verified the fourteen references of the 2025 review against Crossref, arXiv and OpenReview. Nine carried a wrong identifier, in most cases a plausible neighboring digit sequence; four were correct; one source could not be located under any title, author or identifier and was withdrawn. The finding concerns AI-assisted writing in general, and it applies to the author's own earlier work.

## Check it yourself in 5 minutes

```bash
git clone https://github.com/dboles99/pseudocode-ai-workflows.git
cd pseudocode-ai-workflows
python -m venv .venv && . .venv/bin/activate     # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
pytest -q --cov=. --cov-report=term              # expect 38 or 39 passed, 1 or 2 skipped, about 88%
python evals/run_evals.py                        # five records, pass_rate 1.0 each
python src/python/pseudo_lint.py pseudocode/merge_intervals.pseudo   # silent, exit 0
python docs/teaching/playground.py pseudocode/merge_intervals.pseudo --call "merge_intervals([[3,1]])"
python src/python/pseudo2ps1.py pseudocode/merge_intervals.pseudo    # NotImplementedError, by design
```

The last command is the one to read: a compiler that refuses a line it cannot translate is the behavior that the paper's central finding rests on.

## Known failures and gaps

- The PowerShell backend refuses three of the five specifications (`merge_intervals`, `enhanced_v2_example` and `document_verification_gates`) with a `NotImplementedError` that names the line. It emits output for the other two, and only one of those is sound: `parse_csv_safe` is the specification the backend was proved against, whereas the output for `sort_with_invariants` leaves Python text such as `all(isinstance($x, $int) for $x in $items)` and `sorted($items)` inside the checks. That file parses as PowerShell, and calling the function fails at run time with "The term 'isinstance' is not recognized". The refusal is therefore reliable for unsupported statements and not yet for unsupported expressions inside `REQUIRES` and `ENSURES` lines. Both results come from a run on 2026-11-06, and the project's own tests do not cover either.
- `src/powershell/PseudoToPy.ps1` runs after three fixes but compiles none of the current specifications.
- The guardrail did not run for this wiki, so its behavior today rests on the recorded run of 2026-07-26.
- Passing lint and compiling is not the same as being correct; the guardrail README says so, and the hand check of eight vectors is the evidence that one approved specification was.
