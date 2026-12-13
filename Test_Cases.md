# Test Cases - Smart Academic Advisor

Record the actual result observed in Protégé during the live run. The expected results below are derived from the supplied ontology assertions and class axioms.

| Test ID | Input / Action | Expected result | Actual result to record | Purpose |
|---|---|---|---|---|
| TC01 | Open the original ontology and start HermiT. | Ontology is consistent; no inconsistency is reported. | Record the message shown by Protégé. | Consistency check. |
| TC02 | Run DL Query `EligibleForProgrammingII`. | `Student_Alice` and `Student_Sara` are returned. | Record the individuals returned. | Demonstrates inferred class membership. |
| TC03 | Run DL Query `Student and (hasCompletedCourse some ProgrammingI)`. | `Student_Alice` and `Student_Sara` are returned. | Record the individuals returned. | Checks the prerequisite-completion pattern. |
| TC04 | Run DL Query `Course and (hasPrerequisite some Course)`. | `Programming_II` is returned. | Record the individuals returned. | Checks the modeled prerequisite relationship. |
| TC05 | In Protégé, remove the assertion `Student_Sara hasCompletedCourse Programming_I`, then rerun HermiT and Q1. | `Student_Alice` remains inferred as eligible; `Student_Sara` is no longer inferred as eligible. | Record the individuals returned after the change. | Shows how changing an input fact changes the inference. |
| TC06 | Restore Sara's `hasCompletedCourse` assertion and rerun HermiT. | `Student_Alice` and `Student_Sara` are again inferred as eligible. | Record the individuals returned. | Confirms the baseline can be reproduced. |

## Important interpretation note

Under OWL's open-world assumption, when Sara's completion assertion is removed, the ontology does not conclude that Sara failed Programming I. It only stops inferring that she is eligible because the required supporting fact is no longer present. Do not describe this result as proof of ineligibility.
