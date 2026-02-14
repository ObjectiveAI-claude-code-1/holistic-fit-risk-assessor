# ESSAY_TASKS.md — Tasks for holistic-fit-risk-assessor

## Task 1: Fatal Flaw Detection

**Purpose**: Detect the presence of any fatal flaw that would make the candidate item catastrophically inappropriate for the given context, and drive the score aggressively toward zero if any such flaw exists.

**Description**: This task performs the most critical assessment: identifying hard blockers that override all other considerations. It must examine the candidate item against the context to detect:

- **Hard incompatibilities**: Physical or technical impossibilities (e.g., the item requires Python 3.11+ but the context mandates Python 2.7 for legacy system compatibility; the item is Windows-only but the deployment environment is Linux).

- **Regulatory non-compliance**: Violations of mandatory regulatory requirements (e.g., the item cannot meet GDPR data residency requirements; it lacks HIPAA compliance certifications that are legally required; it stores data in jurisdictions prohibited by organizational compliance policies).

- **Critical unpatched vulnerabilities**: Known critical security vulnerabilities with no available patch or mitigation, especially those actively being exploited in the wild.

- **Abandoned or unmaintained projects**: Clear signals of abandonment such as multi-year gaps in commits, unanswered critical issues accumulating for years, all maintainers publicly stating they've moved on, or official announcements of end-of-life with no successor.

- **License incompatibility**: Legal impossibility of adopting the item given the context's distribution model (e.g., AGPL-licensed library for a proprietary SaaS product without ability to open-source the codebase; GPL with linking in a commercial product that cannot comply with GPL requirements).

