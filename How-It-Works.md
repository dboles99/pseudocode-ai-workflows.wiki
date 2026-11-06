# How It Works

The pipeline has one rule that shapes everything else: a person approves text, and a deterministic program produces code from that text. Nothing a language model writes reaches the compiler without passing the approval step, and the compiler refuses whatever it cannot translate faithfully instead of passing it along as if it had.

## The pipeline

```mermaid
flowchart LR
    T[Task description] --> D[draft_spec.py<br/>model drafts a .pseudo spec]
    H[Human author] --> S
    D --> S[pseudocode/*.pseudo]
    S --> L[pseudo_lint.py<br/>house-style checks]
    L --> R[review.py<br/>person approves or rejects]
    R -->|approve, lint clean| C[pseudo2py_plus_v2.py<br/>Python backend]
    R -->|every decision| X[(approvals.jsonl<br/>timestamp, SHA-256, note)]
    C --> M[src/python/*.py<br/>contracts compiled in]
    S --> P[pseudo2ps1.py<br/>PowerShell backend]
    P --> Q[*.ps1<br/>same contracts]
    M --> E[evals/run_evals.py<br/>pass rate and contract checks]
    M --> U[tests/ pytest, CI]
```

A person can write a specification by hand or a model can draft one; the compiler does not distinguish the two, and only the guardrail, which wraps the draft in a review step and a log, treats them differently.

## The main parts

| Part | File | What it does |
|---|---|---|
| Specifications | `pseudocode/*.pseudo` | Five worked specs: sorting with invariants, safe CSV parsing, interval merging, an enhanced example with timeout and retry, and a set of document verification gates |
| Python backend | `src/python/pseudo2py_plus_v2.py` | Turns each recognized keyword line into Python; precondition lines become `if not (...): raise ContractError(...)` at the top of the function, postconditions the same just before `return` |
| PowerShell backend | `src/python/pseudo2ps1.py` | The same structural grammar, plus a small explicit translator for expressions; anything outside that subset raises `NotImplementedError` |
| Linter | `src/python/pseudo_lint.py` | Requires `PURPOSE`, `INPUTS`, `OUTPUTS`, at least one `REQUIRES` and one `ENSURES`; flags vague words such as "maybe" and "should"; errors on a `SET` line the compiler cannot translate |
| Eval harness | `evals/run_evals.py` | Imports each compiled module and runs a table of vectors, counting correct results, correct rejections, unexpected contract failures and unexpected successes |
| Guardrail | `guardrail/` | `draft_spec.py` asks a model for a spec, `review.py` shows the spec and its contracts, and approval moves the spec into `pseudocode/`, compiles it and logs the decision |
| Teaching material | `docs/teaching/` | A tutorial, a notebook that a test executes end to end when the optional packages are present, and `playground.py` for trying a spec interactively |

The grammar is small on purpose. A function has `FUNCTION`, `SET`, `IF`/`ELSE`/`ENDIF`, `FOR EACH`/`ENDFOR`, `TRY`/`CATCH`/`ENDTRY`, `RETURN`, `RAISE` and `CONTINUE`, with `TIMEOUT`, `RETRY` and `PARALLEL FOR EACH` as optional decorations; there is no `WHILE` and no `ELIF`. Expressions are written in Python, which keeps the compiler short and is also its main portability cost, a point taken up in [Design Decisions](Design-Decisions).

## One real example: merging intervals

The specification below is `pseudocode/merge_intervals.pseudo`, which the guardrail's first live run drafted and a person approved. Its header and contracts come first, so that the reader meets the promises before the loop.

