# Problem/User/Domain Breakdown: Company Simulation Skill System

---

## Idea Summary

Build a system of Claude Code skills that simulates and runs a company. Each department (CEO, RevOps, HR, Marketing, Sales, Service, Support) is represented by a dedicated skill with its own persistent documentation folder. The CEO skill provides strategic oversight. HR identifies gaps and creates new skills. The entire system runs inside Claude Code with zero additional infrastructure.

---

## Dimension 1: Problem Space

**Statement:** Managing a company involves coordinating many specialized functions that each require domain expertise, produce documentation, and need oversight. Current AI assistants treat all tasks uniformly -- there is no persistent organizational structure, no departmental memory, and no way to simulate how a company operates with specialized roles and handoffs.

**Premise Verdict:** The problem is real but the framing needs adjustment. Solopreneurs experience this as "wearing too many hats" and "context lost between tools," not as "missing departmental AI." The pain is diffuse and chronic (28% of workday on email, 30% on document management, 44+ hours/year lost to tool switching) rather than acute. **[HIGH]** [Source: user-sentiment.md]

**Research Questions Answered:**
1. Existing multi-agent frameworks (CrewAI, AutoGen, LangGraph) handle multi-role simulation through role-based agents, but none offer pre-built business department templates **[HIGH]**
2. The primary pain point is context loss between tools, not lack of specialization per se -- solopreneurs want AI that remembers their business context **[HIGH]**
3. Companies currently use AI as one-off task tools (ChatGPT for drafting, Canva for design) with manual coordination between them **[HIGH]**
4. "AI employee" products (Sintra, Lindy, Artisan) exist but are disappointing -- siloed helpers that cannot communicate **[HIGH]**
5. Strong demand for persistent departmental knowledge: Arvid Kahl and Francesca Tabor independently built this exact pattern manually **[HIGH]**

---

## Dimension 2: Target Users

**Statement:** Primary users are solopreneurs and small business owners (41.8M in the US, contributing $1.3T to the economy). Secondary users are solo consultants and agencies. Tertiary users are educators and business students.

**Premise Verdict:** The primary user segment is validated by spending behavior (40K Sintra customers, Lindy users). The most promising sub-segment is non-technical solopreneurs earning $100K-$300K who are too sophisticated for basic ChatGPT but cannot use Python-based frameworks. **[HIGH]** [Source: user-sentiment.md]

**Key Findings:**
- Solopreneurs cobble together ChatGPT + Canva + Buffer + CRM + QuickBooks + Notion + Zapier, losing context at every boundary **[HIGH]**
- Willingness to pay: $50-100/month proven by Sintra and Lindy customers; $250-1,000/month total AI tool stack budget **[HIGH]**
- "Virtual COO" products exist but are either too expensive (Sierra at $150K+/year), too unreliable (Lindy at 2.4/5 Trustpilot), or too narrow (Artisan does only outbound sales) **[HIGH]**
- 52% of solopreneurs report burnout annually; 1 in 5 work 50+ hours/week **[MEDIUM]**
- Consultant/agency segment is under-researched but potentially high-value (different WTP, need for white-labeling) **[LOW]** [Source: review-report.md]

---

## Dimension 3: Domain and Field

**Statement:** This sits at the intersection of AI agent orchestration, business process management, company simulation, and the Claude Code skills ecosystem.

**Premise Verdict:** The domain intersection is confirmed as fertile ground. The Claude Code skills ecosystem (192+ community skills, Agent Skills open standard adopted by 30+ tools) provides the implementation platform. Multi-agent frameworks (CrewAI, LangGraph) provide architectural patterns. But the key insight is that no new framework is needed -- Claude Code already has all the primitives. **[HIGH]** [Source: state-of-art.md, technical-foundations.md]

**Key Findings:**
- Multi-agent frameworks are mature but require Python development expertise and separate infrastructure **[HIGH]**
- ERP systems validate departmental decomposition but also warn: 50%+ of ERP implementations exceed budget, and the complexity is in organizational mapping, not technology **[MEDIUM]** [Source: contrarian-timing.md]
- Business simulation games (SimCompany, Virtonomics) model company operations but for entertainment, not operational use **[LOW]**
- The Agent Skills open standard ensures portability across 30+ tools (Cursor, VS Code, Gemini CLI, etc.) **[HIGH]**
- BPMN and business process modeling standards inform skill design but may over-formalize what solopreneurs need **[LOW]**

