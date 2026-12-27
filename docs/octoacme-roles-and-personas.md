# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Assign roles according to the project's size and needs; in smaller projects, one person may hold multiple roles, but ownership and decision-making responsibilities should remain explicit.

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

## Business Analysts

### Role Summary
Business Analysts clarify business needs and translate them into clear, traceable requirements and workflows for delivery teams.

### Responsibilities
- Elicit and document requirements, workflows, constraints, and edge cases
- Maintain traceability between stakeholder needs, backlog items, and acceptance criteria
- Identify process gaps, dependencies, and unresolved questions
- Support scope clarification and assess the impact of proposed changes

### Interactions with Existing Roles
- Partner with Product Managers to refine outcomes, requirements, and backlog priorities
- Work with stakeholders to understand needs and validate proposed workflows
- Collaborate with Developers and QA Leads to make requirements implementable and testable
- Coordinate with Project Managers to surface dependencies and keep decisions documented

### Typical Artifacts and Touchpoints
Requirements, process maps, decision records, and backlog refinement sessions.

---

## Engineering / Technical Leads

### Role Summary
Engineering or Technical Leads guide technical design and engineering execution so that the solution is feasible, maintainable, and aligned with agreed standards.

### Responsibilities
- Lead architecture and design decisions and document significant trade-offs
- Support estimation, sequencing, and technical dependency planning
- Identify technical risks and propose mitigations
- Promote engineering standards, code quality, and appropriate testability

### Interactions with Existing Roles
- Advise Product Managers and Project Managers on feasibility, cost, risk, and delivery trade-offs
- Coordinate Developers on implementation approach, design reviews, and technical dependencies
- Collaborate with QA Leads on testability and with Security Leads and Operations Leads on controls and reliability
- Explain technical decisions and impacts to stakeholders when needed

### Typical Artifacts and Touchpoints
Technical designs, estimates, architecture decisions, and engineering risk reviews.

---

## QA Leads / Test Managers

### Role Summary
QA Leads or Test Managers coordinate quality planning and provide evidence that the solution meets acceptance criteria and is ready for release.

### Responsibilities
- Define a proportionate test strategy and coordinate test coverage
- Validate acceptance criteria and identify quality gaps early
- Track defects, quality risks, and readiness recommendations
- Coordinate integration, regression, smoke, and manual acceptance testing as appropriate

### Interactions with Existing Roles
- Work with Product Managers and Business Analysts to make acceptance criteria clear and verifiable
- Collaborate with Developers and Engineering Leads on testability, defect triage, and prevention
- Coordinate quality gates and test timing with Project Managers and Release Managers
- Consult Security Leads and Operations Leads on specialized security and operational checks

### Typical Artifacts and Touchpoints
Test plans, test results, defect records, and quality-readiness updates.

---

## Security Leads

### Role Summary
Security Leads ensure security requirements and risks are considered throughout the project, with deeper involvement for security-sensitive work.

### Responsibilities
- Define or clarify security requirements and applicable controls
- Coordinate threat and risk reviews and track mitigations
- Advise on secure design, implementation, and verification
- Ensure security risks and incident-readiness needs are escalated through the appropriate channels

### Interactions with Existing Roles
- Advise Product Managers on security-related product and risk trade-offs
- Partner with Engineering Leads and Developers on secure design and implementation
- Coordinate security testing with QA Leads and operational controls with Operations Leads
- Work with Project Managers to track mitigations and escalate unresolved risks; involve the Security on-call or incident process when required

### Typical Artifacts and Touchpoints
Security requirements, risk and mitigation records, review findings, and incident-readiness plans.

---

## Operations / Site Reliability Leads

### Role Summary
Operations or Site Reliability Leads prepare services and teams to operate and support a solution reliably in production.

### Responsibilities
- Define operational readiness needs, observability, service-level expectations, and on-call readiness
- Review capacity, resilience, backup, and recovery considerations
- Coordinate production handoff and operational verification
- Contribute to incident response readiness and post-incident learning

### Interactions with Existing Roles
- Partner with Developers and Engineering Leads on reliability requirements and operational design
- Coordinate deployment safety and post-release verification with Release Managers
- Work with Project Managers to surface operational risks, dependencies, and readiness milestones
- Collaborate with QA and Security Leads on resilience, security, and operational testing

### Typical Artifacts and Touchpoints
Runbooks, monitoring and alerting plans, readiness checks, and operational handoff notes.

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and execution across teams, helping deliver changes safely and communicate their status.

### Responsibilities
- Coordinate release scope, schedule, readiness checks, and required approvals
- Confirm acceptance, CI, security, and operational prerequisites are addressed
- Maintain release notes and rollback or mitigation plans
- Coordinate deployment verification and communicate release status

