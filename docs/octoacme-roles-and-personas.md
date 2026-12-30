# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Sponsor / Executive Owner

### Role Summary
The Sponsor / Executive Owner authorizes major scope, investment, and strategic decisions. They provide business direction and resolve high-impact escalations that exceed the delivery team's authority.

### Responsibilities
- Confirm that the project remains aligned with strategic goals
- Approve major scope, funding, and investment changes
- Resolve cross-functional or business-impacting escalations
- Champion organizational alignment and stakeholder support

### Goals
- Protect strategic value and responsible investment
- Make timely decisions on material trade-offs
- Ensure the project has clear executive sponsorship

### Typical Communication
- Milestone and investment reviews
- Executive summaries of risk, impact, and decisions needed
- Direct escalation discussions with the Project Manager

### Interactions with Existing Roles
- Works with the Project Manager on delivery health, major risks, and escalation options.
- Works with the Product Manager on business outcomes, prioritization, and strategic trade-offs.
- Provides decision context for Developers and QA/Testing and stays informed through project stakeholder updates.

### Key Decision or Escalation Responsibility
The Sponsor owns approval of major scope, investment, and strategic changes. Delivery teams escalate business-impacting risks and unresolved cross-organizational decisions to the Sponsor.

---

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master / Delivery Facilitator improves team flow and effective delivery practices. They facilitate ceremonies, remove team-level impediments, and help the team inspect and adapt.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and team agreements
- Identify and remove team-level delivery impediments
- Coach the team on sustainable pace, flow, and continuous improvement
- Make sprint health and impediment trends visible

### Goals
- Improve predictability and flow
- Reduce avoidable team friction and unplanned work
- Build a self-organizing, psychologically safe delivery team

### Typical Communication
- Daily standups and sprint ceremonies
- Impediment and flow reviews
- Retrospective action follow-up

### Interactions with Existing Roles
- Partners with the Project Manager on delivery risks, dependencies, and impediment escalation.
- Works with Developers and QA/Testing to improve sprint readiness, feedback loops, and predictable execution.
- Supports the Product Manager by keeping backlog discussions and acceptance decisions focused and timely.

### Key Decision or Escalation Responsibility
The facilitator owns team process health and resolves impediments within the team. Product, scope, or cross-team decisions remain with the Product Manager or Project Manager and are escalated through the team and stakeholder agreements.

---

## UX Researcher / Designer

### Role Summary
The UX Researcher / Designer discovers customer needs and turns them into usable, accessible experiences. They combine user research, interaction design, and visual guidance with delivery realities.

### Responsibilities
- Plan and conduct user research and usability evaluations
- Create flows, prototypes, interaction specifications, and accessible designs
- Define UX acceptance considerations and usability risks
- Incorporate research findings and feedback into iterative design

### Goals
- Improve usability, accessibility, and customer value
- Reduce rework caused by unclear or unvalidated experience decisions
- Create testable design expectations

### Typical Communication
- Discovery sessions and design reviews
- Usability test readouts
- Annotated designs and acceptance notes

### Interactions with Existing Roles
- Works with the Product Manager to translate customer needs into requirements and validated outcomes.
- Collaborates with Developers on feasible implementation and with QA/Testing on usability, accessibility, and experience acceptance criteria.
- Shares customer insights and design risks with the Project Manager and relevant Stakeholders.

### Key Decision or Escalation Responsibility
The UX role owns research methods, interaction design recommendations, and accessibility guidance. Conflicting scope or priority decisions are escalated to the Product Manager, with delivery impacts coordinated by the Project Manager.

---

## Business Analyst

### Role Summary
The Business Analyst elicits and clarifies business requirements, models processes, and identifies dependencies, exceptions, and edge cases. The role connects business context to actionable delivery work.

### Responsibilities
- Capture and validate business rules and process flows
- Clarify requirements, assumptions, dependencies, and edge cases
- Maintain traceability from outcomes and requirements to testable scenarios
- Support workshops and requirement reviews

### Goals
- Reduce ambiguity in requirements
- Improve alignment between business needs and delivered behavior
- Surface cross-system and process dependencies early

### Typical Communication
- Requirements and process workshops
- Backlog refinement and dependency reviews
- Scenario, acceptance, and exception documentation

### Interactions with Existing Roles
- Works with the Product Manager to clarify scope, outcomes, and requirements.
- Partners with the Project Manager on dependency mapping, planning inputs, and cross-team impacts.
- Provides testable scenarios to QA/Testing and Developers and helps UX clarify process and customer expectations.

### Key Decision or Escalation Responsibility
The Business Analyst clarifies requirements but does not own product priority or final scope. Ambiguous or conflicting decisions are returned to the Product Manager, while delivery and dependency impacts are managed with the Project Manager.

