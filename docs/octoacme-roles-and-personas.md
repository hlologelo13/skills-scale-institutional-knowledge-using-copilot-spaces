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

## Executive Sponsors

### Role Summary
Executive sponsors provide senior-level backing and ensure an initiative remains aligned with organizational priorities and expected business outcomes.

### Responsibilities
- Confirm the initiative's strategic goals and intended business outcomes
- Advocate for appropriate funding, staffing, and organizational support
- Resolve escalated priority, scope, or resource decisions beyond the delivery team's authority
- Review progress and outcomes at agreed milestones

### Interactions with Existing Roles
- Align with the Product Manager on strategic objectives and success measures
- Partner with the Project Manager on escalations, resources, and milestone updates
- Provide context and decisions to stakeholders and the delivery team without directing day-to-day implementation

### When to Involve
Identify a sponsor for initiatives requiring cross-organizational decisions, significant resources, or senior-level accountability. Smaller efforts may not need a separate sponsor.

---

## Business Analysts

### Role Summary
Business analysts clarify business needs and translate them into requirements and workflows that the team can implement and validate.

### Responsibilities
- Elicit requirements and constraints from stakeholders and users
- Document business processes, requirements, and assumptions
- Help convert needs into clear, testable acceptance criteria
- Identify gaps, ambiguities, and requirement changes as work progresses

### Interactions with Existing Roles
- Work with the Product Manager to refine scope, priorities, and acceptance criteria
- Coordinate with the Project Manager to surface requirement dependencies and changes that affect plans
- Clarify requirements with developers and QA/testing so implementation and validation address the intended need
- Confirm stakeholder expectations and resolve open questions with the relevant decision-makers

### When to Involve
Use this role when requirements span multiple stakeholder groups, workflows are complex, or the team needs dedicated analysis. For smaller efforts, the Product Manager or another team member may perform this work.

---

## Technical Leads / Architects

### Role Summary
Technical leads and architects guide technical design and integration decisions so the solution is feasible, maintainable, and consistent with relevant architecture constraints.

### Responsibilities
- Guide technical design, interfaces, and integration choices
- Identify technical risks, constraints, and dependencies early
- Support developers with design decisions and technical problem-solving
- Consider reliability, security, performance, maintainability, and testability in technical trade-offs

### Interactions with Existing Roles
- Partner with developers on implementation approach, reviews, and technical risk mitigation
- Advise the Product Manager and Project Manager on feasibility, estimates, sequencing, and dependencies; product and delivery priorities remain with their respective owners
- Collaborate with QA/testing on testability and technical quality risks
- Explain material technical trade-offs to stakeholders in terms relevant to their decisions

### When to Involve
Assign this role when work has significant architectural impact, complex integrations, or cross-team technical dependencies. On smaller projects, an experienced developer may take on these responsibilities.

---

## Delivery Facilitators (e.g., Scrum Masters)

### Role Summary
Delivery facilitators help the delivery team work effectively by facilitating agreed team practices, surfacing blockers, and supporting continuous improvement.

### Responsibilities
- Facilitate planning, standups, retrospectives, and other agreed team ceremonies
- Help the team identify and address blockers, escalating those outside the team's control
- Support collaboration, clear working agreements, and continuous improvement
- Make delivery impediments visible without taking ownership of product priorities or project reporting

### Interactions with Existing Roles
- Coordinate with the Project Manager on cross-team dependencies, risks, and blockers while the Project Manager remains accountable for the overall plan and status
- Help developers and QA/testing coordinate day-to-day work and raise impediments
- Work with the Product Manager to ensure planning discussions use a clear, prioritized backlog; backlog decisions remain with the Product Manager

### When to Involve
Use this role when the team benefits from dedicated facilitation or has recurring process impediments. In a small team, the Project Manager or a rotating team member may facilitate, provided ownership remains clear.

---

## Release / Operations Owners

### Role Summary
Release and operations owners coordinate operational readiness, deployment, monitoring, and handoff to the teams responsible for running or supporting a service.

### Responsibilities
- Define and coordinate release-readiness checks and operational handoffs
- Confirm deployment, monitoring, support, and rollback arrangements are prepared
- Coordinate post-deployment verification and communicate operational issues
- Capture operational feedback and follow-up actions

### Interactions with Existing Roles
- Work with developers and QA/testing to confirm release evidence, smoke tests, and known issues
- Coordinate release timing, dependencies, and stakeholder updates with the Project Manager
- Align release scope and post-release success measures with the Product Manager
- Collaborate with support or service owners on handoff and incident readiness

### When to Involve
Assign this role for production releases, services with ongoing operational needs, or changes requiring coordinated deployment and support. Smaller changes may use an existing developer or operations team member.

---

## Change and Communications Leads

### Role Summary
Change and communications leads prepare affected stakeholders and users for significant changes and support adoption after delivery.

### Responsibilities
- Identify audiences affected by a change and assess communication or training needs
- Plan communications, enablement, and adoption activities
- Coordinate timing and content across channels and stakeholder groups
- Gather feedback and adoption signals and surface follow-up needs

### Interactions with Existing Roles
- Coordinate plans, timing, and stakeholder updates with the Project Manager
- Confirm intended product changes, audience impact, and outcome measures with the Product Manager
- Gather input from stakeholders, support teams, and users; share relevant feedback with the delivery team
- Work with developers and QA/testing to ensure release information and known limitations are accurate

### When to Involve
Use this role when a change materially affects user workflows, requires training, or needs coordinated communications across groups. For smaller changes, the Project Manager or Product Manager may cover these activities.

---

## Role Assignment and Collaboration

These roles describe responsibilities, not mandatory separate positions for every project. Assign roles according to project size, complexity, risk, and stakeholder needs; one person may cover multiple roles when appropriate. Make decision owners and handoffs explicit, and avoid duplicating accountability: Product Managers own product priorities and outcomes, Project Managers coordinate overall delivery, technical leads guide technical direction, and the delivery team owns implementation and quality within the agreed scope.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
