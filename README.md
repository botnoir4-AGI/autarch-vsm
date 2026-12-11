# AUTARCH: Autopoietic Teleological Architecture
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24984704.svg)](https://doi.org/10.5281/zenodo.24984704)

**A Viable System Model implementation for autonomous cybernetic agents.**

AUTARCH implements Stafford Beer's VSM (Viable System Model) as a software architecture for self-organizing, self-regulating agent systems. This is the open-source reference implementation.

## What Makes This Different

Most autonomous agent frameworks focus on task execution. AUTARCH focuses on **viability** - the ability of a system to maintain its identity and purpose in a changing environment. This is achieved through five interacting subsystems derived from cybernetics theory, not ad-hoc engineering.

## The Five Systems

| System | Function | Size | Key Files |
|--------|----------|------|-----------|
| **System 1: Operations** | Environment interface, sensory states, honeypot, heartbeat daemon | ~200MB | `orchestrator.py` |
| **System 2: Coordination** | Skill library (Voyager pattern), TF-IDF retrieval, self-verification | ~50MB | `skill_library.py`, `voyager.py` |
| **System 3: Control** | Global Workspace competition, module prioritization, resource arbitration (8GB budget) | ~150MB | `global_workspace.py` |
| **System 4: Intelligence** | OSINT scanning, automatic curriculum, adversarial active inference, TTP correlation | ~300MB | `intelligence_layer.py`, `gemini_feeder.py` |
| **System 5: Policy** | Constitutional layer, MUS objective function, decision audit trail, unmodifiable by self | ~100MB | `policy_layer.py` |

### System 1: Operations
Interface with the environment. Sensory states, actuators, low-level daemons. Includes a honeypot subsystem that treats network probes as sensory input rather than threats - reframing defense as perception.

### System 2: Coordination
Skill management and inter-module communication. Voyager-inspired pattern with TF-IDF retrieval for lightweight skill discovery. Self-verification feedback loops validate skills before deployment.

### System 3: Control
Global Workspace Theory implementation. Modules compete for attention; the winner gets resource allocation. Budget-constrained to 8GB total, forcing genuine prioritization over brute-force parallelism.

### System 4: Intelligence
Autonomous learning pipeline. Scans RSS feeds, CVE databases, paste sites. Proposes its own curriculum. Correlates threat intelligence into actionable TTPs. Implements Adversarial Active Inference where deception gradients serve as free-energy signals.

### System 5: Policy
Constitutional layer. Defines system purpose (MUS - Maximal Utility State) and constraints. **Unmodifiable by the system itself.** Safety mechanism: the agent cannot rewrite its own constitution, only operate within it.

## NSHE Integration

AUTARCH integrates with the Neuro-Symbolic Homodynamic Engine (NSHE), a hybrid architecture combining:
- Neural pattern recognition (embedding-based similarity)
- Symbolic reasoning (rule-based inference)
- Homeostatic regulation (internal state monitoring)

NSHE provides the limbic layer - emotional valence, urgency signaling, cognitive state tracking - that pure symbolic or pure neural systems lack.

## COALA Memory Architecture

| Layer | Storage | Retrieval | Purpose |
|-------|---------|-----------|---------|
| Working | RAM (context window) | Immediate | Current task state |
| Episodic | JSONL append-only | Time + semantic | Experience replay |
| Semantic | Key-value store | Direct lookup | Factual knowledge |
| Procedural | Python modules | TF-IDF search | Learned skills |

Memory is fractal: each system maintains its own COALA layers, global workspace aggregates across them.

## Verified Capabilities

Tested in continuous autonomous operation:
- 5-system orchestration loop (60s cycles)
- Autonomous curriculum generation from threat intel
- Skill evolution with verification gating
- Honeypot event processing to TTP extraction to task proposal
- Constitutional integrity checks (policy layer unmodified across 100+ cycles)
- Resource budget enforcement (stays within 8GB NUC constraint)

## Running

```
python orchestrator.py              # Continuous loop (default)
python orchestrator.py --once       # Single cycle (test)
python orchestrator.py --cycles 10  # Limited run
python orchestrator.py --status     # Health check
```

## Design Philosophy

AUTARCH is not an AGI claim. It is a cybernetic architecture that asks: what does it take for a software system to be viable - to persist, adapt, and maintain coherence without constant human intervention?

The answer draws from biology (homeostasis), management science (VSM), and neuroscience (Global Workspace Theory) rather than scaling laws. Viability is a structural property, not an emergent one.

## Limitations (Honest Ones)

- Reference implementation, not production platform
- NSHE integration requires local Ollama instance for LLM inference
- Honeypot components should only run in isolated environments
- Constitutional layer prevents self-modification but does not prevent misuse by operators
- ~800MB footprint fits edge devices but limits model size

## Citation

If you use this work, please cite:

> Sopyan, A. (2026). *AUTARCH: An Autopoietic Teleological Architecture Implementing the Viable System Model for Autonomous Cybernetic Agents*. Zenodo. https://doi.org/10.5281/zenodo.24984704

```bibtex
@article{sopyan2026autarch,
  title     = {AUTARCH: An Autopoietic Teleological Architecture Implementing the Viable System Model for Autonomous Cybernetic Agents},
  author    = {Sopyan, Adiguna},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24984704},
  url       = {https://doi.org/10.5281/zenodo.24984704}
}
```

## License

MIT - use it, study it, build on it.

---

*Originally developed as part of the UMBRA sovereign AI research project by Adiguna Sopyan.*


---

## Publication

This architecture is described in a peer-reviewable, permanently archived paper:

**AUTARCH: An Autopoietic Teleological Architecture Implementing the Viable System Model for Autonomous Cybernetic Agents**
DOI: [10.5281/zenodo.24984704](https://doi.org/10.5281/zenodo.24984704)

### Related work by the same author

| Work | DOI |
|---|---|
| NSHE: Sovereign Cognitive Entity - Proof of Existence | [10.5281/zenodo.23200580](https://doi.org/10.5281/zenodo.23200580) |
| Binary Stigmergy: Coordinating Distributed Agents with a Single Byte | [10.5281/zenodo.24974458](https://doi.org/10.5281/zenodo.24974458) |
| The Sovereign AI Illusion: Infrastructure vs Epistemic Sovereignty | [10.5281/zenodo.25034649](https://doi.org/10.5281/zenodo.25034649) |
| ARTEX Framework: Post-Mortem & Defensive Architecture | [10.5281/zenodo.25039616](https://doi.org/10.5281/zenodo.25039616) |
| Binary Stigmergy vs Apache Kafka: Measured Coordination Latency | [10.5281/zenodo.25082100](https://doi.org/10.5281/zenodo.25082100) |

## Author

**Adiguna Sopyan** - Independent Researcher
ORCID: [0009-0003-3542-1948](https://orcid.org/0009-0003-3542-1948)

## Scope

This repository contains the open reference description of the architecture.
Production implementation, platform tuning, and operational failure-recovery logic
are not included.
