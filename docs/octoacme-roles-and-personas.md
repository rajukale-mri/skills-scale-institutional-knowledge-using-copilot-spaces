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

## Delivery Lead

### Role Summary
Delivery Leads own the end-to-end flow of work from intake to deployment. They partner closely with Project Managers and Product Managers to remove blockers and keep delivery on track across multiple teams or workstreams.

### Responsibilities
- Own delivery metrics: cycle time, throughput, and deployment frequency
- Identify and resolve cross-team dependencies and bottlenecks
- Coordinate release readiness across engineering, QA, and operations
- Facilitate escalation paths when blockers cannot be resolved at the team level
- Drive continuous improvement of delivery processes

### Goals
- Predictable, high-quality releases delivered on schedule
- Reduce hand-off friction and wait time between workstreams
- Enable engineering teams to focus on building rather than coordination

### Typical Communication
- Daily or weekly delivery syncs with Project Managers and Tech Leads
- Release readiness checklists shared with QA/Testing and Operations
- Blocker escalations to Sponsors/Executive Stakeholders when needed

### Interaction with Existing Roles
| Phase | Interactions |
|-------|-------------|
| Initiation | Aligns with PM and Product Managers on scope and delivery constraints |
| Planning | Works with Project Managers to build realistic timelines; flags dependency risks |
| Execution | Pairs with Developers and Tech Lead to unblock delivery; monitors team throughput |
| Release | Coordinates go/no-go decisions with QA/Testing and Operations Representative |
| Retrospectives | Reviews delivery metrics with the full team and proposes process improvements |

---

## Technical Lead

### Role Summary
Technical Leads provide architectural guidance and make key technical decisions for a product or initiative. They bridge the gap between high-level product requirements and the engineering work needed to implement them.

### Responsibilities
- Define and communicate the technical architecture and design standards
- Review and approve significant design and implementation decisions
- Identify technical risks and drive mitigation strategies
- Mentor Developers and support code quality through reviews
- Collaborate with Product Managers on technical feasibility and trade-offs

### Goals
- Deliver a maintainable, scalable, and secure technical foundation
- Reduce unplanned rework through upfront design clarity
- Grow the technical capability of the engineering team

### Typical Communication
- Architecture decision records (ADRs) and design review sessions
- Technical spike reports shared with Developers and Project Managers
- Regular syncs with Product Managers on roadmap feasibility

### Interaction with Existing Roles
| Phase | Interactions |
|-------|-------------|
| Initiation | Partners with Product Managers to assess technical feasibility of proposed initiatives |
| Planning | Collaborates with Developers on estimation; raises technical risks to Project Manager |
| Execution | Reviews PRs and unblocks Developers on complex implementation questions |
| Release | Validates release readiness with QA/Testing; approves final technical sign-off |
| Retrospectives | Reviews technical debt and stability issues alongside Developers |

---

## UX Designer

### Role Summary
UX Designers research user needs and translate them into intuitive interfaces and interaction patterns. They ensure the product experience aligns with both user expectations and business goals.

### Responsibilities
- Conduct user research, usability testing, and heuristic evaluations
- Create wireframes, prototypes, and final design specifications
- Collaborate with Product Managers to incorporate user insights into requirements
- Work with Developers to ensure design intent is preserved in implementation
- Maintain a consistent design system and component library

### Goals
- Deliver user experiences that are intuitive, accessible, and delightful
- Reduce friction in key user journeys
- Align design decisions with validated user needs and data

### Typical Communication
- Design reviews and prototype walkthroughs with Product Managers and Developers
- Usability test reports shared with Stakeholders
- Annotated design specs in shared design tools

### Interaction with Existing Roles
| Phase | Interactions |
|-------|-------------|
| Initiation | Partners with Product Managers to define user problems and design goals |
| Planning | Provides design estimates and flags UX risks to Project Manager |
| Execution | Iterates on designs based on Developer feedback; participates in sprint reviews |
| Release | Validates final implementation against design specs with QA/Testing |
| Retrospectives | Shares usability findings and design debt with the full team |

---

## Support/Operations Representative

### Role Summary
Support and Operations Representatives bring operational readiness and customer-impact perspective to the delivery process. They ensure new features and releases can be supported efficiently in production.

### Responsibilities
- Define and review operational runbooks and support documentation
- Represent the voice of the customer during planning and release decisions
- Participate in go/no-go decisions to assess support and operational readiness
- Communicate known issues and release details to support teams
- Track and feed back post-release operational issues for future planning

### Goals
- Prevent customer-facing incidents caused by under-prepared releases
- Reduce time-to-resolution for production issues
- Ensure support teams are equipped to handle new functionality

