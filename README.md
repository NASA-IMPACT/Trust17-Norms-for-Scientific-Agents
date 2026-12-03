# TRUST-17

**A proposal for 17 community norms for trustworthy scientific agents.**

> **Status:** Draft v0.1 — open for community comment. Not an established community standard or a certification scheme.

Scientific research is increasingly using scientific agents: systems that can retrieve scientific information, execute code, interact with databases and software, coordinate computational steps, and participate in scientific workflows. As these agents take on a more active role in research, scientific trust must extend beyond the quality of their answers to how scientific claims, transformations, and actions are produced.

TRUST-17 proposes 17 initial community norms for the research community developing, sharing, and using scientific agents that materially participate in scientific work. It applies to any scientific agent that does so, not only enterprise or production systems.

These are not best practices. They are the baseline from which best practices can be developed, and those will reasonably differ across scientific domains.

The norms are organized into three complementary layers:

- **Layer 1 — Agent-Level:** Baseline expectations for scientific agent behavior, including defined purpose and boundaries, appropriate scientific evidence, authorized actions, uncertainty, and process provenance.
- **Layer 2 — Development and Verification:** Expectations for defining requirements, developing from explicit specifications, incorporating scientific and domain expertise, evaluating realistic tasks and failure conditions, and establishing human oversight.
- **Layer 3 — Operational and Ecosystem:** Expectations for stewardship, documentation, attribution, discoverability, monitoring, and lifecycle governance as agents are shared, maintained, and relied upon by others.

**→ [Read the full text: TRUST-17.md](TRUST-17.md)**

## Proportionate application

The norms are intended to be broad in scope but proportional in implementation. The evidence, evaluation, oversight, and governance required to satisfy them should increase with three dimensions:

- **Scientific consequence:** What happens to scientific results, data, or decisions if the agent is wrong?
- **Agency or autonomy:** The extent to which the agent can independently select tools, execute processes, modify resources, or publish outputs.
- **Reach or reliance:** The extent to which other people, workflows, or downstream scientific claims depend on the agent.

A personal literature-search skill need not carry the same governance burden as an autonomous data-processing agent. However, a nominally personal agent used to transform publication data or generate scientific findings may warrant substantial assurance. The relevant distinction is not simply personal versus institutional, but the degree of scientific reliance.

The table below gives typical starting points:

| Agent context | Example | How norms apply |
|---|---|---|
| Personal / exploratory | A scientist's own literature-search or analysis skill | Lightweight; primarily Layer 1, with basic provenance and awareness of limitations |
| Shared / research | Lab-developed agent shared with collaborators or published with a paper | Layers 1 + 2 strongly apply; Layer 3 begins to apply because others depend on it |
| Operational / institutional | Repository agent, production science workflow, autonomous data processing | All three layers, with formal specifications, evaluation evidence, monitoring, stewardship, change control |

## Purpose

The framework is offered as a starting point for broader scientific discussion, testing, and refinement. It is not intended to certify an agent as trustworthy or guarantee correct scientific behavior. Its purpose is to make the basis for scientific trust more visible, assessable, and open to challenge, and to invite the research community to help shape the norms and evidence needed to justify reliance on scientific agents.

## The seventeen norms

**Layer 1 — Agent-Level: how an agent should behave**

1. Defined Purpose and Boundaries
2. Grounding in Appropriate and Authoritative Scientific Evidence
3. Controlled and Authorized Use of Tools, Data, and Services
4. Uncertainty, Limits, and Escalation
5. Traceability and Process Provenance

**Layer 2 — Development and Verification: how an agent should be built and assured**

6. Define Intended Use, Excluded Use, and Expected Outcomes
7. Develop from Explicit and Reviewable Specifications
8. Include Appropriate Scientific and Domain Expertise in Design and Review
9. Evaluate Against Realistic Scientific Tasks and Failure Conditions
10. Define Human Oversight and Decision Authority
11. Version and Re-evaluate Material Changes

**Layer 3 — Operational and Ecosystem: how an agent should be shared and governed**

12. Assign Clear Stewardship and Accountability
13. Publish Standardized Agent Documentation
14. Preserve Attribution, Provenance, and Scientific Lineage
15. Make Scientific Agents Discoverable, Versioned, and Citable
16. Monitor Supported Agents After Release
17. Govern Changes, Contributions, Deprecation, and Retirement

## Feedback

Comment and discussion are welcome:

- **Discussions** — open questions, disagreement with framing, missing norms, domain-specific experience
- **Issues** — concrete proposed edits to norm text

Norm numbers (N1–N17) are stable identifiers. Cite them as, for example, *TRUST-17 N7*.

## Citation

Ramachandran, R., Jha, N., Gebre, S., & Bugbee, K. (2026). TRUST-17: Proposal for 17 Community Norms for Trustworthy AI Agents in Science. Zenodo. https://doi.org/10.5281/zenodo.22820729


## Initial Authors
Rahul Ramachandran, Nidhi Jha, Samrawit Gebre, Kaylin Bugbee

## Contributions
Participants - 2026 Open Source Science Data Repositories Meeting, Arlington, VA. Sept 1-3, 2026

## License

<!-- CC BY 4.0 is a common choice for a document of this kind. -->
