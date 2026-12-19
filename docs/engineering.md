# Engineering

Keep tests beside the code they exercise. Keep pull requests small and focused on one observable outcome. Use specific, imperative commit subjects.

## Development workflow

The owner focuses on product decisions and the delivered experience. Use a short-lived branch and a pull request for implementation. The workflow is independent of locally installed skills.

1. **Specify.** Describe the observable outcome, affected clients, acceptance scenarios and expected results. Identify anticipated architecture changes, business rules and significant dependencies with their rationale. Resolve decisions here. Use the existing requirement or issue when it already covers the work.
2. **Implement.** Carry out approved decisions without requesting approval again. If an unforeseen architecture change is necessary, consult the owner before making it and continue independent work. For newly discovered business rules or significant dependencies within scope, proceed and document the choice, reason and impact for final review. Flag departures from the specification explicitly. These choices cannot override an explicit user instruction.
3. **Test.** Write and run automated tests for changed behavior, including regressions and boundary cases. For a reproducible defect, start with a failing regression test.
4. **Verify the running product.** Follow the [local verification procedure](#local-verification) for every affected interface. Passing automated checks alone does not complete this step.
5. **Review and deliver.** Check the diff against the specification, correct confirmed issues and repeat affected checks. In the PR and handoff, summarize the result, list every added or changed business rule and significant dependency, distinguish unplanned changes, and report automated tests separately from observed behavior and remaining gaps. Leave merge and production deployment to the owner's approval.

## Local verification

During initial setup, document reproducible startup and shutdown steps, prerequisites, isolated test data, fixture reset and any test identity or device connection needed. Keep credentials and production data out of tests, logs and screenshots.

Before changing code, record the starting state, action and expected outcome for normal use, a relevant boundary and a failure or retry. Exercise each affected interface through its real entry point with isolated data.

- For visual changes, operate the controls on a target device or viewport, revisit the result and capture screenshots.
- For service changes, send requests to the running service and independently check the resulting state. Report redacted inputs, responses and side effects.
- For hardware changes, use the physical device. Check interaction, reconnection and any affected behavior across clients.

Compare expected and actual outcomes before diagnosing discrepancies. Reproduce mismatches, fix the cause, add regression coverage where appropriate and repeat the original scenario. If hardware or another prerequisite is unavailable, run the remaining checks and identify exactly what is still unverified. Never report a simulated run as physical verification.
