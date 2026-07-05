# OctoAcme Persona Mapping & Role Assignment Checklist

## Purpose
Help project managers and team leads quickly identify and assign roles at project kickoff, ensuring all critical functions are covered and no gaps exist.

## When to Use
- **Project Initiation**: During the kickoff meeting to map team members to personas
- **Mid-Project Reviews**: To identify missing coverage or role gaps
- **Onboarding**: To help new team members understand where they fit in the project structure

## Core Personas (Required for All Projects)

These personas should be covered in every project:

- [ ] **Project Manager** — Coordinates delivery, manages schedule and risks
- [ ] **Product Manager** — Defines what to build and measures success
- [ ] **Developers** — Implement features and maintain code quality

## Extended Personas (Recommended Based on Project Scope)

Add these personas as needed based on project complexity and deliverables:

### Quality & Testing
- [ ] **QA/Testing Lead** — Defines test strategy and validates quality gates

### Technical Governance
- [ ] **Technical Lead / Architect** — Guides technical decisions and design reviews

### Process Facilitation
- [ ] **Scrum Master / Delivery Lead** — Facilitates ceremonies and removes blockers

### Business & Approval
- [ ] **Stakeholder / Sponsor** — Provides business context and approves decisions

### User Experience
- [ ] **UX/Design Lead** — Owns user experience and accessibility standards

### Infrastructure & Operations
- [ ] **DevOps / Platform Engineer** — Manages CI/CD, infrastructure, and observability

## Role Assignment Template

Use this template during project kickoff:

| Persona | Name | % Allocation | Key Responsibilities | Contact |
|---------|------|--------------|---------------------|---------|
| Project Manager | | | | |
| Product Manager | | | | |
| Developer (Lead) | | | | |
| QA/Testing Lead | | | | |
| Technical Lead | | | | |
| Scrum Master | | | | |
| Stakeholder/Sponsor | | | | |
| UX/Design Lead | | | | |
| DevOps Engineer | | | | |

## Gap Analysis Questions

Ask these questions to identify missing persona coverage:

1. **Quality & Testing**: Who is responsible for defining test strategy and validating acceptance criteria?
   - If no one: Assign **QA/Testing Lead** or expand Developer responsibilities

2. **Technical Governance**: Who approves architectural decisions and manages technical debt?
   - If no one: Assign **Technical Lead** or promote a senior Developer

3. **Process & Velocity**: Who facilitates ceremonies, tracks velocity, and removes blockers?
   - If no one: Assign **Scrum Master** or add to Project Manager responsibilities

4. **Business Context & Approval**: Who approves scope changes and makes budget decisions?
   - If no one: Identify **Stakeholder/Sponsor** and establish escalation path

5. **User Experience**: Who owns UX strategy and validates usability before release?
   - If no one: Assign **UX/Design Lead** or clarify ownership with Product Manager

6. **Infrastructure & Reliability**: Who owns CI/CD pipelines, deployment, and observability?
   - If no one: Assign **DevOps Engineer** or partner with platform team

## Communication Verification

Confirm all personas understand:

- [ ] Their role and responsibilities in this project
- [ ] Who they report to or collaborate with closely
- [ ] Weekly meeting cadence and communication channels (e.g., Slack, standups, syncs)
- [ ] How to escalate blockers or risks
- [ ] How to access project documentation and tools

## Checklist for Project Manager

Before kickoff concludes:

- [ ] All required personas assigned
- [ ] All gaps identified and mitigation plan in place
- [ ] Personas document added to project README or `.copilot/` folder
- [ ] Roles clarified in weekly sync calendar invites
- [ ] Communication plan documented (cadence, channels, escalation path)
- [ ] RACI matrix created if roles are shared or unclear

## Tips for Effective Role Assignment

1. **Avoid Single Points of Failure**: Don't leave critical functions to one person if possible; identify a backup
2. **Match Expertise to Need**: Consider project complexity when assigning personas (e.g., high-risk projects need a strong Technical Lead)
3. **Cross-Functional Collaboration**: Ensure personas that interact frequently (e.g., QA Lead + Developers) have clear communication channels
4. **Part-Time Assignment**: It's okay for team members to fill multiple personas, but document allocation % to avoid overload
5. **Document Constraints**: If a persona can't be fully assigned, document the constraint and establish a mitigation plan