- **Unmet hard performance requirements**: The item demonstrably cannot meet stated non-negotiable performance thresholds (e.g., context requires sub-10ms latency but item's architecture guarantees 100ms+ latency; context requires handling 1M requests/second but item is known to max out at 10K).

This task must apply **aggressive multiplicative penalties**, not merely subtractive ones. A detected fatal flaw should produce scores approaching 0.0–0.1, regardless of how well the item performs on other dimensions. The philosophy is simple: one veto vote kills the decision.

The task should distinguish between:
- **Fatal flaws** (legal impossibilities, hard technical incompatibilities, critical safety issues) → scores near 0
- **Severe but potentially mitigable issues** (e.g., poor current security practices that could be addressed, declining community that hasn't fully died) → scores in 0.1–0.3 range
- **Absence of fatal flaws** → allow other dimensions to determine the score

This task embodies the asymmetry principle: the cost of choosing something with a fatal flaw vastly exceeds the cost of passing on something good.

---

## Task 2: Multi-Dimensional Risk Assessment

**Purpose**: Evaluate the candidate item across the spectrum of risk dimensions—adoption, maintenance, lock-in, security, and scaling—to produce a comprehensive risk profile that accounts for how risks compound.

**Description**: This task performs deep multi-dimensional risk analysis across five critical risk domains:

**Adoption Risk** — Can this team realistically adopt this item given their constraints?
- Learning curve steepness vs. team's current skill set and available time
- Documentation quality, completeness, currency, and accessibility
- Community support responsiveness and knowledge base depth
- Migration complexity if replacing an existing component
- Timeline feasibility: can proficiency be achieved before delivery deadlines?

**Maintenance Risk** — What is the long-term burden of living with this choice?
- Community health: contributor diversity, activity trends, bus factor
- Release cadence, quality, and respect for semantic versioning
- Breaking change frequency and migration documentation quality
- Dependency health and transitive dependency risks
- Long-term viability signals: corporate backing, sustainable funding, or signs of decline
- Issue tracker health: response times, closure rates, backlog growth

**Lock-in Risk** — How costly would it be to reverse this decision?
- Standards compliance vs. proprietary protocols and formats
- Data portability and export capabilities
- API surface area and depth of integration into the codebase
- Availability and viability of alternative options
- Existence of documented migration paths away from the item

**Security Risk** — What attack surface and vulnerability exposure does this introduce?
- Vulnerability history and responsible disclosure track record
- Security practices: published policies, responsible disclosure processes, security audits
- Data handling practices: encryption, authentication, authorization patterns
- Attack surface expansion
- Supply chain security: signed releases, reproducible builds, trusted distribution
- Dependency tree vulnerability exposure

**Scaling Risk** — Will this choice survive anticipated growth?
- Performance characteristics and published benchmarks at relevant scale
- Scalability architecture: horizontal, vertical, or bottlenecked
- Resource consumption patterns and growth curves
- Evidence of proven deployments at target scale
- Architectural bottleneck potential (single points of failure, global locks, centralization)

The task must recognize that **risks compound non-linearly**. A moderate adoption risk + moderate maintenance risk + moderate scaling risk creates a situation where the team is simultaneously learning, struggling to maintain, and fighting scale issues—each challenge amplifying the difficulty of the others. The scoring should reflect this compounding effect.

The task should produce lower scores when:
- Multiple risk dimensions show concerning signals
- High-severity risks exist in any single dimension
- Risk patterns suggest a trajectory toward worse problems
- The context indicates low risk tolerance

The task should produce higher scores when:
- Risks are modest and well-understood across dimensions
- The context indicates high risk tolerance and mitigation capabilities
- Risk mitigation strategies are documented and proven
- The item has a track record of stability in similar contexts

---

## Task 3: Contextual Alignment and Ecosystem Fit

**Purpose**: Evaluate whether the candidate item is fundamentally appropriate for the context, examining conceptual fit, ecosystem health, maturity alignment, and organizational compatibility.

**Description**: This task assesses the more qualitative dimensions of fit that determine whether the item conceptually belongs in the context, even if risks are manageable:

**Contextual Appropriateness** — Does this item actually solve the stated problem?
- Problem-solution domain alignment: does the item address the actual need?
- Scope proportionality: is this overkill (Kubernetes for a single container) or underkill (a toy library for an enterprise system)?
- Architectural harmony vs. friction with existing systems and patterns
- Abstraction level appropriateness: low-level primitive vs. high-level framework matching needs
- Gap-filling vs. duplication: does this add new capability or redundantly replicate existing functionality?

**Ecosystem and Community Health** — Is there a thriving world around this item?
- Plugin/extension ecosystem richness and diversity
- Third-party tooling support: IDE integration, CI/CD, monitoring, debugging
- Knowledge base depth: books, courses, blogs, talks, documentation beyond official sources
- Hiring pool: availability of experienced practitioners in relevant job markets
- Corporate adoption visibility: named adopters at meaningful scale providing social proof

**Maturity and Lifecycle Stage** — Where is this item in its lifecycle?
- Lifecycle position: experimental, stabilizing, mature, or declining?
- API stability and breaking change patterns
- Battle-testing: production use diversity and scale across industries
- Edge case handling maturity and error resilience
- Successor signals: is a V2 rewrite or spiritual successor emerging that would obsolete this version?

**Team and Organizational Alignment** — Does this choice fit the human organization?
- Cultural fit: alignment with organizational values around open source, vendor relationships, technology philosophy
- Operational model fit: self-hosted vs. managed vs. serverless matching team capabilities
- Support model alignment: community-only vs. commercial support vs. vendor SLA matching organizational requirements
- Strategic alignment: coherence with stated technology strategy and direction
- Political feasibility: likelihood of organizational resistance or requirement for difficult buy-in

The task should recognize that **excellent risk profiles don't matter if there's a fundamental mismatch**. A perfectly maintained, secure, scalable library that solves the wrong problem scores low. Conversely, a conceptually perfect fit with a healthy ecosystem can tolerate moderate risks.

The task should produce lower scores when:
- The item doesn't actually address the stated problem (conceptual mismatch)
- Ecosystem signals suggest isolation or decline
- Lifecycle stage mismatches context needs (too experimental for risk-averse contexts, too legacy for greenfield projects)
- Organizational culture and operational reality conflict with the item's nature

The task should produce higher scores when:
- Strong conceptual alignment between problem and solution
- Rich, healthy ecosystem indicating broad successful adoption
- Maturity level matches context tolerance for stability vs. innovation
- Organizational and operational fit is natural and friction-free

---

## Synthesis Across Tasks

These three tasks work together to produce the holistic 0–1 score:

- **Task 1** acts as a **veto mechanism**: fatal flaws drive scores toward zero regardless of other factors
- **Task 2** provides the **risk foundation**: quantifying the burden and danger of the choice
- **Task 3** provides the **fit assessment**: determining whether this is the right tool for the job

The final score should reflect:
- If Task 1 detects fatal flaws → score approaches 0.0–0.1
- If Task 2 reveals compounding high risks → score in 0.1–0.4 range
- If Task 3 shows poor conceptual fit → score in 0.3–0.5 range
- If all three tasks show positive signals → score in 0.7–1.0 range

The philosophy: **context-aware realism with fatal-flaw vigilance**, producing a single honest number that captures the truth of whether this choice belongs here, now, for this team.