### Interactions with Existing Roles
- Align timelines and dependencies with Project Managers and release scope with Product Managers
- Coordinate release candidate readiness with Developers and Engineering Leads
- Confirm test evidence with QA Leads and production readiness with Operations Leads
- Coordinate stakeholder announcements with Change and Communications Leads and known-issue guidance with Support Leads

### Typical Artifacts and Touchpoints
Release plans, checklists, notes, rollback plans, and go/no-go readiness reviews.

---

## Change and Communications Leads

### Role Summary
Change and Communications Leads prepare affected audiences for a change and coordinate clear, timely communication about its impact.

### Responsibilities
- Identify affected stakeholder groups, communication needs, and adoption impacts
- Plan communications, enablement, and training where needed
- Coordinate timing and content for project and release updates
- Gather adoption feedback and surface change-readiness concerns

### Interactions with Existing Roles
- Align change impact and customer-facing messages with Product Managers and stakeholders
- Coordinate communication schedules with Project Managers and Release Managers
- Work with Support Leads on FAQs, enablement, and known-issue messaging
- Ask Developers and Operations Leads to validate technical and service details before publication

### Typical Artifacts and Touchpoints
Stakeholder communication plans, training materials, FAQs, and adoption updates.

---

## Support / Customer Success Leads

### Role Summary
Support or Customer Success Leads represent customer-facing readiness and bring support experience and customer feedback into project decisions.

### Responsibilities
- Identify customer impact, support needs, and likely questions or known issues
- Prepare support teams with release information, documentation, and escalation paths
- Share recurring customer feedback and operational patterns
- Feed customer impact and support trends into improvement and backlog discussions

### Interactions with Existing Roles
- Provide customer context and feedback to Product Managers and stakeholders
- Coordinate readiness, FAQs, and known-issue communications with Change and Communications Leads and Release Managers
- Work with Project Managers to include support readiness in plans and milestones
- Route reproducible issues and technical feedback to Developers and Operations Leads

### Typical Artifacts and Touchpoints
Support-readiness checklists, FAQs, customer feedback summaries, and escalation guidance.

---

## Sponsors / Executive Decision-Makers

### Role Summary
Sponsors or executive decision-makers provide strategic direction and resolve decisions that exceed the authority or capacity of the delivery team.

### Responsibilities
- Confirm strategic alignment and provide executive sponsorship
- Make or secure decisions on major scope, funding, or priority changes
- Resolve organizational barriers and business-impacting conflicts
- Review escalated risks and confirm the appropriate business response

### Interactions with Existing Roles
- Receive milestone, decision, and risk escalations from Project Managers
- Align outcomes and priority trade-offs with Product Managers
- Consult relevant stakeholders and delivery leads before major decisions
- Communicate or secure executive-level decisions so delivery teams can act on them

### Typical Artifacts and Touchpoints
Project charter or one-pager approvals, major decision records, and sponsor-level status reviews.

---

## Responsibility and Accountability Guide

The table identifies a typical accountable lead for each activity and the roles that should contribute. Adjust it to project scope and governance, while keeping one clearly identified accountable owner for each decision or deliverable.

| Activity | Accountable lead | Key collaborators |
| --- | --- | --- |
| Define outcomes and success measures | Product Manager | Sponsor, stakeholders, Business Analyst |
| Clarify requirements and acceptance criteria | Product Manager | Business Analyst, stakeholders, Developers, QA Lead |
| Plan scope, timeline, dependencies, and status | Project Manager | Product Manager, Engineering Lead, Business Analyst, delivery roles |
| Set technical approach and manage engineering risks | Engineering Lead | Developers, Security Lead, Operations Lead, Product Manager |
| Implement and maintain the solution | Developers | Engineering Lead, Product Manager, QA Lead |
| Plan and report quality verification | QA Lead | Developers, Product Manager, Business Analyst, Security Lead |
| Coordinate release readiness and deployment | Release Manager | Project Manager, Developers, QA Lead, Operations Lead, Security Lead |
| Confirm production operations and handoff | Operations Lead | Developers, Engineering Lead, Release Manager, Support Lead |
| Prepare stakeholder and customer communications | Change and Communications Lead | Project Manager, Product Manager, Release Manager, Support Lead |
| Prepare support and customer-success readiness | Support Lead | Product Manager, Change and Communications Lead, Release Manager, Operations Lead |
| Resolve escalated strategic or funding decisions | Sponsor | Project Manager, Product Manager, relevant stakeholders and leads |
| Facilitate retrospectives and track follow-up actions | Project Manager | Product Manager, Developers, QA Lead, Operations Lead, Support Lead |

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
