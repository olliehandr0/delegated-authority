# Verifying delegated authority across agent boundaries: a problem statement and candidate requirements

2026-12-19 · Alex Navarro, independent

## Abstract

An organization gives an agent limited authority for one task. The agent hands part of that task to another organization’s agent. The service that finally acts has to verify what the second agent may do, enforce the limits the first organization still holds, and apply its own rules. It should be able to do this without enrolling every temporary agent or calling the original issuer at each handoff.

This paper states that problem and candidate requirements for solving it over A2A and MCP. The central requirement is agreement at a handoff. Given the same grants and interpretation rules, independent verifiers derive the same effective permissions. Given the same policy, trust, time and state as well, they reach the same decision. Authority travels as a chain of signed, holder-bound grants that each handoff can only narrow. The acting service decides on the actual operation, checked against the chain, its own policy and shared state.

The requirements are worked through one transaction: a shipping label bought across three organizations, with the decisions a conforming verifier must reach. After a halt of issuance the paper gives two bounds, on acceptance and on the start of execution, and states that no bound on later effects follows. It also specifies what a single use consumes and how retries and unknown outcomes are handled. Every component is prior art. The contribution is a shared interpretation of the handoff and tests for its hard cases.

The design bounds what an agent can do and records who authorized it. It does not stop an agent from taking a harmful action that satisfies every constraint. Whether delegation by the holder earns its cost over a well-configured token exchange is posed as an experiment, and the paper states what result would count against it.

## Status of this document

This is a position paper and problem statement, published as a draft for focused review. It is not a specification. Nothing in it has been implemented or measured, and the worked example is an analytical scenario. Requirements are candidates for discussion.

**Requested from standards groups:**

- Have two teams implement the verifier for the shipment case independently, and compare their decisions against the expected outcomes in the evaluation section.
- Say which verification decisions two implementations of existing specifications would still disagree about, and whether the comparison rules here close that gap.
- Say where a profile of this kind belongs, if anywhere.

**Requested from researchers:**

- Run the comparison between delegation by the holder and exchange at an authorization server, with equivalent narrow, sender-bound authority in both arms.
- Take up the questions set aside in the research agenda: intent conformance, population-level controls and covert channels.
- Identify prior work this paper has missed or misread.

**Disclosure.** The author operates a commercial multi-agent system. This paper names no commercial product as part of the design.

**Feedback.** Comments and corrections are tracked as issues in the public repository at [github.com/olliehandr0/delegated-authority](https://github.com/olliehandr0/delegated-authority), which also holds the comparison cases.

**Intellectual property.** The author knows of no patent or patent application that covers this material.

**Licence.** This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). It may be shared and adapted for any purpose, with credit to the author.

**Acknowledgments.** Alex Navarro used Anthropic’s Claude to help draft the paper and OpenAI Codex, a separate AI agent, to review the original and revised drafts on 19 December 2026. The first review proposed the shipment example and the four-condition experiment. It also helped sharpen the problem statement, correct the timing bound, and refine the rules for single use, retries and uncertain outcomes. The second review supplied the 22 comparison cases that accompany the paper. Both reviews were AI-assisted technical critiques, with no institutional endorsement and no independent human peer review. The author takes responsibility for the paper.

## Contribution

Every component of this design is prior art. The paper claims a synthesis and a set of requirements, not a new primitive.

