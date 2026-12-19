# Verifying delegated authority across agent boundaries

A problem statement and candidate requirements, by Alex Navarro (independent). Draft of 2026-12-19, published for focused technical review.

- **Paper:** [Markdown](paper/verifying-delegated-authority.md) · [PDF](paper/verifying-delegated-authority.pdf)
- **Test cases:** [22 comparison cases for the shipment example](cases/shipment-cases.json)

## The problem

An organization gives an agent limited authority for one task. The agent hands part of that task to another organization's agent. The service that finally acts has to verify what the second agent may do, enforce the limits the first organization still holds, and apply its own rules. It should be able to do this without enrolling every temporary agent or calling the original issuer at each handoff.

The paper states that problem and candidate requirements for solving it over A2A and MCP. The central requirement is agreement at a handoff: given the same grants and interpretation rules, independent verifiers derive the same effective permissions, and given the same policy, trust, time and state as well, they reach the same decision.

## Status

This is a position paper and problem statement. It is not a specification.

- Nothing in it has been implemented or measured.
- The worked example and the test cases are analytical.
- The requirements are candidates for discussion.
- Every component is prior art. The contribution is a shared interpretation of the handoff and tests for its hard cases.

The paper also says what would count against it: if a well-configured token exchange reaches the same decisions at comparable cost, the comparison rules and test cases are worth keeping and the chain machinery is not.

## What is here

| Path | Contents |
| --- | --- |
| `paper/verifying-delegated-authority.md` | The paper, with figures |
| `paper/verifying-delegated-authority.pdf` | The same paper as a PDF |
| `paper/figures/` | The two diagrams |
| `cases/shipment-cases.json` | 22 scenarios with inputs and expected state. Their conventions fill gaps for the example and are not claims about what every conforming implementation must do |

## Feedback

Open an issue. The most useful responses are:

- a verification decision on which two implementations of existing specifications would still disagree, and whether the comparison rules here close that gap
- a case in `cases/` whose expected outcome you think is wrong, or cannot derive from the information supplied
- prior work the paper has missed or misread
- results from implementing the verifier for the shipment case

## Citing

Use GitHub's "Cite this repository" button, or the details in [CITATION.cff](CITATION.cff).

## How this was written

Alex Navarro used Anthropic's Claude to help draft the paper and OpenAI Codex, a separate AI agent, to review the original and revised drafts. The second review supplied the test cases. Both reviews were AI-assisted technical critiques, with no institutional endorsement and no independent human peer review. The author takes responsibility for the paper.

## Licence

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt this work for any purpose, with credit to the author. See [LICENSE](LICENSE).

The author knows of no patent or patent application that covers this material.
