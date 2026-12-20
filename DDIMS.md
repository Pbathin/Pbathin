# DDIMS | Engineering overview

[← Back to profile](README.md)

**Digital Diocese Information Management System**

**Problem:** Multi-level organizational management calls for role-aware administration, understandable workflows and clear access boundaries.

**My role:** Independently designed and developed the application, including its modular backend, authentication, role-based authorization, member onboarding, approval workflows and cross-platform mobile experience.

## Conceptual system view

The diagram uses synthetic administrative roles and illustrates a high-level design. It does not represent actual organization hierarchy, permission matrices, database collections, production endpoints or member data.

```mermaid
flowchart TD
  U["Administrative users"] --> W["Next.js / React web app — in progress"]
  U --> M["React Native / Expo mobile experience"]
  W --> API["NestJS application services"]
  M --> API
  API --> AUTH["Authentication, sessions and RBAC"]
  AUTH --> WF["Member and approval workflows"]
  WF --> DB["MongoDB"]
  API --> C["Redis"]
```

### Engineering choices

- Modular architecture and a Turborepo / pnpm workspace help separate concerns across the platform.
- Role-based access control distinguishes privileges across administrative levels.
- Member and approval workflows model organizational operations.
- The web experience is being implemented with Next.js and React.

**Technologies:** NestJS, MongoDB, Redis, React Native, Expo, Next.js, React, Turborepo, pnpm.

## Status

Multi-level admin dashboards and RBAC are completed. The web application is in progress. This overview is intentionally limited to approved high-level information. No organization-specific records, private links or implementation details are exposed.

**What to validate next:** Role and resource-scope behavior, session security, workflow state transitions, responsive web experience and regression tests. These are suggested verification gates, not claims of a security audit or certification.
