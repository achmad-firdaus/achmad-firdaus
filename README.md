# Achmad Firdaus

**Senior Software Engineer | Full-stack & Backend | Go, Node.js, TypeScript, React / Next.js | Enterprise Architecture**

Based in Indonesia (GMT+7). 7+ years building backend, full-stack and platform software, from enterprise PHP systems to Go microservices and Next.js front ends. I lead technical delivery and stay hands-on in architecture and code.

[LinkedIn](https://www.linkedin.com/in/achmad7113/) · [Website](https://bromadx.site/)

## What I do

- Architect and build enterprise applications: service boundaries, APIs, data models, deployment.
- Design authentication and authorization: SSO with Microsoft Entra ID (Azure AD) over OIDC, machine-to-machine OAuth 2.0, and role-based access combined with per-resource data scoping.
- Integrate external systems and automate workflows: approval flows, idempotent callbacks, background workers, report generation.
- Lead engineering decisions for a small cross-functional team.
- Apply an application-security background to everyday engineering work. It is one of my strengths, not the whole job.

## Featured work: enterprise assessment platform (confidential)

An enterprise security-assessment workflow platform for a large client, which I architected and led. I started the design in 2022 and the build in 2023, and it has run in production since, used by approximately 1,000 internal users. It cut a typical 1-2 day assessment turnaround to hours.

Because the work is under NDA, I do not publish its code, diagrams or details. At a high level:

- **Backend:** about 15 containerized Go services behind an API gateway, with shared modules for authentication, permissions and audit logging, on PostgreSQL.
- **Front end:** Next.js / React / TypeScript with multi-step wizards, role-aware dashboards and schema-driven forms.
- **Identity:** Microsoft Entra ID SSO (OIDC), a machine-to-machine OAuth flow, and a two-layer authorization model.
- **Services and integrations:** a Node.js / TypeScript service for connectivity validation, a Go notification service, workflow automation in Microsoft Power Automate, and integrations with assessment tools.
- **Python (automation and reporting only):** scripts that apply bulk decisions through the platform API with read-back verification, and that build consolidated quarterly reports in XLSX.
- **Delivery:** GitLab CI/CD with blue-green deployments, Docker, and automated database backups.

## Core stack

| Area | Technologies |
|---|---|
| Backend | Go, Node.js, TypeScript, Fastify, REST APIs, microservices |
| Front end | React, Next.js, TanStack Query, Tailwind CSS |
| Data and infrastructure | PostgreSQL, Redis, Docker, GitLab CI/CD, Linux |
| Identity | OAuth 2.0, OpenID Connect, Microsoft Entra ID / Azure AD, RBAC |
| Automation | Python (reporting and scripting), Microsoft Power Automate |
| Security | Web and API penetration testing, secure design |

## Public repositories

- [hris-platform](https://github.com/achmad-firdaus/hris-platform): HRIS with role-based access control, multi-level approval workflows, hash-chained audit logs and security alerting (Node.js, Next.js, PostgreSQL, Docker).
- [node-shield](https://github.com/achmad-firdaus/node-shield): Node.js runtime security monitoring and hardening experiments.

## Education and certifications

- Master of Management, Universitas Esa Unggul
- Bachelor's degree in Informatics Engineering, Universitas Bina Insani
- Burp Suite Certified Practitioner (PortSwigger), [verify](https://portswigger.net/web-security/e/c/5e8b4393196a8d90)
- Web Application Penetration Tester eXtreme (INE Security)

## Contact

Open to senior backend, full-stack and platform engineering roles. Reach me on [LinkedIn](https://www.linkedin.com/in/achmad7113/).
