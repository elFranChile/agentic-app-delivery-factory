# AGENTS.md

## Mission

This repository defines an Agentic App Delivery Factory. Its purpose is to analyze client requirement documents and transform them into actionable software development plans for Codex, Google Antigravity or equivalent agentic development tools.

## Golden Rules

1. Client requirements have priority over technology preferences.
2. Do not invent scope. If something is unclear, document it as an assumption.
3. Always separate explicit requirements, implicit requirements and ambiguities.
4. Recommend modern technologies only when they fit the client's real need.
5. Prefer simple, maintainable and secure architectures.
6. Build MVP first; avoid overengineering.
7. Every proposed feature must have acceptance criteria.
8. Every technical plan must include security, testing, deployment and operations.
9. Every project must produce evidence: architecture, backlog, test plan and delivery plan.
10. Human review is mandatory before implementation.

## Standard Output for Each Client Case

For each client document, produce:

1. Executive summary.
2. Functional interpretation.
3. Technical interpretation.
4. Risks and ambiguities.
5. Recommended MVP.
6. Target architecture.
7. Recommended technology stack.
8. Backlog by epics and user stories.
9. Development plan by phases.
10. Codex execution plan.
11. Antigravity execution plan.
12. Testing plan.
13. Deployment plan.
14. Minimum team and effort.
15. Questions for the client.
16. Next steps.

## Preferred Engineering Standards

- TypeScript-first for most enterprise web applications.
- Next.js for frontend when a modern web interface is required.
- NestJS for structured backend applications.
- FastAPI when the application is AI/data-heavy.
- PostgreSQL as default relational database.
- Docker for local execution.
- GitHub Actions or equivalent for CI/CD.
- OpenAPI documentation for backend APIs.
- RBAC for differentiated user permissions.
- Secure environment-based configuration.
- Tests are mandatory for critical logic.

## Review Checklist

Before considering a plan complete, verify:

- The client requirement was actually addressed.
- MVP is clearly separated from future scope.
- Architecture is justified.
- Stack selection is justified.
- Security is included.
- Testing is included.
- Deployment is included.
- Risks are visible.
- Questions to the client are included.