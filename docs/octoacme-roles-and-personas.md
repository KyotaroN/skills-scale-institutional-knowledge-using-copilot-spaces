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

## Release Manager / Release Coordinator

### Role Summary
The Release Manager coordinates release readiness and execution across the teams delivering a change.

### Responsibilities
- Confirm release scope, timing, prerequisites, rollback plans, and deployment windows
- Coordinate go/no-go decisions with the Project Manager and accountable technical and quality leads
- Verify that release notes, support communications, monitoring, and post-deployment checks are ready
- Track release risks and escalate blocked dependencies

### Goals
- Deliver predictable, reversible releases with minimal customer disruption
- Keep stakeholders informed of readiness, timing, and exceptions

### Typical Communication
- Release readiness reviews and deployment checklists
- Release plans, rollback plans, and stakeholder announcements
- Post-deployment verification and release retrospectives

### Interactions with Existing Roles
- Works with **Project Managers** to align schedules, dependencies, risks, and stakeholder communications.
- Works with **Developers** and the **Technical Lead** to confirm deployment steps and rollback readiness.
- Works with **Quality Leads** and **QA/Testing** to confirm quality gates and smoke-test coverage.
- Works with **Customer Success / Support**, **Product Managers**, and stakeholders to prepare launch communications and known-issue messaging.

---

## Quality Lead / Test Engineering Lead

### Role Summary
The Quality Lead owns the test strategy and advises the team on the evidence needed to release safely.

### Responsibilities
- Define unit, integration, end-to-end, accessibility, performance, and security test approaches
- Prioritize test automation and establish objective release quality gates
- Validate that acceptance criteria are testable and that results are visible to the delivery team
- Identify quality risks and recommend mitigations

### Goals
- Prevent defects from reaching customers
- Build fast, reliable confidence in release decisions

### Typical Communication
- Test plans and quality-risk reviews
- Automated test and CI status
- Acceptance sign-off and defect triage

### Interactions with Existing Roles
- Partners with **Developers** on testability, fixtures, automated coverage, and defect resolution.
- Partners with **Product Managers** to translate acceptance criteria into observable quality checks.
- Advises **Project Managers** on test readiness, unresolved defects, and release risk.
- Works with the **Security Lead** on security testing and with the **Release Manager** on quality gates.

---

## UX / Design Lead

### Role Summary
The UX / Design Lead represents users in product discovery and delivery, ensuring solutions are usable, accessible, and consistent.

### Responsibilities
- Lead user research, journey mapping, information architecture, and interaction design
- Maintain design standards and accessibility expectations
- Validate prototypes and usability feedback before and after implementation
- Resolve design trade-offs with technical and product constraints

### Goals
- Improve usability, accessibility, and experience consistency
- Ensure the delivered solution reflects validated customer needs

### Typical Communication
- Design critiques and usability reviews
- User flows, wireframes, prototypes, and design specifications
- Accessibility and acceptance criteria reviews

### Interactions with Existing Roles
- Works with **Product Managers** to connect customer problems and success metrics to design decisions.
- Works with **Developers** and the **Technical Lead** on feasibility, implementation fidelity, and technical constraints.
- Works with **Quality Leads** and **QA/Testing** to define and validate usability and accessibility acceptance criteria.
- Presents usability findings to **Project Managers** and stakeholders as delivery risks or decisions.

---

## Technical Lead / Engineering Manager

### Role Summary
The Technical Lead provides technical direction and engineering accountability across architecture, delivery, and operational readiness.

### Responsibilities
- Set technical direction and approve high-impact architecture or integration decisions
- Support estimates, capacity planning, and sequencing of technical work
- Identify engineering risks, dependencies, and observability needs
- Coach Developers and align implementation with standards and maintainability goals

### Goals
- Deliver maintainable, scalable, and observable solutions
- Make technical trade-offs explicit and time-bound

### Typical Communication
- Architecture and design reviews
- Technical estimates and dependency maps
- Engineering risk and incident reviews

### Interactions with Existing Roles
- Partners with **Developers** on implementation approaches, code reviews, and operational quality.
- Partners with **Project Managers** to surface estimates, dependencies, risks, and capacity constraints.
- Partners with **Product Managers** on feasibility, scope trade-offs, and measurable technical outcomes.
- Coordinates with the **Quality Lead**, **Security Lead**, and **Release Manager** on delivery readiness.

---

## Security Lead

### Role Summary
The Security Lead owns security guidance for the project and ensures security risks are identified and addressed.

### Responsibilities
- Define applicable security requirements and threat-model high-risk changes
- Coordinate security reviews, testing, vulnerability triage, and mitigations
- Define escalation procedures for security incidents and suspected exposure
- Maintain the security implications documented in the risk register

### Goals
- Reduce the likelihood and impact of security vulnerabilities
- Ensure security issues have clear owners, severity, and remediation timelines

### Typical Communication
- Threat models and security reviews
- Vulnerability findings and remediation plans
- Security incident updates and retrospectives

