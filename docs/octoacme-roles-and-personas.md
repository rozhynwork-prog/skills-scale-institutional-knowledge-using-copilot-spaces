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

### Interactions with Other Personas
- Work with Product Managers to clarify outcomes and acceptance criteria.
- Partner with Project Managers to plan capacity, dependencies, and delivery dates.
- Collaborate with QA/Quality Leads, UX/Design Leads, Technical Leads, and Security Leads to meet quality, usability, architecture, and security requirements.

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

### Interactions with Other Personas
- Align with Project Managers on scope, timeline, resources, and risks.
- Work with Developers and Technical Leads on feasibility and implementation trade-offs.
- Collaborate with UX/Design Leads on customer experience and with Data/Analytics Leads on outcome measurement.
- Use feedback from Support/Customer Success Leads to inform prioritization.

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

### Interactions with Other Personas
- Align delivery commitments with Product Managers and delivery leads.
- Coordinate risk and dependency management with Technical, QA/Quality, Release, Security, and Support Leads.
- Facilitate Scrum Master/Delivery Lead activities and keep stakeholders informed.

---

## Release Manager

### Role Summary
Release Managers own release readiness and coordinate the deployment process from final validation through rollout and announcement.

### Responsibilities
- Maintain release readiness criteria and deployment schedules
- Coordinate staging and production deployments
- Plan rollback and mitigation steps
- Verify deployment evidence and post-release checks
- Communicate release status and notable changes to stakeholders

### Goals
- Deliver releases predictably and safely
- Reduce deployment risk and recovery time
- Improve operational readiness and release visibility

### Typical Communication
- Release planning and go/no-go reviews
- Deployment runbooks and release notes
- Stakeholder, support, and incident announcements

### Interactions with Other Personas
- Partner with Project Managers on schedules, dependencies, and release risks.
- Coordinate with Developers and QA/Quality Leads on code, test, and environment readiness.
- Work with Security Leads on release controls and incident escalation.
- Align with Support/Customer Success Leads on communications and operational handoff.

---

## UX/Design Lead

### Role Summary
UX/Design Leads translate customer needs into clear, usable workflows and experiences. They advocate for user value and ensure designs are feasible and accessible.

### Responsibilities
- Lead user research and experience design
- Create and validate workflows, prototypes, and design specifications
- Define usability and accessibility acceptance criteria
- Resolve design trade-offs and review implementation quality

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework caused by unclear or infeasible designs
- Create consistent experiences across product areas

### Typical Communication
- Design reviews and user research readouts
- Prototypes and design specifications
- Accessibility and acceptance-criteria discussions

### Interactions with Other Personas
- Collaborate with Product Managers on customer problems, outcomes, and prioritization.
- Work with Developers on implementation feasibility and with Technical Leads on design constraints.
- Partner with QA/Quality Leads to validate experience and accessibility requirements.

---

## QA/Quality Lead

### Role Summary
QA/Quality Leads define the quality strategy and coordinate test coverage so releases meet acceptance criteria and maintain product reliability.

### Responsibilities
- Define test strategy, quality gates, and acceptance validation
- Maintain regression and end-to-end test coverage
- Coordinate manual and automated quality checks
- Report quality risks and readiness evidence

### Goals
- Prevent defects and reduce escaped failures
- Provide clear, timely evidence of release readiness
- Improve testability and quality practices

### Typical Communication
- Test planning and quality-readiness reviews
- Defect triage and traceability reports
- Release acceptance and go/no-go evidence

### Interactions with Other Personas
- Work with Developers on testability and defect resolution.
- Partner with Product Managers to clarify acceptance criteria and with UX/Design Leads on usability and accessibility.
- Provide quality evidence to Project Managers and Release Managers and coordinate security validation with Security Leads.

---

## Technical Lead/Architect

### Role Summary
Technical Leads and Architects establish technical direction, patterns, and guardrails for maintainable and scalable delivery.

### Responsibilities
- Define architecture and integration approaches
- Identify technical dependencies and risks
- Review significant design decisions and implementations
- Guide technical standards and trade-offs

