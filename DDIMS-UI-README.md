# DDIMS UI

**Role-aware administration, demonstrated with synthetic data**

[BYAPB engineering profile](https://github.com/Pbathin) · [Public UI repository](https://github.com/Pbathin/DDIMS-UI)

DDIMS UI is the public interface prototype for a multi-level organizational management experience. This repository is not the complete DDIMS platform and does not contain its private production backend.

## What it demonstrates

- Responsive application, organizational administrator and system administrator experiences.
- Demo sign-in, session lifecycle, route boundaries and role-aware navigation.
- Member, membership and approval workflow interfaces using synthetic records.
- Reusable components, accessible interaction patterns and typed application code.

## Stack

React 19 · TypeScript · TanStack Start / Router · Vite · Tailwind CSS 4 · Radix UI · shadcn/ui patterns.

## UI structure

```mermaid
flowchart TD
  V["Visitor"] --> S["Synthetic demo session"]
  S --> R["Role-aware route boundary"]
  R --> A["Application interface"]
  R --> O["Organization administration"]
  R --> M["System administration"]
  A --> U["Reusable UI components"]
  O --> U
  M --> U
```

The diagram describes the prototype, not a production authentication boundary. Client-side demo session checks do not replace server-side authorization.

## Local development

The commands below refer to the separately verified fix branch, not necessarily the current default branch.

```bash
git clone https://github.com/Pbathin/DDIMS-UI.git
cd DDIMS-UI
git checkout fix/ddims-ui-verified
npm ci
npm run dev
```

Use a supported Node.js version; local verification used Node.js 24. Work only with synthetic demo records. Do not use production credentials or member information.

## Local quality checks

```bash
npm run typecheck
npm run lint
npm test
npm run build
npm run build:preview
npm run preview
```

The preview command starts a local Node preview on loopback; it does not deploy to a hosting provider.

## Verified results — fix branch

Local verification of the source on `fix/ddims-ui-verified` on 20 December 2026:

| Check | Result |
| --- | --- |
| TypeScript | Passed |
| ESLint | 0 errors, 10 existing warnings |
| Unit tests | 4 passed |
| Unique browser regression cases | 36 passed (one retry) |
| Hosting build and local preview build | Passed |

These results cover the inspected prototype and do not certify production readiness, security or backend authorization. No claim is made about the status of later changes or the default branch.

## Privacy and scope

The public UI is a synthetic demonstration. The complete platform, real organization and membership records, private source, and confidential configuration are outside this repository's scope. Any production authorization and data rules require independent verification.

**Maintainer:** Athin P B · BYAPB
