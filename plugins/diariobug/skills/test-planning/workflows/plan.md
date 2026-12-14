# Plan and write the tests for a change

For a change you are about to write, or have just written and must test. Copy the checklist
into your working notes and check it off as you go; it is never part of the report:

```
Plan progress:
- [ ] 1. Test basis agreed with the user (core 1), gaps answered with examples
- [ ] 2. Entry criteria checked
- [ ] 3. Risks listed and ranked, regressions included (core 2)
- [ ] 4. Each risk placed at a level and a type (core 3)
- [ ] 5. Plan shown, with exit criteria
- [ ] 6. Tests written, highest risk first (test-first if the code is not written yet)
- [ ] 7. White-box pass on the changed branches
- [ ] 8. Exit criteria checked; residual risk left to the user (core 5)
```

**1. Test basis.** Core 1. The examples the user confirms are the first test cases: in
acceptance test-driven development the test cases "can be seen as examples of how the
software works", written by people with different perspectives before the code (§2.1.3,
§4.5.3). Examples you write after the code describe the code, not an agreement.

**2. Entry criteria** (§5.1.3: unmet, the work "will prove to be more difficult,
time-consuming, costly, and riskier"):
- The existing suite passes before you start. If it is red, report that first: its failures
  would read as failures of the change.
- The environments the plan needs exist (test database, provider sandbox, fixtures). A row
  whose environment is missing goes to "not covered"; it is not replaced by a mock that
  tests nothing.
- The plan says how each environment differs from production in configuration (filters,
  flags, permissions, data volume and kind), and checks the list against what the change
  touches. A test run where the changed piece is configured differently tests another
  system: run it with production's configuration of that piece, or its row goes to "not
  covered" with that reason.

**3–4. Risks, levels, types.** Core 2 and 3. Read the project's existing tests first for its
conventions: framework, folders, markers for integration and end-to-end tests, fixtures, how
external services are faked, how coverage is measured.

**5. The plan,** before any test, ordered by risk:

| Risk | What can break | Level | Type | Test | Expected result from |
|---|---|---|---|---|---|
| high | … | component | functional, black-box | … | issue #12, criterion 2 |
| high | … | component | functional (regression) | … | previous behavior, confirmed by the user |
| medium | … | system integration | non-functional (reliability) | … | the API's documented timeout |
| | **Not covered** | | | | **why** |

**Expected results from a reader who has not seen the code.** Whoever has read the code
tends to expect what it does. If you can start a subagent with a fresh context, give it only
the agreed test basis, the confirmed examples as the user wrote them (not your summary) and
the plan's test cases (never the code, the diff or this conversation) and ask it for each
case's expected result, citing its source.
Those answers are the expected values. Where its answer differs from yours, either the code
has a defect or the test basis has a gap: ask the user with that case as the example. Without
subagents, write each expected value down, with its source, before you read the code that
computes it.

Below the plan, the exit criteria for this change. Default: every high-risk row covered and
passing; every changed branch reached, or listed as dead code or not covered with its
reason; every question about the test basis answered.

**6. Write the tests,** highest risk first, in the project's conventions. When you also
write the code, write the tests first, in two loops:
- **Outer, at system or acceptance level (ATDD, BDD):** each confirmed example becomes an
  executable test, derived from the acceptance criteria (§4.5.3), and is run against the code
  as it is: it fails. If the project uses BDD (feature files, step definitions), write the
  examples as scenarios in its format and in the user's words, one rule per scenario. If it
  does not, write them as ordinary tests named after the behavior, with the Given/When/Then
  as their arrange/act/assert; do not add a BDD framework the project does not use.
- **Inner, at component level (TDD):** "Tests are written first, then the code is written to
  satisfy the tests, and then the tests and code are refactored" (§2.1.3). One small behavior
  per cycle: red (run it, see it fail for the reason the assertion states), green (the least
  code that passes it, then the whole suite), refactor (only with the suite green; run it
  again after). The next behavior starts a new cycle.

Keep the output of each red run for the report. If a new test passes before you write the
code for it, stop: either the behavior already exists (say so; it is a regression test now)
or the test does not check what it claims.

When the change is a bug fix, the first test is a confirmation test that reproduces the
failure against the unfixed code; regression tests around the fix follow (§2.2.3).

Per level:
- Component: isolated, stubs for what it calls; black-box cases from the test basis
  (equivalence partitions, boundaries); white-box cases for the branches the change added.
  When the `test-design` skill is available, use it to design each row's cases:
  it chooses the technique from the shape of the rule and lists the coverage items.
- Component integration: real collaborators inside the system, checking what crosses the
  interface.
- System: through the system's own entry point (API, CLI, UI), in the project's
  production-like setup.
- System integration: the provider's sandbox, a contract double or a fault-injecting fake,
  including the failures.
- Acceptance: "ideally … performed by the intended users" (§2.2.1). Turn the acceptance
  criteria into executable checks they can read and confirm; the sign-off is theirs.

**7. White-box pass.** List the decisions the change added or modified (each `if`, loop
condition, early return, exception handler, boolean expression) with both outcomes. Run the
suite with branch coverage (`coverage run --branch`, `pytest --cov-branch`, `go test
-cover`, `jest --coverage`…) and read it for the changed lines. For each outcome no test
reaches, write a test that asserts the specified behavior on that path; if the test basis
does not say what that is, ask (core 1). An outcome no test can reach is usually dead code:
propose deleting it.

**8. Exit.** Go through the exit criteria one by one. Report what each level covers, the
changed branches reached, and the "not covered" row. Anything unmet goes to the user as
residual risk (core 5).
