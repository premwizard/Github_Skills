# OctoAcme Project Management Docs

## Welcome

This directory contains the complete OctoAcme project management framework—a collection of processes, templates, and guidance for running successful projects from initiation through retrospective. These living documents centralize institutional knowledge, ensure consistent project execution, and accelerate team onboarding.

## Project Management Lifecycle

OctoAcme follows a structured project lifecycle designed to validate work, align stakeholders, deliver iteratively, and capture learnings:

1. **[Initiation](./octoacme-project-initiation.md)**: Validate business need, confirm measurable outcomes, align stakeholders, and make a go/no-go decision
2. **[Planning](./octoacme-project-planning.md)**: Turn initiatives into actionable plans with clear scope, prioritized backlog, dependencies, and release milestones
3. **[Execution & Tracking](./octoacme-execution-and-tracking.md)**: Manage day-to-day delivery, enforce quality standards, track progress, and escalate blockers
4. **[Release & Deployment](./octoacme-release-and-deployment.md)**: Standardize how features move to production with pre-release gates, deployment checklists, and rollback plans
5. **[Retrospective & Improvement](./octoacme-retrospective-and-continuous-improvement.md)**: Capture learnings, prioritize improvements, and track action items

## Core Concepts

- **[Project Management Overview](./octoacme-project-management-overview.md)**: OctoAcme principles, core roles, key artifacts, and communication cadence
- **[Risk Management & Communication](./octoacme-risks-and-communication.md)**: How to identify, track, and communicate risks, dependencies, and escalations
- **[Roles & Personas](./octoacme-roles-and-personas.md)**: Clear definitions of Project Manager, Product Manager, Developer, and QA responsibilities and goals

## OctoAcme Approach: Key Processes at a Glance

### Core Philosophy
OctoAcme prioritizes **customer value**, **iterative delivery**, **clear ownership**, **data-informed decisions**, and **psychological safety**. Each project has a named Project Manager (coordinating delivery and risk) and Product Manager (defining outcomes and measuring success).

### Structured Communication
- **Daily standups** (15 min): Progress, blockers, dependencies
- **Weekly PM + PdM sync**: Alignment and decision-making
- **Twice-weekly delivery standups**: Team coordination
- **Monthly stakeholder updates**: Transparent status reporting
- **Risk escalation ladder**: Team-level → PM → Product Lead → Sponsor

### Quality Assurance & Execution
- Small PRs (≤400 lines) with automated CI tests and linting
- Unit, integration, and end-to-end smoke tests before release
- Security scanning in CI pipelines
- Manual QA for feature acceptance
- Project boards with standardized columns: Backlog → Ready → In Progress → In Review → QA → Done

### Risk & Dependency Management
- Maintain a Risk Register (ID, Description, Impact, Likelihood, Owner, Mitigation, Status)
- Review and update risks weekly during syncs
- Escalate cross-team dependencies during weekly planning
- Document rollback and mitigation plans pre-deployment

### Continuous Improvement Culture
- Structured retrospectives after each sprint, release, or milestone
- Capture what went well, what could improve, and prioritize 2–3 action items
- Track action items with clear owners and due dates
- Measure impact of improvements and celebrate iterative progress

## How to Use These Docs

- **New to OctoAcme?** Start with [Project Management Overview](./octoacme-project-management-overview.md)
- **Starting a new project?** Follow the lifecycle sequence beginning with [Initiation](./octoacme-project-initiation.md)
- **Looking for role-specific guidance?** See [Roles & Personas](./octoacme-roles-and-personas.md)
- **Need a template?** Check the relevant phase doc (e.g., Project One-pager in Initiation, Risk Register in Risk Management)
- **Managing a team or project?** Reference [Execution & Tracking](./octoacme-execution-and-tracking.md) for workflows and checklists

## Using These Docs in Copilot Spaces

To leverage these process docs as context in Copilot Spaces:
- Add this directory to `.copilot/` in your project repository
- Reference specific process docs by filename in your prompts
- Use the process templates to structure GitHub issues and project artifacts
- Attach this README to Copilot Spaces to ground AI guidance in OctoAcme practices

## Related Resources

- **Issue Templates**: See `.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml` for requesting updates to process documentation
- **Process Improvement**: Use the "[Add Content to Project Management Process Docs](https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/issues/new?template=add-update-content-to-process-docs.yml)" issue template to propose updates and improvements

---

**Last Updated**: July 2026

For questions or feedback on these processes, please open an issue or reach out to your Project Manager.