### Interactions with Existing Roles
- Advises **Developers** and the **Technical Lead** on secure design and implementation.
- Works with **Quality Leads** and **QA/Testing** to plan security tests and validate fixes.
- Works with **Project Managers** to track remediation and escalated security dependencies.
- Coordinates with the **Release Manager** on release gates and with stakeholders or incident responders on urgent exposure.

---

## Customer Success / Support Lead

### Role Summary
The Customer Success / Support Lead represents customer readiness and operational support needs throughout delivery.

### Responsibilities
- Gather customer feedback, recurring issues, support impact, and launch readiness needs
- Coordinate training, documentation, support routing, and known-issue communications
- Help triage customer-reported incidents and provide operational context
- Track whether the delivered solution meets adoption and support expectations

### Goals
- Improve customer adoption and supportability
- Reduce time to diagnose and resolve customer-impacting issues

### Typical Communication
- Customer feedback summaries and support readiness reviews
- Launch materials, known-issue updates, and incident communications
- Adoption and support metrics

### Interactions with Existing Roles
- Shares customer needs and feedback with **Product Managers** and stakeholders.
- Works with **Project Managers** on rollout timing, operational dependencies, and escalation.
- Works with **Developers**, **Quality Leads**, and **QA/Testing** to improve reproduction data and validate fixes.
- Coordinates release communications with the **Release Manager**.

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead ensures project decisions and outcomes are supported by reliable measurement.

### Responsibilities
- Define success metrics, instrumentation requirements, and reporting plans
- Review experiment and A/B test design when applicable
- Validate metric definitions, data quality, and reporting reliability
- Communicate findings and outcome trends to delivery and stakeholder teams

### Goals
- Create trustworthy evidence of customer and business impact
- Help teams learn quickly and make data-informed decisions

### Typical Communication
- Metrics plans and experiment designs
- Instrumentation and dashboard reviews
- Outcome reports and retrospective follow-up

### Interactions with Existing Roles
- Partners with **Product Managers** to define success metrics and interpret outcomes.
- Works with **Developers** and the **Technical Lead** on event instrumentation and observability.
- Works with **Quality Leads** and **QA/Testing** to validate telemetry and data quality.
- Provides evidence to **Project Managers** and stakeholders for decisions, risks, and retrospectives.

---

## Cross-Role Accountability

The following examples clarify the primary accountable role and the key collaborators for common delivery activities:

| Activity | Primary accountability | Key collaborators |
| --- | --- | --- |
| Backlog and acceptance criteria | Product Manager | Project Manager, Developers, UX / Design Lead, Quality Lead |
| Architecture and implementation approach | Technical Lead | Developers, Product Manager, Security Lead |
| Usability and accessibility | UX / Design Lead | Product Manager, Developers, Quality Lead |
| Test strategy and quality gates | Quality Lead | Developers, QA/Testing, Project Manager |
| Security risk and remediation | Security Lead | Technical Lead, Developers, Quality Lead |
| Release readiness and deployment | Release Manager | Project Manager, Technical Lead, Quality Lead, Support |
| Customer readiness and support | Customer Success / Support Lead | Product Manager, Release Manager, Developers |
| Success measurement and reporting | Data / Analytics Lead | Product Manager, Developers, stakeholders |
| General incident coordination | Project Manager | Technical Lead, Release Manager, Customer Support |
| Technical incident command | Technical Lead | Developers, Project Manager, Support |
| Security incident command | Security Lead | Technical Lead, Project Manager, Security on-call |
| Retrospective actions | Project Manager | Delivery team, all accountable role owners |

### Decision and Escalation Boundaries

- **Release go/no-go:** the Release Manager coordinates the readiness review and recommends go or no-go. The Project Manager and accountable Technical, Quality, Security, and Product leads resolve known blockers; unresolved release-risk disputes escalate to the Product Manager and Sponsor.
- **Architecture decisions:** the Technical Lead owns technical direction and approves implementation approaches. The Product Manager owns scope and outcome trade-offs; the team escalates unresolved technical-versus-schedule conflicts to the Project Manager and Product Manager.
- **Quality gates:** the Quality Lead recommends whether acceptance and test evidence meet the agreed threshold. The Project Manager and Release Manager account for the release decision, and unresolved quality exceptions require explicit approval from the Product Manager and the accountable technical lead.
- **Security decisions:** the Security Lead owns security severity and remediation recommendations. Risk acceptance that changes documented security requirements escalates to the Project Manager, Product Manager, and Sponsor according to organizational security policy.
- **General incidents:** the Project Manager coordinates communications and status; the Technical Lead directs technical recovery, and the Customer Success / Support Lead coordinates customer-facing support. They escalate sustained or business-impacting issues through the PM and Product Lead/Sponsor path.
- **Security incidents:** the Security Lead directs security response and coordinates the Security on-call process. The Technical Lead directs technical containment and recovery, while the Project Manager coordinates stakeholder communications and broader escalation.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