---

## DevOps / Platform Engineer

### Role Summary
The DevOps / Platform Engineer enables reliable CI/CD, environment provisioning, deployment automation, observability, and operational readiness across the delivery lifecycle.

### Responsibilities
- Build and maintain delivery pipelines and reusable environments
- Automate deployments, rollback capabilities, and infrastructure provisioning
- Establish observability and operational health signals
- Document runbooks and operational readiness requirements

### Goals
- Make releases repeatable, reversible, and observable
- Reduce environment and deployment variability
- Improve operational reliability and recovery time

### Typical Communication
- Pipeline and environment reviews
- Release and rollback planning
- Operational dashboards and incident readiness updates

### Interactions with Existing Roles
- Partners with Developers on implementation quality and production operability.
- Works with QA/Testing to provide stable test environments and release smoke-test support.
- Coordinates with the Project Manager on release plans and operational dependencies and reports significant operational risks to the Sponsor.

### Key Decision or Escalation Responsibility
The platform role owns delivery infrastructure and operational readiness recommendations. It escalates release-blocking reliability, environment, or observability concerns to the Project Manager and, when business impact is significant, the Sponsor.

---

## Security Lead / Security Engineer

### Role Summary
The Security Lead / Security Engineer defines security requirements, guides threat modeling and reviews, and supports vulnerability and incident response.

### Responsibilities
- Define applicable security requirements and guardrails
- Facilitate threat modeling and security design reviews
- Review vulnerabilities, mitigations, and release risk
- Provide incident response and security escalation guidance

### Goals
- Reduce security risk without blocking valid delivery work
- Make security acceptance criteria explicit
- Improve vulnerability detection and incident readiness

### Typical Communication
- Threat-model and security review sessions
- Vulnerability and risk reports
- Incident and remediation updates

### Interactions with Existing Roles
- Coordinates with Developers and DevOps / Platform Engineers during design, implementation, and release.
- Works with QA/Testing to define and validate security-focused acceptance criteria.
- Partners with the Project Manager on security risks and escalates material exposure or unresolved release risk to the Sponsor.

### Key Decision or Escalation Responsibility
The security role determines whether work meets agreed security requirements and recommends risk acceptance or remediation. The Sponsor or designated risk owner makes business risk-acceptance decisions when policy permits.

---

## Data / Analytics Specialist

### Role Summary
The Data / Analytics Specialist defines measurement plans, instruments features, analyzes adoption and outcomes, and identifies data quality and privacy risks.

### Responsibilities
- Define analytics events, data quality checks, and measurement plans
- Validate instrumentation with implementation and test plans
- Analyze adoption, usage, and outcome metrics
- Identify data gaps, bias, and interpretation limitations

### Goals
- Provide trustworthy, actionable evidence
- Connect feature delivery to measurable outcomes
- Detect data quality and instrumentation problems early

### Typical Communication
- Metrics and measurement planning
- Dashboard and experiment readouts
- Data quality and instrumentation reviews

### Interactions with Existing Roles
- Partners with the Product Manager to refine success metrics and evaluate outcomes.
- Works with Developers on event instrumentation and with QA/Testing on event and data validation.
- Gives the Project Manager evidence for reporting and highlights material data risks for follow-up.

### Key Decision or Escalation Responsibility
The analytics role owns measurement validity and data-quality findings. Product metric definitions and prioritization remain with the Product Manager; unresolved privacy, compliance, or integrity risks escalate through the Project Manager and relevant governance roles.

---

## Support / Customer Success Representative

### Role Summary
The Support / Customer Success Representative represents customer operations and recurring feedback. They prepare support teams for releases and communicate known issues and mitigations.

### Responsibilities
- Collect and summarize recurring customer feedback and support trends
- Prepare knowledge base, support scripts, and release readiness materials
- Surface known issues, workarounds, and customer impact
- Validate support scenarios and stakeholder communications

### Goals
- Improve customer readiness and issue resolution
- Reduce avoidable support demand and release surprises
- Bring recurring customer needs into product planning

### Typical Communication
- Customer feedback reviews
- Release readiness and known-issue briefings
- Support and stakeholder updates

### Interactions with Existing Roles
- Works with the Product Manager to communicate customer needs and feedback patterns.
- Partners with QA/Testing on support scenarios and known-issue validation.
- Coordinates with the Project Manager on release readiness and stakeholder communication and provides the Sponsor and other Stakeholders with customer-impact context.

### Key Decision or Escalation Responsibility
The representative owns support readiness and accurate communication of known issues. Product treatment of customer needs belongs to the Product Manager, while release-impact and customer-risk escalations are coordinated by the Project Manager.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

