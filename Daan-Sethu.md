# Daan Sethu

**Connecting mobile interactions and services**

Cross-platform · Mobile engineering · Identity

> **Project status:** Application development project; current release and production status unverified.

Daan Sethu is a cross-platform mobile application exploring donation-related interactions and the connection between mobile interfaces, identity and backend services.

[← Back to profile](README.md)

## Problem and approach

A mobile experience is only as useful as its supporting flows: navigation, identity and data exchange need understandable boundaries and consistent behavior across devices.

## My contribution

I developed the mobile application using React Native, Node.js, Firebase and Clerk authentication. The project explores reusable mobile interfaces and integration with backend services.

## What the project explores

- Cross-platform mobile interface development.
- Authentication integration and service-connected flows.
- Reusable app components and navigation structure.
- Donation-oriented context; precise current feature set requires verification.

## Technology stack

| Layer | Technology |
| --- | --- |
| Mobile | React Native · Expo project structure |
| Identity | Clerk |
| Application services | Node.js |
| Data services | Firebase |

## Conceptual architecture

```mermaid
flowchart TD
  u["Mobile user"]
  app["React Native / Expo UI"]
  id["Clerk identity"]
  api["Node.js services"]
  data["Firebase data services"]
  flow["Donation-related app flow"]
  u --> app
  app --> id
  app --> api
  api --> data
  app --> flow
```

*High-level illustration of the described design. It is not a source-verified architecture, release diagram or deployment topology.*

The mobile user interacts with a React Native interface. Identity, Node.js services, Firebase and donation-related interactions are shown as conceptual components; precise data routing is not verified.


## Engineering decisions

- **Separate identity from interface:** Mobile screens consume identity state while authorization and resource access require service-level verification.
- **Reusable mobile components:** A modular app structure supports consistent interactions.
- **Data minimization:** Use synthetic profiles and examples for documentation rather than real donor or recipient details.

## Development setup

The public repository previously displayed an Expo starter README and a modular app structure. Confirm package manager, Node/Expo versions, workspace directory, backend startup and safe configuration before writing executable setup commands.

## Quality and validation plan

These are proposed checks, not completed test results.

- Run supported-platform smoke tests after dependency verification.
- Test signed-out, signed-in and unauthorized access behavior with synthetic accounts.
- Validate data-service rules without querying real donor records.
- Verify navigation, app state and failure handling.

## Current direction

- Confirm the current donation workflow and implement or describe features only as actually supported.
- Review authentication configuration, Firebase access rules and backend resource authorization locally.
- Replace the generic starter documentation with verified setup steps and safe demo evidence.

## Scope and privacy

No donor identities, contact data, production records or keys are included in this overview. The diagram does not assert a particular Firebase database product or exact API routing.

## About

Athin P B · BYAPB · Software engineering and applied AI

[LinkedIn](https://www.linkedin.com/in/athinpb/)