---

## Dimension 4: Adjacent Domains

**Key Analogies with Verdicts:**

| Adjacent Domain | What Transfers | What Does NOT Transfer | Confidence |
|----------------|---------------|----------------------|------------|
| **RPA (Zapier, UiPath)** | Trigger-action workflow patterns; integration ecosystem model | Brittle automation ("digital house of cards"); no persistent context | **[HIGH]** |
| **Digital Twins** | Virtual replicas of organizational processes; compounding data value | Requires real-time data feeds; manufacturing focus | **[LOW]** |
| **Franchise Manuals** | Standardized playbooks enable non-experts to operate complex businesses; 90% success rate | Assumes stable, proven business model; manuals written by experts over years | **[HIGH]** |
| **Military C2** | "Mission command" validates CEO-as-auditor; centralized planning, decentralized execution | Requires real-time sensor data; years of training before autonomous operation | **[MEDIUM]** |
| **Microservices** | Loose coupling via defined interfaces; autonomous teams own their domain | "Distributed monolith" anti-pattern if you decompose too aggressively; Conway's Law runs in reverse for solopreneurs | **[HIGH]** |
| **Knowledge Management** | Persistent documentation as competitive advantage; context flywheel | Vector databases overengineer what files do simply; adoption requires ongoing discipline | **[MEDIUM]** |

---

## Dimension 5: Assumed Solution Direction

**Original Assumption:** A Claude Code skill per department, each with a dedicated folder, CEO oversight, and HR meta-capability to create new skills.

**Final Verdict:** The assumption is directionally correct but needs significant refinement:

| Assumption | Status | Refinement |
|-----------|--------|------------|
| One skill per department | **Reframe** | Use "business function" or "specialist" language, not "department." Start with 3, not 7. |
| Dedicated folder per department | **Confirmed** | Strongest feature. The compounding knowledge base IS the product. |
| CEO hierarchical oversight | **Challenged** | CEO as periodic auditor, not real-time coordinator. Hub-and-spoke with cross-links, not strict tree. |
| HR generates new skills | **Defer** | Technically feasible, quality-unvalidated, security risk (36% of human skills have flaws). Let HR recommend, not auto-generate. |
| Company simulation as framing | **Reframe** | "AI-powered business operating playbook" or "compounding business knowledge base." Not "company simulation." |

**Alternative Framings Explored:**

1. **Workflow-based (not department-based):** Organize by processes (lead-to-close, idea-to-publish) instead of departments. Matches how solopreneurs think but loses the persistent-context-per-function advantage. Scored 14/20 vs. 17/20 for knowledge base approach. **[MEDIUM]**

2. **Documentation-first (agents second):** The knowledge base IS the product; skills are just curators. This reframing emerged from the evidence and is the recommended direction. Scored 17/20. **[HIGH]**

3. **Diagnostic entry point:** Start with one skill that interviews the user, identifies highest-ROI automation opportunities, then generates custom skills. Most differentiated but depends on unproven skill generation quality. Scored 15/20. **[MEDIUM]**

4. **Simulation sandbox:** Use department agents for scenario planning ("what if we lose our biggest client?") rather than operations. Novel and low-risk but requires accumulated context to be useful. Scored 13/20. **[LOW]**

---

## Final Premises with Verdicts

| # | Premise | Verdict | Action |
|---|---------|---------|--------|
| 1 | Solopreneurs need departmentalized AI | **PARTIALLY CONFIRMED** | Reframe as "business functions" not "departments" |
| 2 | Claude Code supports inter-skill communication | **CONFIRMED** | Build on shared filesystem + CLAUDE.md + subagents |
| 3 | Folder-based docs compound value | **STRONGLY CONFIRMED** | Make this the core value proposition |
| 4 | CEO-department hierarchy is right model | **CHALLENGED** | Use CEO as periodic auditor with lateral department communication |
| 5 | HR can generate skills dynamically | **DEFER** | Ship with human-authored skills; HR recommends, doesn't generate |
| 6 | People will use this for real operations | **INCONCLUSIVE** | Validate with narrowest wedge before assuming production use |
| 7* | Users will invest setup time | **UNTESTED** | Implicit premise identified by reviewer; needs validation |

*Premise 7 was identified during independent review as an implicit assumption that was never formally tested. [Source: review-report.md]