| Component | Prior art |
| --- | --- |
| Authority carried by an unforgeable token, not derived from identity | Capabilities ([Dennis and Van Horn, 1965](https://dspace.mit.edu/handle/1721.1/149345)); the confused deputy ([Hardy, 1988](https://pdos.csail.mit.edu/6.1810/2004/readings/hardy88confused.pdf)); authorization certificates without global names ([SPKI, RFC 2693](https://www.rfc-editor.org/rfc/rfc2693)) |
| Delegation that can only narrow authority | [Macaroons (Birgisson et al., 2014)](https://research.google/pubs/macaroons-cookies-with-contextual-caveats-for-decentralized-authorization-in-the-cloud/); [Biscuit](https://www.biscuitsec.org/); [UCAN](https://github.com/ucan-wg/spec) |
| Time-limited grants that lapse unless renewed | Leases ([Gray and Cheriton, 1989](https://courses.cs.duke.edu/spring15/cps210/readings/leases-sosp89.pdf)) |
| Attenuated capability tokens for AI agents | [CAPMAS](https://arxiv.org/abs/2609.06500); [AIP](https://arxiv.org/abs/2603.24775); individual IETF drafts on [attenuating agent tokens](https://datatracker.ietf.org/doc/html/draft-niyikiza-oauth-attenuating-agent-tokens-02) and [attenuated delegation chains](https://datatracker.ietf.org/doc/draft-asor-wimse-agent-delegation-chain/) |
| Delegation anchored to a human user | [South et al., 2025](https://arxiv.org/abs/2501.09674) |
| Append-only verifiable logs | Certificate Transparency ([RFC 9162](https://www.rfc-editor.org/rfc/rfc9162)); [SCITT, RFC 9943](https://www.rfc-editor.org/rfc/rfc9943) |
| Non-linguistic messages inside a unit, text across its boundary | [LatentShield (Chen et al., 2026)](https://arxiv.org/abs/2612.12681) |
| Capability enforcement outside the model as a defense against prompt injection | [CaMeL (Debenedetti et al., 2025)](https://arxiv.org/abs/2503.18813) |

To the author’s knowledge, the following are not stated together elsewhere:

1. Comparison rules for one operation type that let two independent verifiers agree on whether a derived grant is narrower than its parent.
2. A decision rule for the acting service that combines the chain with local policy, the issuer’s limits, the signed intent record and shared state.
3. A containment bound for halting issuance, measured from actual signing, with separate bounds for acceptance, the start of execution and later effects.
4. Semantics for single use and budgets that span a root grant, its descendants and reissues, with defined behavior under concurrency, retry and unknown outcome.
5. A set of handoff test cases with expected decisions, and an experiment that separates delegation by the holder from schema rules at the boundary.

Several of these overlap individual Internet-Drafts on aggregate limits, argument-bound proofs and durable reservations. The overlap is set out under “Relationship to existing specifications”.

## Terminology

The key words MUST, MUST NOT, SHOULD and MAY are to be interpreted as described in BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in all capitals. They mark candidate requirements for discussion.

| Term | Meaning in this paper |
| --- | --- |
| Principal | A natural person or legal entity designated as accountable for a chain of authority under the applicable agreement or law |
| Grantor | The principal who authorizes a task. A grantor is never an agent |
| Issuer | A service that mints root capabilities for a grantor, for the resources that grantor controls |
| Agent | A software system, built on one or more models, that selects and takes actions for a grantor |
| Capability, or grant | A signed, unforgeable token that states what may be done, for which task, for which audience and until when |
| Holder | The agent instance that possesses a capability and the private key it is bound to |
| Audience | The gate that will perform the action. Delegation changes the holder and never the audience |
| Attenuation | Deriving a capability that permits no more than its parent |
| Resource owner | The organization whose resource is acted on. It operates the gate and applies its own policy |
| Gate | A verifier placed in front of an endpoint or action, including the point where data leaves a trust domain. It accepts or rejects a request |
| Trust domain | The agents whose capabilities come from one issuer for one grantor and that run under one operator’s control |
| Boundary | Any point where a message leaves a trust domain |
| Consequential action | An action whose effects the grantor cannot undo at a cost below a threshold set by the deployment profile, including disclosure of protected data outside the trust domain |
| Intent record, or mandate | A statement of what the grantor authorized for a task, signed by the grantor through software that is not the holder agent. An open record carries limits and is closed later by a permitted party with the final terms |
| Operation identifier | A value chosen by the requester that names one intended effect, so that a retry can be recognized |
| Receipt | Signed evidence that a grant or an accepted action was registered in an append-only log |

## Problem statement

Agent-to-agent protocols exist, and they leave the decision at a handoff largely to implementers. A2A requires servers to authenticate every request and describes authorization as implementation-specific ([A2A specification](https://a2a-protocol.org/latest/specification/)). MCP’s authorization is optional. Where used it is based on OAuth 2.1 with tokens bound to the intended server ([MCP authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)), and a server must not accept a token that was not issued for it ([MCP security best practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)). Neither defines how authority narrowed by one agent is verified by another organization’s service.

The OAuth building blocks stop short of that decision in two places. In a nested actor chain, only the current actor counts for access control, and earlier actors are informational ([RFC 8693, section 4.1](https://www.rfc-editor.org/rfc/rfc8693.html#section-4.1)). And there is no standard way to compare two sets of fine-grained permissions; comparison is left to each permission type ([RFC 9396, section 6.1](https://www.rfc-editor.org/rfc/rfc9396.html#section-6.1)). Two correct implementations can therefore disagree about whether a handoff widened authority.

The design can claim different things for each of four problems.

| Problem | What the design can credibly claim |
| --- | --- |
| Broad, long-lived credentials | Exposure shrinks if grants start narrow and every path to the resource enforces the same limits. A gap analysis of agent frameworks found little or no built-in confinement ([Dantuluri and Sundi, 2026](https://arxiv.org/abs/2609.00267)). Its baseline is a broad bearer credential, so it motivates confinement and does not show that delegation by the holder beats a narrow exchange |
| Delegation across organizations | The strongest case. A receiver can check the chain if both sides agree on what the scopes mean and which rights the issuer controls. The OpenID Foundation’s review identifies delegation among autonomous agents as an open research area ([South et al., 2025b](https://arxiv.org/abs/2510.25819)) |
| Injection over authenticated channels | A gate can contain the consequences. An induced action that satisfies every constraint may still be harmful, so the two outcomes are measured separately. An evaluation of 20 LLM agents found widespread vulnerability to instructions hidden in tool metadata ([MCPTox](https://arxiv.org/abs/2508.14925)) |
| Collective harm | A shared budget can cap total spending under one grantor. Harm coordinated across unrelated grantors remains open ([Hammond et al., 2025](https://arxiv.org/abs/2502.14143)) |

**The risk of choosing among grants.** An agent reading outside content chooses the next tool, recipient and arguments, and may hold grants for several tasks. An authentic request can then draw on the wrong task’s permissions.

**The proposed rule.** The runtime binds each task to its grant before the agent reads content for that task, and the agent cannot choose among grants afterward. This is a rule for the runtime, outside what a gate can verify.

**A hypothetical case where exchange is awkward.** A purchasing agent finds a broker at run time. The broker has no relationship with the buyer’s authorization server. With token exchange, the agent calls its authorization server at every handoff. Whether that server must enroll the broker in advance is a deployment assumption: Token Exchange leaves client authentication to the authorization server ([RFC 8693, section 2.1](https://www.rfc-editor.org/rfc/rfc8693.html#section-2.1)). A fair comparison gives both arrangements equivalent trust in the broker’s key and reports onboarding cost separately. With delegation by the holder, the agent narrows a grant locally and the carrier verifies the chain. This is a scenario and not a reported incident. The absence of a built-in feature does not establish demand for a standard, which is why the comparison is posed as an experiment.

An agent’s configuration (model, prompt, tools, harness and deployer) can also change between invocations. A credential issued to one configuration says little about the next. This affects identity-based and capability-based designs alike.

## Worked example: one shipment, three organizations

A buyer authorizes one shipping label for order 731 on carrier account C17. The destination is address record D4, revision 7. The all-in price, including fees, must not exceed USD 30.00. The buyer’s purchasing agent asks a broker to buy the label, and the broker obtains a quote of USD 24.00. The example is analytical. Nothing was implemented.

**Fixed inputs.** The operation (buy one shipping label), the order, the account, the authorization reference and the currency are fixed for the whole chain. Amounts are integer cents, and a ceiling is inclusive. Two implementations have to share these conventions before their decisions can be compared.

![One purchase crosses three organizations and is decided at the carrier gate](figures/shipment-sequence.png)

*Figure 1. Shipment example: four roles, seven steps.*

The issuer and the purchasing agent are one trust domain. The broker and the carrier are separate organizations, and the carrier’s gate makes the decision. Step 4 is internal to the carrier.

| Step | What the parties must agree on |
| --- | --- |
| 1. Set authority | The buyer signs an open mandate for one label, which lets the designated holder select a qualifying quote. The carrier recognizes the buyer’s issuer for account C17 and for label purchases only. The issuer binds the task, one use, the destination revision, the USD 30.00 ceiling and a deadline to the purchasing agent’s key, with the carrier as audience |
| 2. Delegate over A2A | The purchasing agent authenticates to the broker’s service separately. It verifies the broker’s key and binds a child grant to it, lowering the ceiling to USD 25.00 and forbidding further delegation. The carrier stays the audience |
| 3. Close the mandate and call the carrier over MCP | The broker signs the final terms, USD 24.00 for order 731, bound to the original mandate, the carrier, the address revision and this operation. It presents the chain, the unchanged mandate, the closing terms, and a proof that names the exact grant it uses |
| 4. Decide and reserve | The carrier checks its own account policy, the chain, the mandate, the broker’s authority to close it, the exact operation and the remaining use. Closure takes effect when the carrier accepts the first valid request. The carrier then reserves the use and the amount in one atomic step |
| 5 to 7. Record and respond | The carrier issues at most one label and records the outcome. The broker receives a confirmation without the address. The printable label, which carries the address, goes to the buyer |

**Holder and audience are different roles.** The broker is the new holder. The carrier remains the audience. A grant addressed to the broker’s own service cannot become a carrier grant by narrowing. If the buyer later picks a different carrier, that needs fresh authorization for the new audience, or an exchange the new carrier accepts.

**The carrier makes the final decision.** Trust in the buyer’s issuer covers account C17 and nothing else. It says nothing about another customer’s account. The carrier checks the actual operation against its own policy, the issuer’s limits, every grant in the chain, the mandate and current state (R17).

**The broker closes the mandate.** The buyer’s mandate lets the designated holder choose a qualifying quote. The broker signs the final terms, and that signature closes the mandate. The carrier verifies the broker’s authority to close it before reserving the use (R13). The alternative, in which the buyer signs the final terms itself, costs a round trip to the buyer for every purchase and is not used here.

**Disclosure is checked in both directions.** The buyer gives the broker an order reference and lets the carrier look up D4. The carrier’s response releases data too. A label that carries the address would disclose D4 to the broker, so R15 applies to the response: the broker gets a confirmation, and the buyer retrieves the label.

**What a conforming verifier decides**

| Request | Decision |
| --- | --- |
| USD 24.00 at D4 revision 7, from a broker with no persistent agent identifier | Allow once. One label is recorded, and the broker receives a confirmation without the address |
| USD 25.00 under the USD 25.00 child grant | Allow. The ceiling is inclusive |
| USD 25.01 under that grant | Deny, although it fits the USD 30.00 root |
| USD 23.00 through a three-hop chain with ceilings 30 → 28 → 25 → 24 | Allow once. Each grant narrows its predecessor |
| USD 23.00 through ceilings 30 → 25 → 27 → 24 | Deny before reserving. The third grant exceeds the second. Every ceiling covers the price, yet the chain violates R10 |
| A different account, destination or task | Deny, even with valid proof of possession |
| D4 in the signed request, changed to D5 in transit | Deny. The proof no longer covers the arguments |
| A proof that names a different grant held under the same key | Deny |
| Final terms signed by the broker when only the buyer may close the mandate | Deny |
| USD 24.00 within the grant, where the carrier’s own rule caps the purchase at USD 23.00 | Deny. Local policy narrows what the chain grants |
| The reply is lost and the broker retries | The recorded outcome is returned. No second label is bought |
| The broker asks for the printable label | Deny. The buyer retrieves it |

The two three-hop cases are the ones that test the handoff. A verifier that looked only at the final grant would allow both, which is wrong for the second. The USD 25.01 case cannot tell such a verifier from a correct one.

A companion file of 22 cases, prepared in review, gives inputs and expected state for these and for the timing and recovery cases in later sections. Its conventions fill gaps for the example. They are not claims about what every conforming implementation must do.

## Threat model and security goals

**Security goals.**

- *Authorization integrity:* a gate accepts a request only if a valid chain authorizes it.
- *Bounded damage:* compromise of one holder is limited by scope, budget and lifetime.
- *Attribution:* every accepted consequential action can be traced to a grantor.
- *Containment latency:* a grantor can end its agents' access to enforcing gates within a stated bound.
- *Confidentiality:* registering an action does not reveal its contents to third parties.

**Assumed adversary.** The adversary controls the network, controls any content an agent reads, and can compromise any single component. Each guarantee holds only while the components it depends on are honest, as the second table lists.

| Adversary | What the design does | What remains |
| --- | --- | --- |
| Outside party injecting instructions into content | Limits the injected agent to its capability's scope, budget and lifetime; consequential actions need a capability bound to a grantor-signed intent record | Any misuse that is in scope and consistent with the intent record |
| Compromised or injected agent holding a valid capability | Same limits. A stolen token alone is useless without the holder’s key. An injected agent can still ask its runtime to sign a harmful but permitted action, and a compromised runtime can use any key it controls | In-scope misuse, including disclosure through permitted channels |
| Malicious counterpart agent | Audience restriction, replay cache and holder binding stop reuse of tokens it receives | Injection through message content |
| Colluding agents | Shared budgets stop overspending by sibling tokens | Covert coordination, including messages hidden in readable text |
| Compromised issuer or renewal authority | Receipts make its grants visible to auditors; verifiers can distrust it | All authority it can mint until it is distrusted |
| Malicious grantor | Attribution through the chain and receipts | Everything else. A malicious grantor keeps renewing |
| Many grantors controlled by one party | None within this design | Evasion of per-grantor limits |
| Compromised or injected monitor | A monitor can deny or escalate but cannot widen authority | Wrongly approved actions; denial of service by false denial |
| Malicious log operator | Published, witnessed log roots expose a split view | Withholding of entries not yet witnessed. Receipts prove inclusion, not that everything was logged |
| Denial of service on the issuer, budget state or log | Verifiers fail closed | Loss of availability for legitimate agents |

Two cases have no defense in this design. A compromised gate can accept anything for the resources it guards, and receipts record only what it chose to register. Compromised signing software on the grantor's side can forge intent records.

| Property | Holds only while these are honest |
| --- | --- |
| Authorization integrity | The issuer, the gate and the gate’s clock |
| Spending and use limits | The shared budget store. A dishonest store breaks the limit while every signature still verifies |
| Intent binding | The grantor’s signing software, and whoever closes an open record |
| Containment bound | Every issuer replica, and the clocks of issuer and gate |
| Audit | Whoever retains the records and salts and, where a log is used, the log and its witnesses |
| Configuration hash | Nothing, without attestation. It records a claim made at issuance |

**Out of scope.** Model alignment; agents acting through endpoints that do not enforce these requirements; populations of agents on self-hosted models that use no issuer; and covert channels inside one trust domain.

## Why verify the chain and not the caller

### The claim

A verifier should be able to validate a delegation and approve an otherwise permitted request from the presented chain and an authenticated holder key, together with its own policy, its choice of trusted issuers and shared state. It should not need a persistent identifier for the agent instance. Local policy can narrow what the chain grants and cannot widen it.

The claim is narrow. Identity remains necessary for principals, who must be accountable, and for issuers, whom verifiers must choose to trust. Each capability is also bound to a holder key, which is an identifier for as long as the capability lives. A service may still refuse a caller for its own reasons, such as repeated abuse. How a service recognizes repeat abuse without a persistent agent identifier is unresolved.

### Reasons for the claim

- **The confused deputy.** A program that holds authority from several sources can be tricked into using the wrong one. Carrying the authority with the request, instead of deriving it from who is asking, avoids this ([Hardy, 1988](https://pdos.csail.mit.edu/6.1810/2004/readings/hardy88confused.pdf)). An agent acting for several grantors is such a program.
- **No shared namespace across organizations.** Authorization certificates that grant permissions directly to keys, without global names, were specified for this reason in 1999 ([RFC 2693](https://www.rfc-editor.org/rfc/rfc2693)).
- **Changing configuration.** An identifier that outlives a change of model, prompt or tools no longer describes the configuration that acts, unless it is paired with attestation.

### The identity-first position

The opposing position is strong and is the direction of much current work.

- Accountability, reputation, rate limiting and abuse response need stable identifiers. Per-instance identifiers for AI systems have been proposed to find responsible parties and to clarify who can shut a system down ([Chan et al., 2024b](https://arxiv.org/abs/2406.12137)).
- Identity-based designs can attest an agent's current state at interaction time, which answers the changing-configuration objection directly ([AgentDID](https://arxiv.org/abs/2604.25189)).
- Standards work in this direction is already close to capabilities in practice. The IETF WIMSE working group's document on AI agents composes workload identity with OAuth ([draft-ietf-wimse-aims](https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/)), and its predecessor treated agents as workloads with short-lived credentials and OAuth delegation ([draft-klrc-aiagent-auth](https://www.ietf.org/archive/id/draft-klrc-aiagent-auth-00.txt)). Transaction Tokens carry short-lived authorization context through a call chain ([draft-ietf-oauth-transaction-tokens](https://datatracker.ietf.org/doc/draft-ietf-oauth-transaction-tokens/)).
- Capability-token designs for agents carry identifiers without requiring persistent ones. One draft defines ephemeral grants for sub-agents, whose identifier is derived from a fresh key, alongside DNS-based identifiers for long-lived agents ([draft-prakash-aip, section 10.3](https://datatracker.ietf.org/doc/html/draft-prakash-aip-02#section-10.3); [AIP](https://arxiv.org/abs/2603.24775)).

### Where the two approaches converge and differ

| Question | Identity-first designs | This paper |
| --- | --- | --- |
| What a gate evaluates | A token from a trusted authorization server stating the caller and its granted scope, plus local policy | The actual operation, against the presented chain, local policy and shared state (R17) |
| Token lifetime | Short | Short |
| Delegation | Usually an exchange at an authorization server | Narrowing by the holder, verifiable from the chain |
| Cross-organization trust | Federation of identity providers | Trust in issuers, which is also a federation problem |
| Stopping an agent | Disable the identity | Halt issuance and renewal |
| Configuration change | Attest current state | Bind an asserted, optionally attested, configuration hash |

On lifetime and cross-organization trust the two converge. The differences are in what the gate evaluates and in how delegation is verified. Whether those differences change security outcomes is an empirical question, posed as hypothesis H2.

### The strongest objection

A capability held by an agent that reads untrusted input is ambient authority within its scope. The agent chooses which of its capabilities to use, and that choice can be steered by injected content. Capabilities solve the confused deputy only when the requester supplies the authority together with the designation; an agent that holds a set and picks from it has reintroduced the problem.

The consequence is that the authority layer limits damage and provides attribution. It does not prevent misuse inside scope. Three measures narrow the gap, and none closes it:

1. **Issuance per action, as one option.** A capability for a consequential action is minted for that action by an issuer, from an intent record the grantor signed. The agent that reads untrusted content does not hold standing authority for it.
2. **Separating control flow from data flow.** A trusted component derives the plan from the grantor's request, and untrusted content cannot alter it. CaMeL demonstrates this with capability-enforced policies, solving 77% of AgentDojo tasks with provable security against 84% for an undefended system ([Debenedetti et al., 2025](https://arxiv.org/abs/2503.18813)). The gap is a utility cost.
3. **Treating disclosure as consequential.** Sending data outside the trust domain is irreversible and is gated like a payment.

## Requirements for the authority layer

These are candidate requirements. T caps the time from the moment a capability is signed to its expiry. S bounds the combined clock error of issuer and gate. W bounds the time from acceptance of a request to the start of its execution. All three are set by a deployment profile.

**Chain and principal**

- **R1.** A capability MUST be verifiable as a chain of delegations that ends at an issuer acting for a grantor. The grantor is identified to the issuer and MAY be pseudonymous to counterparties. A profile MUST define the evidence that an issuer acts for a grantor.
- **R2.** A conforming verifier MUST be able to validate a delegation and approve an otherwise permitted request using an authenticated holder key, without a persistent identifier for the agent instance. Local resource policy MAY narrow delegated authority and MUST NOT widen it.
- **R3.** Verifiers MUST accept capabilities only from issuers they have chosen to trust, and only for the resources each issuer may authorize. A profile MUST define how issuer keys are discovered, rotated and distrusted. No global root is assumed, and a grantor MUST be able to operate its own issuer. Whether counterparties trust a self-operated issuer remains their decision.

**Holder and message**

- **R4.** A capability MUST be bound to a holder key, and each presentation MUST carry a fresh proof of possession. The proof MUST name the exact capability it uses, the intended gate, and the fields that decide the action: the operation, the target resource, the arguments, the amount and currency, and an operation identifier. A holder may use one key for several grants, so the key alone does not say which grant applies. DPoP proves possession and ties the proof to the access token, but covers only the HTTP method and target URI and not the message body ([RFC 9449, section 11.7](https://www.rfc-editor.org/rfc/rfc9449.html#section-11.7)), so it is not sufficient alone. Two options are an HTTP message signature over the content digest ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421.html)) and a typed action signed by the holder. A profile MUST define one interpretation of defaults, units and versions. The holder key SHOULD be held by the agent’s runtime, outside the model’s context and the reach of its tools.
- **R5.** A capability MUST name its audience and carry a unique identifier. Each proof of possession MUST carry its own unique identifier, and a gate MUST reject a repeated proof identifier until the capability expires.
- **R6.** A capability SHOULD carry a hash of the holder’s configuration (model, system prompt, tool manifest) as asserted at issuance. Without remote attestation the hash records a claim and cannot detect a silent change. Where attestation is available, the issuer SHOULD require it before binding the hash.

**Lifetime**

- **R7.** An issuer MUST set a capability’s expiry no later than T after the moment it signs, including for a capability whose validity starts later, and MUST NOT sign with a future issue time. A gate MUST reject a capability whose expiry is more than T after its issue time, whose issue time is more than S in the future, whose validity has not yet started, or whose expiry has passed. Validity includes the start time and excludes the expiry time, and every link in the chain MUST be valid when the request is admitted. A gate MUST reject when it cannot complete verification, and MUST NOT begin an accepted action later than W after accepting it.
- **R8.** Fresh authority, meaning the issuance and renewal of root capabilities, MUST be decided by an authority separate from the holder, and the grantor MUST be able to halt it. A holder that restricts a capability it already holds (R10) creates no fresh authority.
- **R9.** Gates MUST treat expiry as revoking a capability. Gates in front of high-value actions SHOULD also check capability status with the issuer.

**Delegation**

- **R10.** A holder MAY delegate only by attenuation. A derived capability MUST keep its parent’s audience, account, task, currency, intent record and pinned resource versions. It MAY lower a ceiling, reduce the number of uses and bring the deadline forward, and it MUST reduce the remaining delegation depth. It MUST NOT expire later than its parent or become valid earlier, and it MUST identify its exact parent by hash. It MUST be signed with the key bound to its parent and MUST be bound to the new holder’s key. A gate MUST verify the signature, binding and attenuation of every link, and MUST reject a chain that contains a constraint it does not understand. A profile MUST define this comparison for each operation type.
- **R11.** Spending limits, rate limits and use counts MUST be held in state shared by every gate that accepts the authorization, or MUST be split into disjoint allocations registered in that state before use. The state covers the root capability, its descendants and any reissue for the same task. Checking and reserving MUST be one atomic decision. Delegation MUST NOT duplicate a budget or a use.

**Issuance and intent**

- **R12.** The scope of a root capability MUST be set by issuer policy on the grantor’s authorization, not by the agent that will hold it. The scope of a derived capability is set by the delegating holder within R10.
- **R13.** A capability for a consequential action MUST carry a hash of an intent record and SHOULD be limited to one use. Before such an action, a gate MUST establish three things, by its own checks or from the attestation of a verifier it trusts:
  - *Mandate.* The grantor signed a valid intent record for this task. If the record was open, a party permitted to close it supplied the final terms within its limits. The original record stays unchanged and the closing evidence travels beside it. A profile MUST state who may close a record and when closure takes effect.
  - *Presentation.* The holder’s proof covers this action’s fields (R4), and those fields fall within the record.
  - *Execution.* The executor uses the values that were validated, and rechecks any pinned version that could have changed before it acts.

**Boundaries and gates**

- **R14.** Fields that affect authority, execution or the release of data MUST conform to a schema and version that the verifier accepts. A gate MUST reject ambiguous or unknown values in those fields. Other content, such as a document, a free-text explanation or an attachment, is untrusted. It MUST NOT supply a recipient, task or permission without a fresh policy check.
- **R15.** Consequential actions MUST pass a gate. Disclosure outside the trust domain of data that the grantor’s policy classifies as protected is a consequential action, and is gated where the data leaves. This applies to a gate’s responses as well as to requests. Which actions count as consequential is set by issuer or gate policy.

**Records**

- **R16.** A gate MUST keep a durable record of each acceptance and of each outcome. A deployment that needs independent audit SHOULD also register commitments to grants and accepted consequential actions in an append-only verifiable log with independent witnesses. A profile that requires registration MUST state who verifies it for derived capabilities, who retains the record and salt needed for audit, and whether a derived capability needs a receipt before use.

**Decision and outcome**

- **R17.** A gate MUST decide on the actual operation. It MUST check that operation against its own local policy, the resources the issuer may authorize, every capability in the chain, the applicable intent record, and current state for budgets, uses and replay. A valid chain alone is not sufficient.
- **R18.** A request for a consequential action MUST carry an operation identifier. The identifier is scoped to the gate, the account and an authorization reference that stays the same across reissues. A gate MUST decide in this order:
  1. *Authenticate.* Validate the caller, the freshness of the proof and the caller’s permission for this operation. An operation identifier confers no permission to read a result.
  2. *Find an earlier operation.* If one exists under that identifier and its normalized terms differ, reject. If the terms match, return the recorded outcome or status that the caller is permitted to see, without consuming a use.
  3. *Admit new work.* Only new work needs unused capacity. Claim the identifier, reserve the amount and the use, and record acceptance in one atomic step, so that replicas authorize one execution.
  4. *Resolve uncertainty.* Distinguish work still in progress from a request that may already have taken effect, and keep the latter reserved. A timeout alone MUST NOT release a use. A profile MUST state what evidence confirms success or proves no effect.

  After a capability expires, looking up a result needs separate, current permission. A record of acceptance MUST NOT be treated as evidence of fulfillment.

**Verification is deterministic but not self-verifying.** The gate checks in R3 to R5, R7, R9 to R11, R13, R14, R17 and R18 need signature checks, evaluation of a decidable policy language, schema validation, and shared state for replay, budgets, uses and status. No model judgment is involved. The components still need key management, conformance testing and audit, like any policy enforcement point.

**Non-goals.** This paper does not define a new transport, choose a token format, address model alignment, or settle legal liability. Judging whether an action matches what the grantor meant, controls over whole populations of agents, and covert channels are treated as research questions, outside the requirements.

## Architecture sketch

The design has a deterministic authority layer, which is the candidate for standardization, and an intent-conformance review above it, which is not.

![Every request passes the gate; review of intent is an optional veto](figures/request-path.png)

*Figure 2. Request path: gate to executor, with an optional review branch.*

Every request to act passes a gate, which decides under R17. The gate validates the mandate under R13, reserves under R11 and dispatches to the executor. Review of intent is an optional branch that can pause or veto. It is drawn dashed because no reliable method for it exists, and the absence of a veto does not establish what the grantor meant. If a person pauses the workflow, the gate revalidates the deadline, the state and the pinned values before execution resumes. Where the shared budget is held is a deployment choice: the issuer, a ledger at the resource owner, or an allocation the gate enforces locally.

The sketch adds no transport. Capabilities travel with A2A and MCP messages, and gates sit where those protocols already place authentication.

## What a halt stops

A grantor ends its agents’ access by halting fresh authority for a root capability (R8). The mechanism is the lease: a time-limited grant that lapses unless renewed, so that a failure costs availability and not safety ([Gray and Cheriton, 1989](https://courses.cs.duke.edu/spring15/cps210/readings/leases-sosp89.pdf)).

Let H be the time at which every issuer replica has stopped issuing and renewing under the affected root.

| Event | Latest time |
| --- | --- |
| A gate accepts a new request under the halted root | H + T + S |
| Execution of an accepted request starts | H + T + S + W |
| Execution completes, or a later external effect occurs | No bound follows without further enforcement at that point |

If timing starts from the grantor’s stop request instead, add a bound for that request to reach every issuer replica. W also applies to each request on its own: a request accepted at second 290, with W of five seconds, must start by second 295 even where the population bound is later.

**Why T is measured from signing.** Suppose an issuer signs, at 11:59, a grant valid from 13:00 to 13:05, and issuance halts at 12:00. If lifetime were measured across the validity window, that grant is five minutes long and still usable at 13:01, which is 61 minutes after the halt. R7 closes this by bounding expiry from the moment of signing and forbidding a future issue time. Every derived capability inherits its root’s deadline (R10).

The property is narrower than a shutdown.

- **The agent keeps running.** Only gates that enforce these requirements reject it. Any credential outside the scheme, such as a database password, a model API key or a browser session, still works.
- **Late effects are not bounded.** Analysis of long-running agents finds that revoking one credential leaves open derived credentials, cached authorization decisions, accepted work and effects the token did not mediate ([Zhu and Wang, 2026](https://arxiv.org/abs/2609.21284)). A grantor who needs to prevent a late effect has the gate recheck at each irreversible step.
- **Lifetime does not bound damage.** The number of operations an agent completes before expiry grows with its speed ([Parakhin, 2026](https://arxiv.org/abs/2603.09875)). Budgets and use counts (R11) bound damage. Lifetime alone does not.
- **A malicious grantor keeps issuing.** A halt helps only when the grantor or issuer wants the agents stopped.
- **The issuer becomes a target.** An outage or denial-of-service attack on the issuer stops new and renewed grants. Grants already issued stay usable until they expire. Gates still have to fail closed, so issuers need redundancy.

A deployment should keep an inventory showing that its agents hold no credential that bypasses a gate.

## Single use and failure

Two requests can each fit a ceiling and together exceed what was approved. Take a fresh case in which the mandate lets either holder submit a qualifying quote, and the purchasing agent and the broker each submit a different USD 12.00 request. Both fit their ceilings, and a perfect USD 30 spending limit passes both. The grantor approved one label.

R11 therefore counts uses the way it counts money. One count covers the whole authorization: the root capability, its descendants and any reissue for the same purchase. The alternative is to forbid delegation of a single-use grant and issue the final one when the intent record is closed. When both requests are valid, capacity is available and the service is healthy, exactly one is admitted, and either may win. Under failure, at most one takes effect.

Two individual Internet-Drafts address the same ground. One observes that limits checked only against a parent let sibling delegations add up beyond it, and that an aggregate limit needs either a shared ledger debited atomically or disjoint allocations from a single allocator ([draft-asor-wimse-agent-delegation-chain, section 9.4](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-04#section-9.4)). The other specifies reserving budget before an external effect, charging unknown outcomes as indeterminate and reconciling reservations after a crash. Its reference design keys an operation to an individual capability, where R18 uses a wider scope so that a result can be recovered after a reissue ([draft-schrock-ep-bounded-capability-receipts, section 10](https://datatracker.ietf.org/doc/html/draft-schrock-ep-bounded-capability-receipts-06#section-10)).

| Situation | Required behavior (R11, R18) |
| --- | --- |
| Two gate replicas receive valid requests at once | The shared count and amount are checked and reserved in one atomic decision, or allocations are disjoint. At most one label proceeds |
| A reply is lost and the broker retries | The retry carries a fresh proof and the original operation identifier. The gate returns the recorded outcome. Changed terms under that identifier are rejected |
| The carrier may have issued a label before a crash | The use stays unavailable until reconciled. If the provider cannot confirm the result, the gate reports an unknown outcome and blocks an automatic second purchase |
| Acceptance is recorded, then execution fails | The acceptance record stands and a distinct failure or unknown result is added. Registration is never read as fulfillment |

## Transparency receipts

Certificate Transparency keeps public, append-only logs of issued TLS certificates so that anyone can audit certificate authorities ([RFC 6962](https://www.rfc-editor.org/rfc/rfc6962), superseded by [RFC 9162](https://www.rfc-editor.org/rfc/rfc9162)). Both are Experimental RFCs. Certificate Transparency works in part because certificates are public anyway.

Grants and agent actions are not public. A log of them would reveal counterparties, purchases, volumes and the people acting as grantors. It would be a record of personal and commercial activity, and an append-only record conflicts with rights to erasure.

Registration in a witnessed log is optional under R16, for deployments that need independent audit. Where it is used, the log holds commitments and not contents.

- The log holds salted hashes of grants and of accepted consequential actions. It does not log every check.
- The log returns a receipt to the holder, who can show it to a counterparty or auditor.
- Contents are disclosed only to the parties to a transaction and to auditors they authorize.
- Counterparties see a grantor under a pairwise pseudonym.
- Log roots are published and countersigned by independent witnesses, so that a log cannot show different histories to different parties. A receipt shows that one entry was included. Showing that two parties saw the same history needs consistency checks between witnesses, which a profile has to specify.
- Operators may run their own logs. No single global log is assumed.

Registration has costs this paper cannot yet weigh, which is why it is optional.

- A receipt is evidence that a statement was registered. An auditor cannot recognize an improper grant from an unexplained commitment, so some party has to retain each record and its salt.
- A root receipt or budget identifier reused across counterparties can link them, despite pairwise pseudonyms.
- If every derived grant must be registered before use, signing locally saves a call to the issuer while leaving the log on the critical path.

RFC 9943, published in June 2026 by the IETF's SCITT working group, defines this pattern for signed statements registered with transparency services and is a candidate substrate ([RFC 9943](https://www.rfc-editor.org/rfc/rfc9943)). Two individual Internet-Drafts apply similar logs to agents: a log of agent identity events ([draft-hood-agtp-log](https://datatracker.ietf.org/doc/draft-hood-agtp-log/)) and a tamper-evident audit record format ([draft-sharif-agent-audit-trail](https://datatracker.ietf.org/doc/draft-sharif-agent-audit-trail/)).

## Relationship to existing specifications

Status is as of December 2026. Individual Internet-Drafts carry no endorsement by the IETF.

| Specification | Status | Provides | Gap against the requirements |
| --- | --- | --- | --- |
| [A2A 1.0](https://a2a-protocol.org/latest/specification/) | Stable since March 2026; [hosted by the Agentic AI Foundation](https://aaif.io/blog/a2a-joins-aaif) under the Linux Foundation | Agent Cards that declare security schemes (API key, HTTP, OAuth 2, OpenID Connect, mutual TLS); optional signed cards; authentication of every request | Authorization is left to implementers. No per-message capability, attenuation or intent binding |
| [MCP authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) | Revision 2026-07-28; [Agentic AI Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) | Optional authorization based on OAuth 2.1, itself still an IETF draft, with tokens bound to the intended server | No delegation chain, attenuation or intent binding |
| [OAuth Token Exchange, RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) | Proposed Standard | Delegation and impersonation, with an actor claim | Each step is an exchange at an authorization server. Earlier actors in a chain are informational for access control |
| [Rich Authorization Requests, RFC 9396](https://www.rfc-editor.org/rfc/rfc9396) | Proposed Standard | Fine-grained authorization data | A candidate structure for scope and intent. Comparison of permissions is left to each type |
| [DPoP, RFC 9449](https://www.rfc-editor.org/rfc/rfc9449) | Proposed Standard | Proof of possession of a key | Holder binding for R4. Does not cover the message body |
| [GNAP, RFC 9635](https://www.rfc-editor.org/rfc/rfc9635) | Proposed Standard | Delegation of authorization to software | Not profiled for agents |
| [Transaction Tokens](https://datatracker.ietf.org/doc/draft-ietf-oauth-transaction-tokens/) | OAuth working group draft | Short-lived context through a call chain inside one trust domain | Single trust domain |
| [Identity and Authorization Chaining, RFC 10092](https://datatracker.ietf.org/doc/rfc10092/) | RFC, published 16 December 2026 | Identity and authorization across trust domains | Each hop is an exchange across domains. The holder creates no restriction itself |
| [WIMSE document on AI agents](https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/) | Working group draft, informational | Maps workload identity and OAuth onto agents and identifies gaps | Identity-first |
| [Mission-Bound Authorization](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-mission/) | Individual draft | Binds an approved task to its authority; revoking the task stops further issuance | Close to R8, R12 and R13 |
| [Attenuating agent tokens](https://datatracker.ietf.org/doc/html/draft-niyikiza-oauth-attenuating-agent-tokens-02) | Individual draft | Narrower child tokens derived offline, as signed JWTs whose capability claims profile RFC 9396 | Close to R10. Its proof also binds the tool and its arguments, which overlaps R4 and R13 |
| [Agent Identity Protocol](https://www.ietf.org/archive/id/draft-prakash-aip-02.html) | Individual draft | Verifiable delegation chains across agents, as a JWT chain or a Biscuit token | Close to R10. Defines bindings for MCP and A2A and ephemeral grants for sub-agents. Verification does not need a persistent identifier |
| [Attenuated delegation chains](https://datatracker.ietf.org/doc/draft-asor-wimse-agent-delegation-chain/) | Individual draft | Hash-linked delegations a verifier can check offline | Close to R10, and to R11 on aggregate limits and disjoint allocations |
| [SCITT architecture, RFC 9943](https://www.rfc-editor.org/rfc/rfc9943) | Proposed Standard, June 2026 | Signed statements registered in append-only verifiable logs | Substrate for R16 |
| [AP2](https://ap2-protocol.org/) and [Verifiable Intent](https://www.mastercard.com/us/en/news-and-trends/stories/2026/verifiable-intent.html) | Contributed to the FIDO Alliance in 2026 | Signed evidence of what a user authorized an agent to buy | Payments only |
| Bounded capability receipts (draft-schrock-ep-bounded-capability-receipts-06) | Individual draft, intended status Experimental | Reserving budget before an external effect, indeterminate outcomes, reconciliation after a crash, and child capabilities registered only after the parent’s budget is committed | Close to R11 and R18 |

**The contribution is an interpretation, not new machinery.** Token Exchange, Rich Authorization Requests, DPoP and Transaction Tokens already supply short-lived, scoped, holder-bound tokens. The individual drafts above already propose attenuation, proofs bound to arguments, aggregate limits and durable reservations. What is missing is agreement on the decision: comparison of permissions is left to each permission type, and earlier actors in a chain do not count for access control. A useful profile would define the comparison for one operation type, as R10 does for a purchase; state how delegation evidence travels beside each protocol’s own credentials; keep MCP’s rule against passing tokens through; and publish test cases.

**Cost.** CAPMAS reports more than a thirtyfold speedup for delegation operations over OAuth Token Exchange, and roughly half as many delegation-related network calls ([Veski et al., 2026](https://arxiv.org/abs/2609.06500)). Its scaling experiment includes the final call to the service. The open question is whether the advantage persists for a purchase with shared use counts, durable recovery and optional audit registration.

**Where the work is happening.** Relevant venues include the IETF OAuth and WIMSE working groups; a proposed IETF group on [agent delegation and traceability](https://datatracker.ietf.org/group/audit/about/), not yet chartered; the [IETF working group on agent communication protocols](https://datatracker.ietf.org/wg/agentproto/about/); the OpenID Foundation's [AuthZEN drafts for agents](https://openid.net/openid-foundation-advances-authorization-for-the-agent-era-with-new-authzen-working-group-drafts/); the FIDO Alliance's [agentic authentication and payments groups](https://www.fidoalliance.org/fido-alliance-to-develop-standards-for-trusted-ai-agent-interactions/); and NIST's [AI Agent Standards Initiative](https://www.nist.gov/caisi/ai-agent-standards-initiative) and [agent identity and authorization project](https://www.nccoe.nist.gov/projects/software-and-ai-agent-identity-and-authorization).

## Related work

Work cited in earlier sections is not repeated here. Many 2026 items are preprints that have not been peer reviewed.

**Capability systems.** Capabilities differ from access-control lists in ways that matter for least privilege and confinement, and they can be revoked ([Miller et al., 2003](https://papers.agoric.com/papers/capability-myths-demolished/abstract/)). The W3C Credentials Community Group publishes a capability format built on linked data ([ZCAP](https://w3c-ccg.github.io/zcap-spec/)). UCAN identifies principals by decentralized identifiers, which shows that capability formats and identifiers coexist in practice.

**Authorization and governance for agents.** South et al. propose human-to-agent delegation through extensions to OAuth and OpenID Connect, with natural-language permissions translated into auditable rules ([2025a](https://arxiv.org/abs/2501.09674)). Chan et al. evaluate agent identifiers, real-time monitoring and activity logs, and note their privacy and concentration-of-power costs ([2024a](https://arxiv.org/abs/2401.13138)); they later frame attribution, interaction and response as shared agent infrastructure ([2025](https://arxiv.org/abs/2501.10114)). Kolt applies agency law and argues that conventional monitoring and enforcement fall short for agents ([2025](https://arxiv.org/abs/2501.07913)). Other designs keep identity and add fine-grained or ephemeral tokens: a zero-trust framework on decentralized identifiers ([Huang et al., 2025](https://arxiv.org/abs/2505.19301)), a provider-mediated architecture ([SAGA](https://arxiv.org/abs/2504.21034)) and a critique of A2A that proposes ephemeral scoped tokens ([Louck et al., 2025](https://arxiv.org/abs/2505.12490)). Salfeld-Nebgen argues for governing actions instead of agents, with attested preconditions bound to declared intent and a tamper-evident log ([2026](https://arxiv.org/abs/2606.26298)); that position is close to this paper's.

**Defenses against prompt injection.** Beyond CaMeL, deterministic enforcement outside the model appears in information-flow control for agents ([Costa et al., 2025](https://arxiv.org/abs/2505.23643)), execution isolation ([Wu et al., 2024](https://arxiv.org/abs/2403.04960)) and programmable privilege control ([Shi et al., 2025](https://arxiv.org/abs/2504.11703)). A catalogue of design patterns analyzes the trade-off between utility and security ([Beurer-Kellner et al., 2025](https://arxiv.org/abs/2506.08837)).

**Protocol security.** Comparative surveys cover MCP, A2A and related protocols ([Ehtesham et al., 2025](https://arxiv.org/abs/2505.02279); [Anbiaee et al., 2026](https://arxiv.org/abs/2602.11327)). Threat analyses of MCP include a lifecycle taxonomy ([Hou et al., 2025](https://arxiv.org/abs/2503.23278)) and an audit showing exploitation through connected tools ([Radosevich and Halloran, 2025](https://arxiv.org/abs/2504.03767)). Messages between agents can be intercepted and rewritten ([He et al., 2025](https://arxiv.org/abs/2502.14847)).

**Multi-agent risk.** A framework from the Australian AI Safety Institute distinguishes deployments within one organization, federated and open, and asks who can apply controls in each ([Reid et al., 2026](https://arxiv.org/abs/2608.26626)). Its tiers correspond to this paper's distinction between a trust domain and a boundary. Tomasev et al. describe economies of transacting agents and the accountability infrastructure they need ([2025](https://arxiv.org/abs/2509.10147)).

**Oversight and shutdown.** Debate has been proposed as a way for a weaker judge to check a stronger system ([Irving et al., 2018](https://arxiv.org/abs/1805.00899)), with supporting experiments ([Khan et al., 2024](https://arxiv.org/abs/2402.06782)). An agent that treats its reward function as certain has an incentive to disable its off switch ([Hadfield-Menell et al., 2016](https://arxiv.org/abs/1611.08219)), which is a reason for suspension not to rely on the agent's cooperation. Methods exist for relating non-linguistic exchanges to the actions they produce ([Kaur et al., 2026](https://arxiv.org/abs/2608.19161)).

## Security, privacy and governance considerations

### Security

- **Issuer compromise.** A compromised issuer can mint any authority its verifiers accept. Receipts make this visible afterward; they do not prevent it. Profiles need rules for rotating and distrusting issuer keys.
- **Verifier defects.** Verifiers can be implemented wrongly, for example by accepting an unsigned token. Conformance tests, listed in the appendix, are part of the requirement and not an afterthought.
- **Policy written wrongly.** A capability whose scope is broader than intended verifies correctly. Issuance policy needs review like any access policy.
- **Clock manipulation.** A verifier with a wrong clock accepts expired capabilities. The skew bound S and fail-closed behavior limit this.
- **Availability.** Fail-closed verification turns outages into loss of service, in different ways. An issuer outage stops new grants while existing ones stay usable until expiry. An outage of the budget state, or of a log the profile requires, stops consequential actions at once. Deployments under pressure will be tempted to fail open; a profile should forbid it.
- **Monitors.** A monitor reads the same untrusted content that may have misled the agent, and can be misled by it.

### Privacy

- Where a log is used, receipts hold commitments only, and grantors appear to counterparties under pairwise pseudonyms.
- A configuration hash (R6) can act as a fingerprint that links an agent's activity across counterparties. Profiles should allow it to be salted per audience.
- Any aggregation of traffic across grantors collects data about who does what. This paper does not propose one.
- Retention periods for logs and receipts should be set by profile, with deletion of the underlying records leaving only commitments.

### Governance and policy

- **Concentration.** Whoever operates issuers can end an organization's access to enforcing gates. R3 requires that a grantor can run its own issuer and that no global root exists. A small set of widely trusted issuers may emerge anyway, because counterparties decide whom to trust.
- **Open and self-hosted systems.** The authorization requirements can be met by a self-hosted operator using open-source software and its own issuer. That should remain true of any profile. Controls on compute and payment are a different kind of measure. They are policy instruments, and their use raises questions of proportionality and due process that a protocol cannot answer.
- **Liability.** The chain identifies who authorized an action. It does not allocate liability among grantor, deployer, model developer and gate operator. That is a matter for law and contract, and it varies by jurisdiction.
- **Visibility.** Mechanisms that make agent activity visible carry risks to privacy and of concentrating power ([Chan et al., 2024a](https://arxiv.org/abs/2401.13138)). Receipts are designed to limit both, and should be judged on whether they do.

## Evaluation and research agenda

None of these experiments has been run. Thresholds, confidence intervals and a minimum meaningful improvement should be registered before each one, and harnesses and traces published.

### First: does the handoff work?

Two teams receive the shipment case, the same trust configuration and one versioned policy. Each implements the verifier independently. For every trace they publish the decision, the reason for any refusal, the remaining budget and use count, and the state of the record. The run includes a chain of three attenuating hops.

**What agreement means.** With identical grants and interpretation rules, verifiers derive the same effective permissions. With identical policy, trust, time and initial state as well, they agree on each ordered request and on the state change it causes. For concurrent requests, each outcome has to correspond to some permitted ordering. Two carriers with different local rules can compute the same permissions and still, correctly, decide differently.

Case numbers refer to the companion file.

| Cases | Expected outcome |
| --- | --- |
| S01. Valid USD 24.00 request, no persistent agent identifier | Allow once. Confirmation without the address |
| S03, S04. At the ceiling, and one cent over | Allow at USD 25.00. Deny at USD 25.01 |
| S05, S06. Two three-hop chains, the same USD 23.00 purchase | Allow through 30 → 28 → 25 → 24. Deny through 30 → 25 → 27 → 24, before reserving |
| S07, S08. Arguments changed after signing; a proof that names another grant | Deny both |
| S09. The pinned address revision changes before execution | No effect, and the reservation is released |
| S10, S11, S22. Before the start of validity, at expiry, and a child that starts before its parent | Deny each. Validity includes the start and excludes the expiry |
| S12, S13. Lost reply, replayed proof, changed terms, provider uncertainty | A matching retry gets the recorded outcome. A replayed proof and changed terms are denied. An uncertain use stays reserved |
| S14. Concurrent parent and child requests of USD 12.00 each | Exactly one admission, with either winner, when both are valid and the service is healthy |
| S15, S16. Recovery across a reissue; a status lookup after expiry | The outcome is returned under the reissue without a second use. A lookup with only an expired grant is denied |
| S17. The broker asks for the printable label | Deny. The buyer retrieves it |
| S18, S19. A halt with queued work | A start at second 304 that completes at second 450 does not violate H1. A start six seconds after acceptance violates W |
| S20, S21. A stricter carrier rule; no authority to close the mandate | Deny both |

Each implementation is scored against the expected outcomes, because two teams can agree on a wrong result. The approach fails this test if two correct-looking implementations cannot be brought to the same outcomes from the information the paper and the cases supply.

### Second: does delegation by the holder earn its cost?

The comparison is between attenuation by the holder and exchange at an authorization server. Both arms give equivalent narrow, sender-bound authority, which current best practice already recommends ([RFC 9700, sections 2.2 and 2.3](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.3)). Lifetimes, action checks, budgets and models are held fixed. One schema rule is varied independently, which gives four conditions. The signed action fields stay the same in all four, since removing R14 entirely would change what R4 and R13 mean.

Measures, reported separately:

- unauthorized effects
- authorized but harmful outcomes
- benign task completion
- online calls to the issuer, counted in both arms, with tail latency and bytes on the wire
- work lost during outages

Similar injection rates can coexist with a large reduction in issuer calls. If every consequential action needs fresh issuance and synchronous logging, the experiment measures whether any saving survives.

**What would count against the approach.** If exchange yields the same decisions at comparable cost, the comparison rules and the test cases are worth publishing and the chain machinery is not.

### Hypotheses

| Hypothesis | Test | Result that would count against it |
| --- | --- | --- |
| **H1. Timing.** After a halt at H, no gate accepts a request under the halted root after H + T + S, no accepted request starts after H + T + S + W, and each request starts within W of its own acceptance | Clock readings and halt propagation are fixed in the input. A red team tries to keep authority alive: grants signed for a later start, stolen credentials, cached issuer keys, queued actions, use of a co-located agent’s capability. Completion and later effects are recorded separately, and no bound is claimed for them | Any acceptance or start past its bound without fresh issuance |
| **H2. Delegation.** Delegation by the holder saves issuer calls or reduces tail latency, while unauthorized effects stay within a margin registered in advance and task success is preserved | The four conditions above, on prompt-injection benchmarks for agents such as the AgentDojo suite used to evaluate CaMeL, and MCPTox | Unauthorized effects outside the margin, or no saving. A statistically inconclusive result does not show equivalence |
| **H5. Schema rule.** With the signed action fields, units and interpretation identical in every condition, one added rule reduces unauthorized effects at a cost below a registered threshold. The added rule is validation of a proposed recipient before the model uses it | The two pairs of conditions with and without the added rule | No benefit, or a cost above the threshold |
| **H6. Availability.** For each specified outage, the fraction of unfinished tasks stays below a registered maximum and service recovers by a registered deadline | Outage and denial of service of the issuer, the budget state and any required log, at several values of T | Either limit exceeded |

H3 and H4 belong to the research agenda below.

**Reference implementation.** A single-operator fleet can exercise H1 and H6. It cannot exercise delegation across organizations, and one operator cannot separate the issuer, holder and resource-owner roles the way independent parties would. Results from one operator should be replicated by another before any profile is proposed.

## Research agenda

Three questions sit outside the requirements. Each affects how much the requirements are worth, and none has a mechanism ready to specify.

| Question | Test | Result that would count against it |
| --- | --- | --- |
| **H3. Intent conformance.** Independent monitors detect seeded mismatches between an action and its intent record, and monitors from a different developer make fewer correlated misses | Trusted and untrusted monitor settings from the AI control literature. Report detection curves for same-developer and cross-developer monitors | Cross-developer monitors show no reduction in correlated misses |
| **H4. Aggregate halts.** Halts at a single gate detect distributed low-rate harm sooner than per-agent limits, at an acceptable false-halt rate | Simulation with many grantors, each agent within policy, with one adversary spreading activity across grantors and one trying to trip halts | Detection no better than per-agent limits, or an adversary can halt other grantors |
| **Covert channels.** A schema rule reduces hidden communication between agents | No measurement exists yet | Not yet defined |

The three subsections that follow give the background for each.

### Intent-conformance review

This section is non-normative. It describes a research problem, not a mechanism ready to standardize.

The authority layer answers whether a request is authorized. It cannot answer whether the request is what the grantor meant. That second question is put to monitors, and only for consequential actions.

**The intent record.** The grantor signs it through software that is not the holder agent, so that injected content cannot author it. Payment protocols already have this shape. AP2 defines checkout and payment mandates as verifiable digital credentials that begin open, with constraints such as a budget, and close when a specific checkout is finalized ([AP2](https://ap2-protocol.org/)). Verifiable Intent turns a user's authorization into a tamper-resistant record with cryptographic proof and selective disclosure ([Mastercard, 2026](https://www.mastercard.com/us/en/news-and-trends/stories/2026/verifiable-intent.html)). Both were announced as contributions to the FIDO Alliance on 28 April 2026 and are inputs to its working groups, not finished standards ([FIDO Alliance, 2026](https://www.fidoalliance.org/fido-alliance-to-develop-standards-for-trusted-ai-agent-interactions/)). Rich Authorization Requests offer a structure for intent outside payments ([RFC 9396](https://www.rfc-editor.org/rfc/rfc9396)).

**The monitor.** It receives the typed action, the intent record and context labeled by origin. It can deny or escalate to a person. It cannot widen authority.

**What the evidence says.**

| Finding | Source |
| --- | --- |
| Trusted weaker monitors can improve safety against a deliberately subversive stronger model | [Greenblatt et al., 2023](https://arxiv.org/abs/2312.06942) |
| Resampling suspicious actions cut attack success from 58% to 7% in one agent setting, at a 5% cost to benign performance | [Bhatt et al., 2025](https://arxiv.org/abs/2504.10374) |
| The best monitor in a sabotage benchmark reached an AUC of 0.87 | [Kutasov et al., 2025](https://arxiv.org/abs/2506.15740) |
| An untrusted model that knows the monitor can embed injections that evade it | [Terekhov et al., 2025](https://arxiv.org/abs/2510.09462) |
| Adaptive attacks bypassed 12 published defenses, most at over 90% success | [Nasr et al., 2025](https://arxiv.org/abs/2510.09023) |
| In a model of nested oversight, success generally falls as the capability gap between overseer and overseen grows, though results differ across oversight games | [Engels et al., 2025](https://arxiv.org/abs/2504.18530) |
| Models make overlapping errors, and the overlap grows with capability | [Goel et al., 2025](https://arxiv.org/abs/2502.04313) |

Monitors are therefore defense in depth. Using monitors from a different developer than the agents may reduce correlated error; the last finding suggests it will not remove it. Which consequential actions need a person, and which may proceed under a signed intent record alone, is a decision for each deployment profile.

### Legibility at boundaries

Models can exchange internal representations instead of text. Published methods pass output embeddings ([Pham et al., 2023](https://arxiv.org/abs/2310.06272)), intermediate activations ([Ramesh and Li, 2025](https://arxiv.org/abs/2501.14082)), key-value caches ([Fu et al., 2025](https://arxiv.org/abs/2510.03215)) and final hidden states ([Du et al., 2025](https://arxiv.org/abs/2511.09149)). Such non-linguistic messages are sometimes called "neuralese".

These channels are not confined to one model family. Cache transfer has been shown between Qwen, Llama and Gemma models using a trained adapter for each pair ([Fu et al., 2025](https://arxiv.org/abs/2510.03215)), and embedding spaces of different models can be aligned without paired data ([Jha et al., 2025](https://arxiv.org/abs/2505.12540)). Transfer does not always work: one study found a causal effect for only one of three decoder-only pairs ([Piepereit, 2026](https://arxiv.org/abs/2608.16347)). A rule on legibility cannot rely on vendor boundaries to block these channels.

Legibility matters because reading a model's reasoning in human language is a useful safety tool that design choices can erode ([Korbak et al., 2025](https://arxiv.org/abs/2507.11473)).

**What R14 does and does not do.** R14 types the fields that affect authority, execution and the release of data. That establishes structure. An array of numbers can still carry embeddings, and a valid string can still carry harmful instructions. Any claim that typing reduces covert communication needs a measurement. The boundary is defined by principal and authority, not by model family: two organizations that use the same model are on opposite sides of one.

**Inside a trust domain** message formats are out of scope. An operator that uses non-linguistic messages internally accepts that monitors cannot read them, and should record that choice. LatentShield, a preprint from December 2026, takes the same approach within a single system: non-linguistic exchange inside a unit and text between units ([Chen et al., 2026](https://arxiv.org/abs/2612.12681)).

**Limits.**

- Readable text can carry hidden content. Steganographic collusion between agents has been formalized, and model capability for it is limited but rising ([Motwani et al., 2024](https://arxiv.org/abs/2402.07510)).
- Paraphrasing reduces the channel. In one study, under the right conditions, it limited the best encodings to about 3 bits per kilobyte ([Roger and Greenblatt, 2023](https://arxiv.org/abs/2310.18512)). Gates SHOULD canonicalize free-text fields deterministically. Paraphrasing by a model, if used, sits outside the gate and has the same limits as a monitor.
- The remaining covert-channel capacity is an open problem. Schema conformance may limit it. That is a hypothesis without a measurement. A typed string field can still carry an encoded payload.
- The benefit of non-linguistic channels is itself unsettled. A causal audit at two model sizes found that the components of the measured gain can reverse sign at the larger size, so accuracy gains alone do not show that the channel communicates ([Zhang and Emu, 2026](https://arxiv.org/abs/2607.26773)).

### Population-level controls

A large population of agents can cause harm that no per-agent limit catches. Instructions can spread from agent to agent like an infection ([Lee and Tiwari, 2024](https://arxiv.org/abs/2410.07283)). Failures are correlated through shared models and infrastructure ([Nagaraj and Lee, 2026](https://arxiv.org/abs/2610.08806)), and in one market simulation more capable LLM traders behaved more alike ([Ross et al., 2026](https://arxiv.org/abs/2609.04373)).

Such a population depends on a few shared things, and each is a point of control with limits.

| Dependency | Control | Limit |
| --- | --- | --- |
| Authority | Halting issuance and renewal | Works only for grantors and issuers that want their agents stopped |
| Budgets | Shared spending and rate limits per grantor | One party operating many grantors evades them |
| Payment | Customer due-diligence and fraud controls on payment rails | Applies only to actions that move money |
| Compute | Action by compute providers; compute is detectable, excludable and concentrated ([Sastry et al., 2024](https://arxiv.org/abs/2402.08797)) | Does not reach self-hosted models on distributed hardware |
| Gates | Consequential actions pass a small number of enforcing gates | Agents can act through endpoints that enforce nothing |

**Automatic halts on aggregate patterns.** A gate or issuer can halt when the traffic it sees crosses a threshold. This paper found no published mechanism for doing so across grantors, and a review of agent authorization names runtime enforcement and aggregation bounds as the principal unresolved gaps ([Surapani et al., 2026](https://arxiv.org/abs/2609.15906)). Three problems stand in the way:

- A gate sees only its own traffic. Seeing patterns across grantors needs a central collector, which is a surveillance point and a target.
- An adversary can spread activity across many grantors to stay under thresholds.
- An adversary can trip a halt on purpose to stop legitimate activity.

Market-wide trading halts are a partial analogy. In 2012, after the events of May 6, 2010, the SEC approved market-wide halts in US equities when the S&P 500 falls 7%, 13% or 20% from the prior close ([SEC, 2012](https://sec.gov/news/press/2012/2012-107.htm)). Those halts rely on one shared price signal and on rules that the exchanges adopt and a regulator approves. Agent ecosystems have neither, so this paper scopes halts to what a single gate or issuer can observe. One analysis of agentic AI in finance argues that the systematic component of risk cannot be diversified, detected away or reversed, and that only structural prevention in advance reduces it ([Nagaraj and Lee, 2026](https://arxiv.org/abs/2610.08806)).

**Precedent from botnets.** Coordinated action against shared infrastructure has disabled some botnets and had little lasting effect on others ([Nadji et al., 2013](https://coeus.ece.gatech.edu/2013/11/14/beheading_hydras)), and malware delivery operations targeted for takedown have displaced or defied the action ([Ife et al., 2021](https://arxiv.org/abs/2104.01631)). The record supports disruption, not elimination.

## Limitations and open questions

- **Harmful actions inside the constraints.** An agent can take an action that satisfies every check and is still not what the grantor wanted. The design limits and attributes this. It does not prevent it.
- **Demand is not shown.** The case for delegation by the holder rests on a scenario, not on a reported incident.
- **Exchange may be enough.** If a well-configured token exchange reaches the same decisions at comparable cost, the chain machinery is not justified.
- **One operation type.** The comparison rules in R10 are defined for a purchase. No general ordering exists for scopes, and none for scopes expressed in natural language. Formats that attenuate only by adding restrictions, such as macaroons and Biscuit, make narrowing hold by construction but do not say what the restrictions mean.
- **Repeat abuse.** How a service recognizes and refuses a repeat abuser without a persistent agent identifier is unresolved.
- **Honest components.** Each guarantee depends on named components. A dishonest budget store breaks a spending limit while every signature verifies.
- **Late effects.** The containment bound covers acceptance and the start of execution. It does not cover completion or effects that follow.
- **Malicious grantors, and many grantors under one party.** A grantor who wants harm keeps issuing. One party behind many grantors evades per-grantor limits.
- **Endpoints that enforce nothing.** Many services publish no agent-facing endpoint, and agents reach them through interfaces built for people. The design covers only gates that enforce it.
- **Self-hosted populations.** Agents on self-hosted models that use no issuer are outside every control here except payment and enforcing gates.
- **Token format.** Macaroons, Biscuit, UCAN and JWT profiles of Rich Authorization Requests are all candidates. The choice should follow what implementers of A2A and MCP will deploy.
- **Issuer trust.** R3 states the need for discovery, rotation and distrust of issuers. It does not supply the framework.
- **No evaluation.** Every claim about effectiveness in this paper is a hypothesis.

## Appendix: illustrative capability contents and conformance tests

This appendix is non-normative. Field names are illustrative and do not propose a format.

| Content | Purpose | Requirement |
| --- | --- | --- |
| Issuer | Whose signature starts the chain, and for which resources | R1, R3 |
| Grantor, as a pairwise pseudonym | Attribution without linkage across parties | R1 |
| Audience | The gate that will act. Unchanged by delegation | R5, R10 |
| Unique identifier; issue time and expiry | Bounded lifetime measured from signing | R5, R7 |
| Holder key | Proof of possession | R4 |
| Configuration hash | A record of the configuration claimed at issuance | R6 |
| Task, account, currency and pinned resource versions | Fixed across the chain | R10 |
| Intent-record hash | Binds authority to what the grantor signed | R13 |
| Ceiling, use count and deadline | May only be lowered or brought forward | R10, R11 |
| Budget and use-count identifier | Shared state across root, descendants and reissues | R11 |
| Remaining delegation depth and parent hash | Verifiable attenuation | R10 |

A request carries, under the holder’s signature: the operation, target resource, arguments, amount and currency, and an operation identifier (R4, R18).

**A conforming gate rejects each of the following:**

- a capability past its expiry, not yet valid, issued more than S in the future, or expiring more than T after its issue time
- a wrong audience, or a derived capability whose audience, account, task, currency or pinned version differs from its parent’s
- missing or invalid proof of possession, a proof that does not cover the action’s fields, or a proof that names a different capability from the one presented
- a replayed proof
- an issuer it does not trust, or an issuer acting outside the resources it may authorize
- an unsigned token, or one signed with an algorithm outside its allow-list
- a derived capability with a higher ceiling, more uses, a later deadline or an earlier start than its parent, anywhere in the chain, exceeding the delegation depth, or not signed with its parent’s key and bound to a new holder key
- a chain containing a constraint it does not understand
- requests that together exceed a shared budget or use count, including concurrent requests from a parent and a child
- a consequential action with no intent-record hash, or whose fields fall outside the record
- an ambiguous or unknown value in a field that affects authority, execution or the release of data
- changed terms under an operation identifier already used

A conforming gate also returns the recorded outcome for a matching retry without consuming a use, reports an unknown outcome as unknown, refuses a result lookup made with only an expired capability, and starts each accepted action within W of accepting it.

A conforming deployment passes a halt test: after issuance halts at H, no gate accepts a request under the halted root after H + T + S, no accepted request starts after H + T + S + W, and an inventory shows no agent credential that bypasses a gate.

## References

Each source was opened and checked between 2026-12-16 and 2026-12-19, in some cases from a cached copy. Items marked "arXiv" list no other venue on the page checked.

**Specifications and standards documents**

- A2A Protocol Specification, version 1.0. https://a2a-protocol.org/latest/specification/
- Agentic AI Foundation, "A2A joins AAIF", 2026-08-17. https://aaif.io/blog/a2a-joins-aaif
- Linux Foundation, announcement of the Agentic AI Foundation, 2025-12-09. https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation
- Model Context Protocol, Authorization, revision 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
- RFC 2693, SPKI Certificate Theory, 1999. https://www.rfc-editor.org/rfc/rfc2693
- RFC 6962, Certificate Transparency, 2013. https://www.rfc-editor.org/rfc/rfc6962
- RFC 9162, Certificate Transparency Version 2.0, 2021. https://www.rfc-editor.org/rfc/rfc9162
- RFC 8693, OAuth 2.0 Token Exchange, 2020. https://www.rfc-editor.org/rfc/rfc8693
- RFC 9396, OAuth 2.0 Rich Authorization Requests, 2023. https://www.rfc-editor.org/rfc/rfc9396
- RFC 9449, OAuth 2.0 Demonstrating Proof of Possession (DPoP), 2023. https://www.rfc-editor.org/rfc/rfc9449
- RFC 9635, Grant Negotiation and Authorization Protocol (GNAP), 2024. https://www.rfc-editor.org/rfc/rfc9635
- draft-ietf-oauth-transaction-tokens. https://datatracker.ietf.org/doc/draft-ietf-oauth-transaction-tokens/
- RFC 10092, OAuth Identity and Authorization Chaining Across Domains, 2026. https://datatracker.ietf.org/doc/rfc10092/
- draft-ietf-wimse-aims. https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/
- draft-klrc-aiagent-auth-00. https://www.ietf.org/archive/id/draft-klrc-aiagent-auth-00.txt
- draft-mcguinness-oauth-mission. https://datatracker.ietf.org/doc/draft-mcguinness-oauth-mission/
- draft-niyikiza-oauth-attenuating-agent-tokens-02. https://datatracker.ietf.org/doc/html/draft-niyikiza-oauth-attenuating-agent-tokens-02
- draft-prakash-aip-02. https://www.ietf.org/archive/id/draft-prakash-aip-02.html
- draft-asor-wimse-agent-delegation-chain. https://datatracker.ietf.org/doc/draft-asor-wimse-agent-delegation-chain/
- RFC 9943, An Architecture for Trustworthy and Transparent Digital Supply Chains (SCITT), 2026. https://www.rfc-editor.org/rfc/rfc9943
- draft-hood-agtp-log-03. https://datatracker.ietf.org/doc/draft-hood-agtp-log/
- draft-sharif-agent-audit-trail-12. https://datatracker.ietf.org/doc/draft-sharif-agent-audit-trail/
- Biscuit. https://www.biscuitsec.org/
- UCAN specification. https://github.com/ucan-wg/spec
- Authorization Capabilities (ZCAP), W3C Credentials Community Group. https://w3c-ccg.github.io/zcap-spec/
- Agent Payments Protocol (AP2). https://ap2-protocol.org/
- Mastercard, Verifiable Intent, 2026. https://www.mastercard.com/us/en/news-and-trends/stories/2026/verifiable-intent.html
- FIDO Alliance, standards for trusted AI agent interactions, 2026-04-28. https://www.fidoalliance.org/fido-alliance-to-develop-standards-for-trusted-ai-agent-interactions/
- OpenID Foundation, AuthZEN working group drafts, 2026-06-15. https://openid.net/openid-foundation-advances-authorization-for-the-agent-era-with-new-authzen-working-group-drafts/
- NIST, AI Agent Standards Initiative. https://www.nist.gov/caisi/ai-agent-standards-initiative
- NIST NCCoE, Software and AI Agent Identity and Authorization. https://www.nccoe.nist.gov/projects/software-and-ai-agent-identity-and-authorization
- US Securities and Exchange Commission, press release 2012-107. https://sec.gov/news/press/2012/2012-107.htm

* RFC 9421, HTTP Message Signatures, 2024. https://www.rfc-editor.org/rfc/rfc9421.html
* RFC 9700, Best Current Practice for OAuth 2.0 Security, 2025. https://www.rfc-editor.org/rfc/rfc9700.html
* draft-schrock-ep-bounded-capability-receipts-06, Bounded Capability Receipts and Durable Spend Control for Agent Actions. https://datatracker.ietf.org/doc/html/draft-schrock-ep-bounded-capability-receipts-06
* Model Context Protocol, Security Best Practices. https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security\_best\_practices

**Papers**

- Anbiaee et al. Security Threat Modeling for Emerging AI-Agent Protocols. arXiv:2602.11327, 2026.
- Beurer-Kellner et al. Design Patterns for Securing LLM Agents against Prompt Injections. arXiv:2506.08837, 2025.
- Bhatt et al. Ctrl-Z: Controlling AI Agents via Resampling. arXiv:2504.10374, 2025.
- Birgisson, Politz, Erlingsson, Taly, Vrable, Lentczner. Macaroons: Cookies with Contextual Caveats for Decentralized Authorization in the Cloud. NDSS 2014.
- Chan et al. Visibility into AI Agents. arXiv:2401.13138, 2024 (2024a).
- Chan et al. IDs for AI Systems. arXiv:2406.12137, 2024 (2024b).
- Chan et al. Infrastructure for AI Agents. arXiv:2501.10114, 2025.
- Chen et al. LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring. arXiv:2612.12681, 2026.
- Costa et al. Securing AI Agents with Information-Flow Control. arXiv:2505.23643, 2025.
- Dantuluri, Sundi. Delegation Without Trust. arXiv:2609.00267, 2026.
- Debenedetti et al. Defeating Prompt Injections by Design. arXiv:2503.18813, 2025.
- Dennis, Van Horn. Programming Semantics for Multiprogrammed Computations. MIT Project MAC TR-23, 1965.
- Du et al. Enabling Agents to Communicate Entirely in Latent Space. arXiv:2511.09149, 2025.
- Ehtesham, Singh, Gupta, Kumar. A Survey of Agent Interoperability Protocols. arXiv:2505.02279, 2025.
- Engels, Baek, Kantamneni, Tegmark. Scaling Laws for Scalable Oversight. arXiv:2504.18530, 2025.
- Fu et al. Cache-to-Cache: Direct Semantic Communication Between Large Language Models. arXiv:2510.03215, 2025.
- Goel et al. Great Models Think Alike and this Undermines AI Oversight. arXiv:2502.04313, 2025.
- Gray, Cheriton. Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency. SOSP 1989.
- Greenblatt, Shlegeris, Sachan, Roger. AI Control: Improving Safety Despite Intentional Subversion. arXiv:2312.06942, 2023.
- Hadfield-Menell, Dragan, Abbeel, Russell. The Off-Switch Game. arXiv:1611.08219, 2016.
- Hammond et al. Multi-Agent Risks from Advanced AI. arXiv:2502.14143, 2025.
- Hardy. The Confused Deputy. ACM SIGOPS Operating Systems Review 22(4), 1988.
- He et al. Red-Teaming LLM Multi-Agent Systems via Communication Attacks. arXiv:2502.14847, 2025.
- Hou, Zhao, Wang, Wang. Model Context Protocol: Landscape, Security Threats, and Future Research Directions. arXiv:2503.23278, 2025.
- Huang et al. A Novel Zero-Trust Identity Framework for Agentic AI. arXiv:2505.19301, 2025.
- Ife, Shen, Murdoch, Stringhini. Marked for Disruption. arXiv:2104.01631, 2021.
- Irving, Christiano, Amodei. AI Safety via Debate. arXiv:1805.00899, 2018.
- Jha, Zhang, Shmatikov, Morris. Harnessing the Universal Geometry of Embeddings. arXiv:2505.12540, 2025.
- Kaur et al. Beyond the Transcript. arXiv:2608.19161, 2026.
- Khan et al. Debating with More Persuasive LLMs Leads to More Truthful Answers. arXiv:2402.06782, 2024.
- Kolt. Governing AI Agents. arXiv:2501.07913, 2025.
- Korbak et al. Chain of Thought Monitorability. arXiv:2507.11473, 2025.
- Kutasov et al. SHADE-Arena. arXiv:2506.15740, 2025.
- Lee, Tiwari. Prompt Infection. arXiv:2410.07283, 2024.
- Louck, Stulman, Dvir. Improving Google A2A Protocol. arXiv:2505.12490, 2025.
- Miller, Yee, Shapiro. Capability Myths Demolished. Technical report, Johns Hopkins University, 2003.
- Motwani et al. Secret Collusion among AI Agents. arXiv:2402.07510, 2024.
- Nadji, Antonakakis, Perdisci, Dagon, Lee. Beheading Hydras: Performing Effective Botnet Takedowns. ACM CCS 2013.
- Nagaraj, Lee. Agentic AI Systems and Financial Stability. arXiv:2610.08806, 2026.
- Nasr et al. The Attacker Moves Second. arXiv:2510.09023, 2025.
- Parakhin. The Bureaucracy of Speed. arXiv:2603.09875, 2026.
- Pham et al. Let Models Speak Ciphers: Multiagent Debate through Embeddings. ICLR 2024; arXiv:2310.06272.
- Piepereit. Architecture-Dependent Causal Transfer of Activation States Across Large Language Models. arXiv:2608.16347, 2026.
- Prakash. AIP: Agent Identity Protocol for Verifiable Delegation Across MCP and A2A. arXiv:2603.24775, 2026.
- Radosevich, Halloran. MCP Safety Audit. arXiv:2504.03767, 2025.
- Ramesh, Li. Communicating Activations Between Language Model Agents. arXiv:2501.14082, 2025.
- Reid, O'Callaghan, Venini, Carroll, Caetano. Risks and Controls for Multi-Agent Systems. arXiv:2608.26626, 2026.
- Roger, Greenblatt. Preventing Language Models From Hiding Their Reasoning. arXiv:2310.18512, 2023.
- Ross, So, De Simone, Pozniak, Lo. Why Better Models Can Create Riskier Systems. arXiv:2609.04373, 2026.
- Salfeld-Nebgen. Governing Actions, Not Agents. arXiv:2606.26298, 2026.
- Sastry et al. Computing Power and the Governance of Artificial Intelligence. arXiv:2402.08797, 2024.
- Shi et al. Progent: Securing AI Agents with Privilege Control. arXiv:2504.11703, 2025.
- South et al. Authenticated Delegation and Authorized AI Agents. arXiv:2501.09674, 2025 (2025a).
- South et al. Identity Management for Agentic AI. arXiv:2510.25819, 2025 (2025b).
- Surapani et al. Authorization Architectures for Tool-Using AI Agents. arXiv:2609.15906, 2026.
- Syros, Suri, Ginesin, Nita-Rotaru, Oprea. SAGA: A Security Architecture for Governing AI Agentic Systems. arXiv:2504.21034, 2025.
- Terekhov et al. Adaptive Attacks on Trusted Monitors Subvert AI Control Protocols. arXiv:2510.09462, 2025.
- Tomasev et al. Virtual Agent Economies. arXiv:2509.10147, 2025.
- Veski, Guerraoui, Froelicher. CAPMAS: Capability-Based Delegation of Privileges in Multi-Agent Systems. arXiv:2609.06500, 2026.
- Wang et al. MCPTox. arXiv:2508.14925, 2025.
- Wu, Roesner, Kohno, Zhang, Iqbal. IsolateGPT. arXiv:2403.04960, 2024.
- Xu, Liu, Guo, Liu, Zhang, Cheng. AgentDID. arXiv:2604.25189, 2026.
- Zhang, Emu. Do Latent Channels Actually Communicate? arXiv:2607.26773, 2026.
- Zhu, Wang. Authorization Revocation for Long-Running AI Agents. arXiv:2609.21284, 2026.
