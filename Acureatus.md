# Acureatus

**Clear healthcare discovery and appointment enquiries**

Frontend engineering · Healthcare UX · AI-assisted development

> **Project status:** Hosted responsive website; Vercel hosting owner-reported, live availability not rechecked.

Acureatus is a responsive healthcare website designed to make treatment information, pricing and appointment enquiries easier to discover and navigate.

[← Back to profile](README.md)

## Problem and approach

Healthcare-facing websites should make information and enquiry routes understandable on different screen sizes. The project focuses on clarity of interface and communication, not clinical decision-making.

## My contribution

I designed and developed the responsive website, including UI/UX, reusable components, appointment enquiry workflows, multilingual support, third-party integrations, SEO, accessibility and performance considerations. I used Lovable AI for AI-assisted prototyping, code generation, debugging and optimization.

## What the project explores

- Treatment listings and interactive pricing.
- Appointment enquiry flows, WhatsApp and automated email notifications.
- Google Reviews, multilingual support and dark mode.
- Responsive reusable components and smooth animations.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16 · React · TypeScript |
| UI and motion | Tailwind CSS · shadcn/ui · Radix UI · Framer Motion |
| Communication | EmailJS · WhatsApp integration |
| Other integrations | Google Reviews · multilingual UI |
| Development and hosting | Lovable AI (development assistance) · Vercel (reported hosting) |

## Conceptual architecture

```mermaid
flowchart TD
  v["Website visitor"]
  ui["Next.js / React interface"]
  info["Treatment + pricing"]
  locale["Language · theme · reviews"]
  enq["Appointment enquiry"]
  mail["EmailJS notifications"]
  wa["WhatsApp contact"]
  v --> ui
  ui --> info
  ui --> locale
  ui --> enq
  enq --> mail
  enq --> wa
```

*High-level illustration of the described design. It is not a source-verified architecture, release diagram or deployment topology.*

The responsive website presents treatment and pricing information, language and theme controls, reviews and appointment enquiries, with email and WhatsApp communication options.


## Engineering decisions

- **Accessible interface:** Group content and enquiry actions logically; accessibility conformance remains to be tested.
- **Integration boundaries:** Keep communication actions distinct from treatment information. Exact integration configuration is intentionally not disclosed.
- **AI-assisted delivery:** AI supported development work; no patient-facing AI diagnosis or medical recommendation feature is claimed.

## Development setup

Source visibility and current dependency versions were not inspected. Verify authorized checkout, exact build commands, safe integration configuration and test environment before adding instructions. The project website is linked from the profile; integration behavior and availability are not asserted.

## Quality and validation plan

These are proposed checks, not completed test results.

- Test responsive layouts, dark mode, language selection and keyboard access.
- Validate appointment-form inputs and feedback using non-personal test data.
- Verify EmailJS/WhatsApp integration behavior without live unintended notifications.
- Measure SEO and accessibility/performance outcomes rather than asserting scores.

## Current direction

- Verify the hosted site, accessible interactions and multilingual handling.
- Validate enquiry workflows in a local or approved staging setup with synthetic inputs, without sending unintended messages.
- Review third-party privacy and abuse controls before publishing technical details.

## Scope and privacy

No patient records, appointment responses, private source links, third-party account identifiers or medical efficacy claims are included. The architecture describes website interaction paths, not a clinical system.

## About

Athin P B · BYAPB · Software engineering and applied AI

[LinkedIn](https://www.linkedin.com/in/athinpb/)

