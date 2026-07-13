Personality-First Architecture (Project Amadeus)

An attempt to make one claim falsifiable: that personality must be an architectural control point, not a style layer.

This is not a new paradigm. The claim already exists in the literature. What does not exist is an implementation that gates retrieval, memory writing, and action permission through a single subject layer, and a test protocol that can tell whether such a system is real or has quietly degenerated into a voice setting. That is what this repository is for.

The project began as a failure. An earlier architecture declared personality sovereign in its documents and implemented it as a module registry, an influence logger, and a response-style controller. The diagnosis of that failure is in docs, and it is the reason this repository exists.

Relationship to prior work

Read this section before the architecture. Most of the ideas here are not mine.

Cognitive Architectures for Language Agents (Sumers, Yao, Narasimhan, Griffiths, arXiv:2309.02427) already establishes that the language model is a component inside a cognitive architecture, not the agent itself, with modular memory, a structured action space, and a decision procedure. The framing that the LLM is a language organ rather than a subject is theirs, not mine.

The Narrative Continuity Test (Natangelo, arXiv:2510.24831) already argues that guardrails function as external screens rather than internalized constraints, and that a system needs an identity-bearing normative state that constrains generation rather than filtering it afterward. This is the same claim I arrived at independently, stated earlier and stated well. This repository should be read as an attempt to answer the challenge that paper poses, not as a rediscovery of it.

The Identity-Based Agent Model (arXiv:2401.12159) already formalizes identity, rather than external rules, as the primary mechanism of value alignment.

PersonaAgent (Zhang et al., arXiv:2506.06254) already runs persona ablations that measure decision and action change rather than tone change. Counterfactual removal of individual memories is established practice. Closed-loop learning from verified outcomes is an active subfield. My three validation tests do not invent these methods. They package them into a single acceptance standard.

Constitutional AI (Bai et al., arXiv:2212.08073) already implements principle-driven self-critique, which is the closest existing analogue to internal self-restraint.

The separation between deciding what to say and deciding how to say it is the classical natural language generation pipeline (Reiter and Dale, 2000). That literature also established, twenty-five years ago, that the boundary leaks: phrasing carries factual commitment, risk stance, and refusal strength. Any claim that the LLM does phrasing only must confront this.

What is left

Three things, and only three.

First, integration. Personality gating retrieval, personality authorizing memory writes, and personality permitting actions each exist separately in the literature, driven by policy, by security identity, or by salience. I have not found them unified under a single subject layer as one architectural commitment. That unification is the design claim of this project.

Second, an acceptance standard. The methods below are borrowed. Their combination into a pass or fail criterion for the question is this real sovereignty or a style layer is, as far as I can tell, not yet standard.

Third, the pathology. The failure analysis in this repository documents in concrete terms how a personality-first system degenerates: the hub becomes a registry, the appraisal becomes keyword weighting, the decision layer lets general cognition decide while personality supplies the tone. I have not seen this failure mode named and dissected elsewhere, and naming it is a precondition for avoiding it.

Architecture

The design commitment is that no path may bypass the subject layer. If attention, retrieval, memory writing, decision, action, or speech can reach the output without passing through personality, the system is not personality-first, regardless of what its documents say.

External event / sensor / pulse
down
Source classification and privacy gate
down
Identity and value constraints
down
Personality appraisal and capability self-model
down
Authorized memory retrieval, then counterfactual deliberation
down
SpeechIntent construction
down
LLM phrasing
down
Public output / action
down
Outcome ledger
down
Verified learning updates, bounded personality change

Two known weak points, stated openly rather than defended.

The personality appraisal step is where the previous implementation died. It degenerated into keyword scoring. If the appraisal in this architecture is also hand-written rules, the same failure recurs and the diagnosis condemns its own remedy. The design invariant is therefore that no hand-coded keyword rule may appear in the appraisal path. Appraisal must be learned or experience-grounded, conditioned on the outcome ledger.

The claim that the LLM performs phrasing only is not clean, and the NLG literature already knows why. A SpeechIntent specific enough to fully constrain the model becomes a template. One loose enough to leave the model room lets the model reinsert its own commitments. The position taken here is that SpeechIntent specifies propositional commitments, permitted illocutionary force, and prohibited commitments, and that the leakage is measured rather than denied. Testing whether the model adds commitments absent from the SpeechIntent is part of the protocol, not an afterthought.

Validation protocol

Logs claiming that personality influenced a decision are not evidence. Neither is a single parameter flip.

Personality ablation. Removing or altering a core trait must change the decision or the action, not only the linguistic tone. A single trait weight moving from one value to another and flipping an outcome is not sovereignty. It is an oversensitive weight, and it fails this test. To count, the decision change must be graded across a sweep of trait values, robust across seeds and temperatures, and larger than a matched random-perturbation control. Conversely, changing only surface style instructions must not flip the decision. Both halves of that dissociation are required.

Memory consumer. A retrieved memory counts as consumed only if removing it measurably alters the downstream plan or decision. Counterfactual removal of a single experience slice, with paired rollouts. The stronger claim, that retrieved memory shifts attention gating rather than only outputs, is stated as a hypothesis, not a result, because attention is not a clean causal signal and must be paired with output-level counterfactuals.

Outcome learning. Adaptation is claimable only along a closed chain: prediction, action, real outcome, error, update, measured behavioral change. Moving a floating point number in response to a keyword match is not learning.

Tests are to be run as a harness over existing public benchmarks rather than on a bespoke world, so that results are comparable.

Status

Honest state of the repository as of now.

docs contains the failure analysis, the prior-art check, and this specification. These are the substance of the project at present.

core is empty. The subject sovereignty kernel is not written. Nothing here has been demonstrated.

sensory is empty.

The next milestone is a single experiment: a minimal loop demonstrating the double dissociation described above, with sensitivity analysis and a random-perturbation control, on a public benchmark. Until that exists, this repository is a position and a diagnosis, not a result. It should be read as such.

Documents

The failure analysis, describing how the previous implementation lost personality sovereignty in practice.

The external validation and prior-art check, listing what in this project is already covered by existing work and what is not. It was commissioned against this project rather than for it, and its conclusions are unflattering in places. It is included for that reason.

Author

Tianyu. Independent researcher,Taiwan, no institutional affiliation.
