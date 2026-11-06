# Limits and Next Steps

The evidence in this repository supports a narrow claim: contracts written in a short, reviewable notation, compiled by a program that refuses what it cannot translate, caught eight defects that review had missed, and the method produced one approved specification that survived a hand check. It does not support a broader claim about how often the method works, and the sections below mark where the narrower claim stops.

## Limits

**Scale.** One maintainer, one working session for the work in the 2026 paper, one commercial model queried once in the live guardrail run, and five specifications in the harness. The pass rate of 1.0 describes five specifications and is not a statistically powered estimate, and the single live run shows feasibility without giving a defect-discovery rate, because one draft cannot define a rate.

**No comparison condition.** Nothing in the repository shows how many of the eight defects code review, ordinary unit tests without contracts, or another reviewer would also have found; the attribution of these defects to the contract-and-execution method is therefore suggestive, and the paper says so in those words.

**The central claim is unmeasured.** The page [How It Works](How-It-Works) argues that a short specification is easier to review than the code generated from it. The evidence is the size of the two artifacts and one recorded session, because the repository holds no measurement of reviewer time, accuracy or cognitive load. The README's figure of 20 lines against 150 is a round illustration, whereas the measured case is 21 against 105.

**The refusal is partial.** The PowerShell backend rejects unsupported statements and passes unsupported expressions through, which means that one of the two specifications it accepts yields a function that fails at run time. Three of the five cannot be compiled to PowerShell at all, although that outcome is at least the honest one.

**A narrow portable subset.** The expression subset that both backends share was defined by what `parse_csv_safe.pseudo` happened to use, and not by a survey of what a host-independent notation would need. A broader sample of specifications would probably find forms it does not cover.

**Contracts constrain; they do not determine.** An approved specification can be wrong in ways its postconditions never mention. The guardrail README records this and leaves test-writing to a person.

**Prototype boundaries.** The guardrail needs Azure OpenAI credentials and did not run for this wiki. The timeout decorator is the least tested piece of generated code, with its one test skipped. The grammar has no `WHILE` and no `ELIF`. `src/powershell/PseudoToPy.ps1` is a legacy prototype that runs but compiles none of the current specifications. `tools/DocxJsonTool/` is a small C# smoke-test application that CI builds, and it has nothing to do with the compiler.

**Formal verification is a proposal.** The 2026 paper discusses proving postconditions for the portable subset with an SMT solver. Nothing of that is implemented, so any claim of provability is a hypothesis.

## Next steps

The order below follows what would reduce the uncertainty above fastest, and none of it carries a date.

1. Validate expressions in the PowerShell backend against the portable subset, so that a refusal covers `REQUIRES` and `ENSURES` lines as it covers statements, and add a test that fails today for `sort_with_invariants.pseudo`.
2. Run the guardrail against several models and several independent tasks, and score each drafted specification in the harness, which turns the pass rate into a real pass@k.
3. Measure the central claim: give reviewers the same defect in a specification and in the generated code, and compare detection and time.
4. Wire the eval harness into CI as an enforced gate, so that a change which breaks contract satisfaction fails the build.
5. Widen the portable expression subset by surveying specification forms before attempting the SMT bridge, and prototype that bridge as a bounded spike against the simplest postconditions.
6. Define which changes require specification approval before any tool enforces the rule across the repository.
