# Daan Sethu

**Cross-platform mobile engineering · Identity and service integration**

[BYAPB engineering profile](https://github.com/Pbathin) · [Public mobile repository](https://github.com/Pbathin/Daan-Sethu)

Daan Sethu explores donation-related mobile interactions through reusable interfaces, identity integration and data services. It is a development project, not a verified production service.

## Engineering focus

- Mobile navigation and reusable app components.
- Identity integration using Clerk.
- Firebase integration and service-connected application flows.
- Cross-platform exploration with Expo and React Native.

## Declared stack

The repository's package manifest declares Expo SDK 52, React Native 0.76, React 18, Expo Router 4, Clerk Expo and Firebase 10, with TypeScript and Jest tooling. These are declared versions, not a claim that every dependency is current or secure.

## Repository structure

| Directory | Purpose |
| --- | --- |
| `app/` | Expo Router screens and navigation |
| `components/` | Reusable interface elements |
| `assets/` | Application assets |
| `configs/` | Application configuration (review locally) |
| `hooks/`, `utils/`, `constants/`, `types/` | Supporting application modules |

## Conceptual architecture

```mermaid
flowchart TD
  U["Mobile user"] --> R["Expo / React Native interface"]
  R --> I["Clerk identity integration"]
  R --> D["Firebase data services"]
  R --> F["Donation-related interactions"]
```

The diagram reflects the declared technology and intended experience, not verified routing, data rules or backend authorization.

## Local development

These commands are declared in the existing README and package manifest. Before running them, review dependency advisories and configure an isolated environment. Use synthetic identities and data only.

```bash
git clone https://github.com/Pbathin/Daan-Sethu.git
cd Daan-Sethu
npm ci
npm start
```

The manifest also declares `npm run android`, `npm run ios`, `npm run web`, `npm run lint` and `npm test`. Native builds require the relevant local SDK and may need additional configuration. No hosted builds or publishing services are required for this documentation.

## Verification status

The repository structure, declared dependencies and commands were inspected on GitHub on 20 December 2026. No local build, authenticating against real services, functional test or security certification is claimed. Dependency and authentication configuration, donor-data handling, and service access rules still require review.

Do not commit credentials or personal donor or recipient data. Avoid connecting a test checkout to a live dataset.

**Maintainer:** Athin P B · BYAPB