### Goals
- Improve system reliability, maintainability, and scalability
- Resolve cross-team technical blockers
- Align implementation choices with product and delivery goals

### Typical Communication
- Architecture and design reviews
- Technical risk assessments and decision records
- Cross-team dependency coordination

### Interactions with Other Personas
- Advise Developers and QA/Quality Leads on implementation and testing approaches.
- Align technical scope and trade-offs with Product Managers and Project Managers.
- Coordinate interfaces and dependencies with UX/Design, Security, and Release Leads.

---

## Scrum Master/Delivery Lead

### Role Summary
Scrum Masters and Delivery Leads improve team flow, facilitate agreed ceremonies, and help remove impediments that slow delivery.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives
- Identify and escalate delivery impediments
- Encourage consistent team practices and continuous improvement
- Protect the team from avoidable disruptions

### Goals
- Increase predictability and sustainable delivery pace
- Reduce cycle time and recurring impediments
- Strengthen team ownership and psychological safety

### Typical Communication
- Sprint planning and daily team ceremonies
- Impediment and action-item tracking
- Retrospective follow-up

### Interactions with Other Personas
- Coordinate delivery health and risks with Project Managers.
- Work with Developers to improve flow and clarify work readiness.
- Surface stakeholder dependencies and partner with Product Managers on backlog readiness.
- Track improvement actions and report progress to the wider team.

---

## Data/Analytics Lead

### Role Summary
Data and Analytics Leads define how project outcomes are measured and ensure teams have reliable data for evidence-based decisions.

### Responsibilities
- Define success metrics and instrumentation requirements
- Validate event design and reporting accuracy
- Analyze outcomes and communicate findings
- Identify data quality and measurement risks

### Goals
- Provide trustworthy evidence of product and delivery impact
- Improve adoption of success metrics and feedback loops
- Detect outcome gaps early

### Typical Communication
- Metrics planning and data reviews
- Dashboards and experiment or outcome reports
- Instrumentation and analytics requirements

### Interactions with Other Personas
- Collaborate with Product Managers on success metrics and prioritization.
- Work with Developers to define and validate instrumentation.
- Provide reports to Project Managers and stakeholders and support Release Managers with post-release measurement.

---

## Support/Customer Success Lead

### Role Summary
Support and Customer Success Leads represent operational and customer feedback, helping teams deliver solutions that are usable and supportable.

### Responsibilities
- Surface recurring customer issues and service requests
- Validate support readiness and support documentation
- Prepare support teams for releases and known issues
- Capture feedback and feed it into planning

### Goals
- Improve customer outcomes and supportability
- Reduce support burden and repeat incidents
- Accelerate feedback from customers to delivery teams

### Typical Communication
- Support-readiness reviews and release briefings
- Customer feedback summaries and known-issue updates
- Incident follow-up and recurring-issue reports

### Interactions with Other Personas
- Partner with Product Managers on customer needs and prioritization.
- Work with Developers on reproduction, fixes, and documentation.
- Coordinate release communications and known issues with Release Managers.
- Share operational risks with Project Managers and Security Leads.

---

## Security Lead

### Role Summary
Security Leads define security expectations, identify and track security risks, and coordinate incident and compliance response.

### Responsibilities
- Establish applicable security requirements and controls
- Participate in risk and threat reviews
- Coordinate security testing and incident response
- Advise on remediation priorities and security exceptions

### Goals
- Reduce security risk and improve compliance
- Detect and remediate vulnerabilities promptly
- Improve secure design and operational response

### Typical Communication
- Security risk assessments and threat reviews
- Vulnerability and remediation reports
- Incident escalation and security runbooks

### Interactions with Other Personas
- Advise Developers and Technical Leads on secure implementation and threat mitigation.
- Partner with QA/Quality Leads on security testing and evidence.
- Work with Project Managers to track risks and escalate unresolved issues.
- Coordinate release controls and operational incidents with Release Managers and Support/Customer Success Leads.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