### Typical Communication
- Runbook reviews with Technical Lead and Developers before release
- Release notes and known-issues summaries shared with Stakeholders
- Post-incident reviews with Project Manager and Delivery Lead

### Interaction with Existing Roles
| Phase | Interactions |
|-------|-------------|
| Initiation | Flags operational constraints and support cost implications to Product Managers |
| Planning | Reviews feature specs for operability concerns; contributes to risk register |
| Execution | Provides feedback on observability, alerting, and documentation completeness |
| Release | Signs off on operational readiness; coordinates customer communications |
| Retrospectives | Reports on support ticket trends and operational incidents |

---

## Security Reviewer

### Role Summary
Security Reviewers assess designs, code, and infrastructure for security risks. They ensure the product meets security standards and compliance requirements before and after release.

### Responsibilities
- Perform threat modeling and security architecture reviews
- Conduct code and configuration reviews for security vulnerabilities
- Define and maintain security acceptance criteria for features
- Track remediation of identified findings to closure
- Advise Product Managers and Technical Leads on security trade-offs

### Goals
- Prevent the introduction of exploitable vulnerabilities into production
- Embed security thinking early in the delivery lifecycle ("shift left")
- Maintain compliance with relevant regulatory and organizational standards

### Typical Communication
- Threat model documents shared with Technical Lead and Developers
- Security finding reports with severity ratings sent to Project Manager
- Compliance status updates for Stakeholders and Sponsors

### Interaction with Existing Roles
| Phase | Interactions |
|-------|-------------|
| Initiation | Reviews proposed initiative scope for security and compliance implications |
| Planning | Defines security acceptance criteria alongside Product Managers and Tech Lead |
| Execution | Reviews PRs and design changes for security issues; advises Developers |
| Release | Validates that all security findings are remediated before go/no-go |
| Retrospectives | Reviews security metrics and recommends process improvements |

---

## Data/Analytics Partner

### Role Summary
Data and Analytics Partners provide quantitative insight to guide product decisions and measure the impact of delivered work. They design instrumentation strategies and build the data models needed to track success metrics.

### Responsibilities
- Define and instrument key product and business metrics
- Build dashboards and reports to track feature adoption and outcomes
- Partner with Product Managers to establish and validate success criteria
- Identify data quality issues and work with Developers to resolve them
- Deliver post-release analysis to inform future prioritization

### Goals
- Ensure every initiative has measurable success criteria
- Provide fast, reliable access to product performance data
- Enable data-driven decision-making across all roles

### Typical Communication
- Metrics definition documents shared with Product Managers before execution
- Dashboard links and analysis reports shared with Stakeholders and Sponsors
- Data quality issues reported to Developers and Technical Lead

### Interaction with Existing Roles
| Phase | Interactions |
|-------|-------------|
| Initiation | Works with Product Managers to define success metrics and data requirements |
| Planning | Reviews instrumentation scope with Developers and Technical Lead |
| Execution | Validates data pipelines and instrumentation during development |
| Release | Confirms tracking is live and baselines are captured before launch |
| Retrospectives | Presents outcome data and surfaces insights for future planning |

---

## Sponsor/Executive Stakeholder

### Role Summary
Sponsors and Executive Stakeholders provide strategic direction, secure funding and resources, and remove organizational blockers. They are accountable for the business outcomes of the initiative.

### Responsibilities
- Champion the initiative and align it with organizational strategy
- Approve scope, budget, and resource allocation
- Remove high-level blockers that the delivery team cannot resolve
- Provide timely decisions when trade-offs require executive input
- Communicate initiative outcomes to the broader organization

### Goals
- Ensure the initiative delivers measurable business value
- Maintain organizational alignment and executive confidence
- Enable the delivery team to operate with speed and clarity

### Typical Communication
- Monthly or milestone-based executive briefings from Project Manager
- Escalation requests from Delivery Lead when critical blockers arise
- Outcome summaries from Data/Analytics Partner and Product Managers

### Interaction with Existing Roles
| Phase | Interactions |
|-------|-------------|
| Initiation | Charters the initiative with Product Managers; sets strategic objectives |
| Planning | Reviews and approves high-level plan, budget, and resource needs |
| Execution | Available for escalations; receives exception reports from Project Manager |
| Release | Receives release communication and initial outcome data |
| Retrospectives | Reviews key outcomes and approves strategic adjustments for next phase |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- The cross-functional personas (Delivery Lead, Technical Lead, UX Designer, Support/Operations Representative, Security Reviewer, Data/Analytics Partner, Sponsor/Executive Stakeholder) complement the core roles (Developers, Product Managers, Project Managers) to represent the full range of perspectives present in a typical initiative.