```text
REQUIRES TYPE: intervals: list
REQUIRES: intervals is not None
REQUIRES: all(isinstance(pair, list) and len(pair) == 2 for pair in intervals)
REQUIRES: all(isinstance(pair[0], int) and isinstance(pair[1], int) for pair in intervals)
REQUIRES: all(pair[0] <= pair[1] for pair in intervals)

FUNCTION MergeIntervals(intervals) -> merged
  SET sorted_intervals := sorted(intervals, key=lambda x: (x[0], x[1]))
  SET merged := []

  FOR EACH current IN sorted_intervals
    IF len(merged) == 0 THEN
      merged.append([current[0], current[1]])
    ELSE
      SET last := merged[-1]
      IF current[0] <= last[1] + 1 THEN
        SET last[1] := max(last[1], current[1])
      ELSE
        merged.append([current[0], current[1]])
      ENDIF
    ENDIF
  ENDFOR

  ENSURES: len(merged) <= len(intervals)
  ENSURES: merged == sorted(merged, key=lambda x: (x[0], x[1]))
  ENSURES: all(merged[i][1] + 1 < merged[i + 1][0] for i in range(len(merged) - 1))
  ENSURES: all(any(out[0] <= pair[0] and out[1] >= pair[1] for out in merged) for pair in intervals)
  RETURN merged
END FUNCTION
```

A reviewer reads the four `ENSURES` lines as four claims about the answer: it is no longer than the input, it is sorted, no two output intervals touch, and every input interval sits inside some output interval. The draft was accepted on its first reading, and the one thing wrong with it, the line `SET last[1] := max(last[1], current[1])`, looks like perfectly reasonable pseudocode, which is why the compiler and not the reader caught it.

The committed module then spends 18 lines (55 to 72) on the five preconditions, 12 lines (73 to 84) on the sorting and the loop, and 19 lines (86 to 104) on the four postconditions, so that 37 of the function's 52 lines are checks spelled out in full. A real call shows the result:

```text
>>> merge_intervals([[1,3],[2,6],[8,10]])
[[1, 6], [8, 10]]
>>> merge_intervals([[3,1]])
ContractError: Pre-condition failed: all(pair[0] <= pair[1] for pair in intervals)
```

## Why the specification is the thing to review

Reviewing a specification beats reviewing the code generated from it, for four reasons that the repository's files support, and one qualification that they also support.

The first reason is size. For `merge_intervals` the function block of the specification has 21 non-blank lines, and the committed module has 105 lines, of which the first 53 are the shared preamble (`ContractError`, `with_retry`, `with_timeout`) that every compiled module repeats, and the remainder is the function with its checks written out. The repository's README states the contrast as 20 lines against 150; the measured case is 21 against 105, a ratio of about five to one, and the larger figure is a round number for a typical function once its contract checks are written out in full.

The second reason is that the specification states intent where the code states mechanism. A postcondition such as "no two output intervals touch" is a sentence a person can accept or dispute; the same property in the generated module is a generator expression inside an `if not (...)` inside a `raise`, repeated again as the text of its own error message.

The third reason is determinism. The translation from specification to code is a fixed procedure, so the same specification gives the same module, and `tests/test_compiler_drift.py` compares the abstract syntax tree of the committed `enhanced_v2_example.py` with what the compiler produces now. A reviewer who approves a specification therefore approves the code that will exist, and not a draft of it.

The fourth reason is that the checks run on every call, which turns a reviewer's single act of judgment into a standing guard. A wrong answer that violates a stated postcondition raises an error at the moment the function computes it.

However, the qualification matters as much as the reasons. A contract constrains behavior without determining it, so an approved specification can still be wrong in ways its contracts do not mention, which is why `merge_intervals` was also hand-checked against eight vectors (seven functional, one contract violation) before its tests were written. The deeper limit is that the human gate cannot see the compiler's grammar: the first draft was a specification that a person could read and reasonably judge correct, and it would still have compiled to broken Python had the compiler passed the unsupported line through silently. A reviewer's attention therefore has to be budgeted for two things, the logic of the specification and the coverage of the compiler that will consume it, and no measurement of reviewer effort or accuracy has yet been made in this repository.
