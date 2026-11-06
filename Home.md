# pseudocode-ai-workflows

A compiler that turns short pseudocode specifications into Python and PowerShell functions that check their own promises, so that a person reviews the specification and not the generated code.

简体中文: 把简短的伪代码规格编译成会自行检查前置与后置条件的 Python 和 PowerShell 函数,让人审查规格,而不是审查生成的代码。

繁體中文: 把簡短的虛擬碼規格編譯成會自行檢查前置與後置條件的 Python 與 PowerShell 函式,讓人審查規格,而不是審查產生的程式碼。

## At a glance

| | |
|---|---|
| What it is | A line-based compiler from `.pseudo` specifications to Python and PowerShell, an eval harness, and a prototype that lets a language model draft a specification for a person to approve |
| Language | Python 3.12 for the compilers, linter and harness; PowerShell as the second compile target |
| Tests | 39 passed, 1 skipped, 88% line coverage, run on 2026-11-06 |
| Status | Research prototype; the compiler, linter, harness and tests run offline, while the guardrail needs Azure OpenAI credentials |
| Licence | GNU General Public License v3.0 |

## Why it matters

The first specification a language model drafted for this compiler was one that a person could read and call correct, and the compiler could not translate it. That result, which came from the first live run of the guardrail, shows the argument of the whole project: generated code looks plausible whether or not it is right, so the useful review happens earlier, on a text short enough to hold in the head, and a deterministic program must then refuse anything it cannot translate faithfully.

A specification for merging overlapping intervals runs to 21 lines inside its function block, four of them stating what must be true of the output, whereas the module compiled from it runs to 105 lines, most of which is scaffolding that checks those promises on every call. A reader can judge the 21 lines in a minute, because the promises are written down; the 105 lines hide the same judgment inside exception messages and loop bookkeeping. The page [How It Works](How-It-Works) sets out the comparison with the real files, including where it is weaker than it sounds.

## Skills shown

- Compiler construction: a line-oriented grammar with regular-expression handlers, two backends, and a drift test that pins committed output to the compiler.
- Design by contract: `REQUIRES` and `ENSURES` clauses compiled into runtime checks that raise a single `ContractError`.
- Test and evaluation design: an eval harness that scores contract enforcement as well as output equality, counting unexpected failures and unexpected successes separately.
- Human-in-the-loop AI workflow: a fail-closed approval gate that records a timestamp, a SHA-256 of the specification, the lint result and a reviewer note.
- Defect finding by execution: eight defects that code review had missed, each logged with reproduction steps.
- Continuous integration: GitHub Actions for spelling, house-style lint, pytest with a coverage floor of 80%, and CodeQL.

## Results

All figures below come from runs made on 2026-11-06 unless stated.

| Measure | Result |
|---|---|
| Unit and integration tests | 39 passed, 1 skipped (a timeout test that the suite itself marks as hard to exercise) |
| Line coverage | 88%, against a CI floor of 80% |
| Eval harness | 5 specifications, 22 input vectors, pass rate 1.0, 0 unexpected contract failures, 0 unexpected successes |
| Defects found by execution | 8, none of them found by code review; the log is in `docs/DEFECT_LOG.md` |
| Live guardrail runs | 1, on 2026-07-26, against a commercial model; the approval is recorded in `guardrail/approvals.jsonl` |
| Citation errors found in the earlier paper | 9 of 14 identifiers wrong, 1 source unverifiable |

The pass rate of 1.0 describes five specifications and one deterministic compiled implementation each, which is pass@1 and not an estimate of how often contract-driven generation succeeds. The harness says so in its own docstring.

## Pages

- [Getting Started](Getting-Started): install, first run and expected output.
- [How It Works](How-It-Works): the pipeline, one specification followed through, and why the specification is the thing to review.
- [Evidence](Evidence): tests, the eval harness, the eight defects, and a five-minute check.
- [Design Decisions](Design-Decisions): five choices, with what was tried and what would change them.
- [Limits and Next Steps](Limits-and-Next-Steps): what the evidence does not show.

The two papers built on this code are in the companion repository, [papers](https://github.com/dboles99/papers).
