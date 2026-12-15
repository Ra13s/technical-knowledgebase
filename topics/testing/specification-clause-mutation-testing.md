# Mutation-test natural-language specifications before trusting generated implementations

## Use when

Requirements are the primary input to a coding agent, and you want to know whether the tests actually distinguish the behavior of individual clauses. Unlike bytecode mutation, a mutated requirement first has to influence the generator. An unchanged outcome may expose a generation problem rather than a test problem.

## Prototype: SpecMut-style clause-to-test matrix

Keep the original specification, acceptance suite, reference artifact, generator settings, and evaluator outside the implementation agent's write authority. Use a disposable workspace per generation and no production credentials. Review clause IDs and quoted spans; split compound obligations.

~~~yaml
clauses:
  - id: refund-limit
    requirement: Refund amount must not exceed the captured amount.
    mutants:
      - id: refund-limit-plus-one
        replacement: Refund amount may exceed the captured amount by one cent.
      - id: refund-limit-removed
        replacement: Refund amount has no upper bound.
~~~

This is a proposed local format, not a SpecMut API. Generate the original reference with the selected model/harness and first require its protected tests to pass. Prefer an additional independent business oracle where available. For each small local edit (negate, weaken, change a boundary, or introduce a contradictory example), regenerate from the modified specification with the same model, tools, seed/settings and base snapshot. Do not expose the original tests to the generator if evaluating pure spec-following; use the same context rules in all arms. Reject malformed or duplicate specs and non-buildable programs separately; do not score them as kills.

~~~text
for clause in reviewed_clauses:
  for mutation in bounded_mutations(clause):
    mutant = generate(mutated_spec, clean_base, fixed_config)
    if not evaluable(mutant): record_rejection(); continue
    results = trusted_runner.run(mutant, frozen_tests)
    if test_failure(results):
      M[clause, failing_test_ids] = 1  # OR across mutants
    else:
      diagnose_survivor(reference, mutant, intended_mutation)
SC = count(rows with any 1) / count(all clauses)
GR = count(columns with any 1) / count(all tests)
~~~

Keep infrastructure errors distinct from assertion failures. Store spec hash, clause/mutation ID, base and artifact SHA, model/harness versions, exact test IDs, verdict and evidence. Count clauses with no evaluable mutant separately, but retain them in SC's denominator. A killed mutant is evidence of sensitivity, not proof of correct interpretation: check whether its behavioral difference actually matches the intended fault.

### Route survivors to the right owner

| Intended edit reflected in behavior? | Behavior differs on original valid inputs? | Action |
|---|---|---|
| Yes | Yes | Test gap: add a reference-valid targeted test |
| Yes | No / uncertain | Examine redundancy or input boundaries; add boundary tests where meaningful |
| No | No | Investigate ignored or redundant requirement; try emphasis or clearer wording |
| No | Yes | Investigate unrelated generation drift, not test weakness |

Use an independent reviewer plus targeted executable probes to verify these classifications; label uncertain cases explicitly. Keep original tests frozen when measuring baseline SC/GR, then re-evaluate additions separately. Never let a model quietly rewrite the original requirement to make its mutant pass.

## Evidence and limits

Kim and Tonella (10 Dec 2026) evaluated 207 reference-valid tasks out of 266 on LiveCodeBench/HumanEval+. They report 1,930 clauses, 4,090 evaluable mutations, 1,562 kills, mean SC 39.4% and mean GR 92.0%. Their LLM judge classified only 27 of 2,528 survivors (1.1%) as reflected, non-equivalent mutations and 2,190 (86.6%) as equivalent and not reflected. These diagnoses are not independently established ground truth; their benchmark is self-contained code rather than multi-service Java applications. No universal SC threshold follows. Repeated stochastic generation is expensive, and rejecting non-buildable mutations biases the evaluated population.

## Experiment

Take 10 real service acceptance specifications (including one authorization boundary and one idempotent retry); review 3–5 clauses each and use 2–3 mutants per clause. Compare ordinary PIT/code mutants against spec mutants with equal execution budgets reported separately. Use two seeds and independent human review on 20 survivor classifications. Record clause coverage, un-evaluable counts, test gaps, generator fidelity, cost, and defects on a held-out set. Adopt as a diagnostic scheduled evaluation only if it reveals actionable gaps beyond normal mutation testing.

## Sources

- Kim and Tonella, Rethinking Mutation Testing When the Natural Language Specification Is the Program, 2026-12-10: https://arxiv.org/abs/2612.16085
- Full methods, tables II–V and validity limitations: https://arxiv.org/html/2612.16085v1

## Related

- [Protected goal-level acceptance contracts](protected-goal-acceptance-contracts.md)
- [Agent-generated test mutation gates](agent-generated-test-mutation-gates.md)
- [Repository policy compliance gates](../ai/repository-policy-compliance-gates.md)
