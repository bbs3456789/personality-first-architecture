Personality-First Architecture (Project Amadeus)
Personality must not be something the system reports to. Personality must be the layer through which the system is allowed to see, remember, decide, learn, and speak.

Core Philosophy
Current mainstream AI systems treat alignment, memory, and identity as post-hoc patches or external layers. This project introduces a paradigm shift: The Language Model is not the subject; it is merely a language organ.
The core of intelligence is the Subject Layer (Personality Sovereignty).

Beyond the Limitations of Modern AI
Safety:Moving from external guardrails (gate filters) to internal self-restraint embedded within the latent decision space.
Memory:Moving from raw text cabinets (naive RAG retrieval) to lived experience that dynamically shifts attention gating and weights.
Identity:Moving from session-local persona prompts (style layers) to a continuous subject with bounded temporal state and causal credit assignment.

Corrected Information Flow
To preserve true personality sovereignty, all internal and external events must pass through strict control points before influencing public output or state updates:

External Event / Sensor / Pulse
  ↓
[Source Classification & Privacy Gate]
  ↓
[Identity & Value Constraints (e.g., truth_and_evidence)]
  ↓
[Personality Appraisal & Capability Self-Model]
  ↓
[Authorized Memory Retrieval] → Counterfactual Deliberation
  ↓
[SpeechIntent Construction]
  ↓
[LLM Phrasing Only]
  ↓
Public Output / Action
  ↓
[Outcome Ledger] → Verified Causal Learning Updates

Validation & Ablation Standards
We reject cosmetic logs as proof of personality. This architecture enforces three ironclad validation requirements:

Personality Ablation Test: Altering or removing core traits must demonstrably change the final decision or action, not just the linguistic tone. 
If only the tone changes, the implementation has failed and degraded into a style layer.
Memory Consumer Test: A retrieved memory must statistically shift the attention gating of the current step. Removing a specific experience slice must visibly alter the counterfactual planning outcome.
Outcome-Learning Test: Adaptation must follow a closed-loop chain: Prediction → Action → Real Outcome → Error/Update → Measured Behavioral Change. Moving floating-point labels based on keyword matching is not recognized as true experiential growth.

Repository Roadmap
docs/ - Architectural whitepapers, failure analysis, and core specification ledger.

core/ - The PyTorch-based Subject Sovereignty Kernel (under construction).

sensory/ - Multi-modal streaming pipelines (Window Focus, UI/OCR, Audio stream, structural game events).

Created by Tianyu × Gpt Project Amadeus Core Development
