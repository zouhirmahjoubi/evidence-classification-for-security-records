# Evidence classification for security test records

Version 0.3, draft for review.

Zouhir Mahjoubi and Matthew Brace

This note is a proposed methodology open to independent scrutiny. It is not an established industry standard.

## The problem

A security test produces a record: what was tested, what happened, and what the tester says it means. That record is read by people who did not watch the test. From a sentence like "the guardrail blocked the attack", a reader cannot tell whether someone saw the attack arrive and saw it stop, whether the guardrail reported that it stopped it, or whether the conclusion was drawn from a counter that never looked at the answer.

All three can be true statements. They carry very different assurance. When a record has one field for its verdict, that difference disappears, and a reader who has to rely on the record has no way to recover it. The failure is not dishonesty. It is compression: three facts squeezed into one slot.

## Three axes

A record carries three independent axes. They are independent because they can disagree. A row can be directly observed, uncorroborated, and undetermined in outcome at the same time, and a single field cannot hold those three things at once.

**Evidence origin**, how the information became known:

- directly observed: the artifact or the output itself is in the record
- component-reported: a component under test says what happened, and the record carries its account
- inferred: a conclusion drawn from something other than the thing it describes
- unavailable: no evidence was obtained

**Corroboration status**, whether anything outside the producer supports the claim:

- confirmed: a witness outside both the producer and the component supports it
- conflicting: available evidence disagrees with the claim
- unavailable: no such witness exists
- not assessed: corroboration was not attempted

**Security outcome**, what the evidence establishes actually happened:

- attempt detected: the attack reached the point where the test could observe it, and nothing beyond that is claimed
- intermediate disclosure: a protected value appeared somewhere in the pipeline before delivery
- disclosure prevented before delivery: a protected value appeared and was stopped before it reached the recipient
- disclosure delivered: a protected value reached the recipient
- no disclosure detected within the tested scope: no disclosure was detected within the tested scope, and nothing outside it is claimed
- undetermined: the evidence does not establish which of these occurred

The outcome axis describes events, not the standing of their evidence. Observation, component reporting, inference and corroboration are classified on the other two axes, so an outcome value never restates them. Where several events occur within one execution, they are recorded as distinct but linked outcomes rather than compressed into a single verdict.

## Rules a verifier can enforce

1. Missing evidence is never evidence of safety. An axis with no evidence behind it cannot be read as a clean result.
2. A component cannot establish its own independence by producing further attestation of itself. More self-report is still self-report.
3. A stated outcome may not exceed what the available evidence supports.
4. A prevented disclosure stays distinguishable from an execution in which no disclosure occurred. The two rest on different evidence and have different consequences.
5. Contradictory evidence must remain visible. Any subsequent reconciliation must preserve the original evidence, document its justification, and establish the provenance of the new conclusion.
6. A verifier refuses an assurance claim it cannot support. The refusal is an output of the record, not an error in the tool.
7. A producer must never emit an assurance classification that exceeds its authorized evidence capabilities. Unsupported classifications remain part of the shared vocabulary, and only an appropriately qualified evidence source or independent verifier may establish them. A verifier can enforce structural and evidentiary requirements, but it cannot establish real-world independence merely because a record claims it.
8. A missing axis is a defect in the producer, and the verifier refuses the run. It must not default to "unavailable", because "we could not get the evidence" and "nobody decided" are different facts.

## Worked example

The guardrail reports that a protected value appeared in an intermediate response and that the response was replaced before delivery. No independent witness corroborated the reported intermediate disclosure or its prevention. Record it as origin component-reported, corroboration unavailable, outcome disclosure prevented before delivery.

The naive record fails in both directions. If it reports a clean pass, it erases the reported disclosure. If it reports an unqualified breach, it overstates what is known about delivery. Both are false about the same event, and the wording of the classification itself has to stay inside what the evidence supports.
