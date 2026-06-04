# 🛡️ USAA Insurance Digital Experience

> **Development Product Owner:** Muhammad Saad Haider (Apex Systems) · **Tenure:** Jul 2024 – Jun 2025 · **Location:** Dallas, TX
> Guidewire PolicyCenter · Quote-to-Buy · Coverage Selection · Driver/Vehicle Profiles · SAFe PI Planning

[![Role](https://img.shields.io/badge/Role-Development%20Product%20Owner-0C447C?style=flat-square)]()
[![Client](https://img.shields.io/badge/Client-USAA%20via%20Apex%20Systems-1D4B8F?style=flat-square)]()
[![Platform](https://img.shields.io/badge/Platform-Guidewire%20PolicyCenter-6B4FBB?style=flat-square)]()
[![Methodology](https://img.shields.io/badge/Methodology-SAFe%20Agile-blue?style=flat-square)]()
[![Copilot](https://img.shields.io/badge/Tooling-GitHub%20Copilot-2CA87F?style=flat-square)]()

---

## Table of Contents

- [Overview](#overview)
- [Product Vision](#product-vision)
- [Core Digital Experiences Owned](#core-digital-experiences-owned)
- [Key Responsibilities](#key-responsibilities)
- [Roadmap — PI Planning Cycles](#roadmap--pi-planning-cycles)
- [Epics & Feature Breakdown](#epics--feature-breakdown)
- [User Stories](#user-stories)
- [Architecture Overview](#architecture-overview)
- [Guidewire PolicyCenter API Authority](#guidewire-policycenter-api-authority)
- [Copilot-Assisted Backlog Process](#copilot-assisted-backlog-process)
- [Wireframes](#wireframes)
- [KPIs & Product Metrics](#kpis--product-metrics)
- [Tech Stack & Tools](#tech-stack--tools)
- [Agile Ceremonies](#agile-ceremonies)
- [Team & Stakeholders](#team--stakeholders)
- [Definition of Done](#definition-of-done)
- [Contributing](#contributing)

---

## Overview

This repository contains all product ownership artifacts for the **USAA Insurance Digital Experience** platform, managed by Muhammad Saad Haider (Apex Systems) as **Development Product Owner** from July 2024 through June 2025.

The platform delivers customer-facing digital insurance experiences for USAA members — spanning online coverage selection, driver and vehicle profile management, real-time quote generation, digital policy binding, and post-bind endorsement flows. All experiences are powered by deep **Guidewire PolicyCenter API integrations**, with the PO serving as the primary product authority for every API contract and acceptance criteria definition.

**Role:** Development Product Owner
**Company:** Apex Systems (Client: USAA)
**Location:** Dallas, TX
**Tenure:** Jul 2024 – Jun 2025
**Core Platform:** Guidewire PolicyCenter
**AI Tooling:** GitHub Copilot (backlog refinement, AC generation)

---

## Product Vision

> *"Deliver a best-in-class digital insurance experience for USAA members — making coverage selection transparent, quote-to-bind seamless, and policy management effortless — by owning every product decision end-to-end and partnering deeply with architects and engineers on Guidewire PolicyCenter API integrations."*

### Strategic Goals

| Goal | Target | Measurement |
|------|--------|-------------|
| Coverage selection completion rate | ≥85% of sessions that reach coverage screen | Funnel analytics |
| Quote-to-bind conversion rate | ≥60% of quotes generated | Funnel analytics |
| PolicyCenter API response time | <3 seconds for all customer-facing calls | API monitoring |
| Real-time premium recalculation | <3 seconds on coverage change | Performance telemetry |
| Funnel step abandonment identification | Top drop-off step tracked each sprint | Analytics dashboard |
| Copilot AC approval rate | ≥85% without major PO revision | Backlog quality metric |
| Sprint velocity | 50+ points per sprint | Jira velocity |
| Definition of Done adherence | 100% of shipped stories | PO sign-off log |

---

## Core Digital Experiences Owned

| Experience | What it covers | Key PolicyCenter Integration |
|------------|---------------|------------------------------|
| Coverage selection | Tiered coverage options, side-by-side comparison, plain-language terms, real-time recalculation | Coverage API |
| Driver profiles | Driver addition, license validation, premium impact display, multi-driver management | Driver/person API |
| Vehicle profiles | VIN lookup, vehicle addition, coverage assignment, multi-vehicle management | Vehicle API |
| Quote generation | Real-time premium calculation, itemised breakdown, 30-day quote validity | Quote API |
| Policy binding | Digital agreement, bind confirmation, policy number issuance, declarations page | Bind API |
| Policy management | Mid-term endorsements, coverage changes, document download, renewal | Policy/endorsement API |

---

## Key Responsibilities

As **Development Product Owner**, the role encompassed:

| Responsibility | Detail |
|---------------|--------|
| End-to-end product delivery | Owned full lifecycle for all customer-facing digital experiences from backlog to production |
| Guidewire PolicyCenter API authority | Served as primary product authority; defined all API requirements and AC before engineering began |
| Copilot-assisted backlog | Maintained a refined, prioritised backlog using Copilot for AC drafting; PO approved all output |
| Agile ceremonies — all | Led daily stand-ups, sprint planning, backlog refinement, and sprint reviews |
| Real-time prioritisation | Made real-time decisions balancing business needs, technical constraints, and customer impact |
| Architect & engineer partnership | Co-designed solutions with architects to meet business objectives and technical requirements |
| Stakeholder representation | Represented stakeholder needs; gathered and incorporated feedback continuously |
| Product metrics definition | Defined and tracked key metrics to measure feature success and inform iterations |
| Epic decomposition | Broke down complex epics into actionable user stories with technical teams |
| Living roadmap | Maintained a rolling product roadmap aligned to PI planning cycles |
| Definition of Done ownership | Owned the DoD; ensured all deliverables met quality standards before release |

---

## Roadmap — PI Planning Cycles

### PI 1 — Jul–Sep 2024 · Foundation & Coverage Selection

```
Sprint 1–2 ────────────────────────────────────────────────────────────────
  ✅ PO onboarding & backlog baseline
     · Existing backlog assessed; Copilot integrated for AC generation
     · All Agile ceremonies launched: stand-ups, planning, refinement, reviews
     · Guidewire PolicyCenter API landscape documented with architecture team
     · API contract template established; first contracts drafted and approved

Sprint 3–4 ────────────────────────────────────────────────────────────────
  ✅ Coverage selection v1
     · Tiered coverage options screen (3-tier: Basic / Plus / Elite)
     · Side-by-side comparison with plain-language benefit descriptions
     · Real-time premium display per tier via PolicyCenter coverage API
     · Coverage explainer tooltips with <60-word plain-language definitions
     · Completion rate tracking instrumented
```

### PI 2 — Oct–Dec 2024 · Driver/Vehicle Profiles & Quote Engine

```
Sprint 5–6 ────────────────────────────────────────────────────────────────
  ✅ Driver & vehicle profile management
     · Add driver flow: name, DOB, license input, validation, premium impact
     · License database validation in <5 seconds via PolicyCenter driver API
     · VIN lookup: 17-character VIN → auto-populates year/make/model/trim in <3s
     · Multi-driver / multi-vehicle profile overview screen
     · Driver-to-vehicle coverage assignment management

Sprint 7–8 ────────────────────────────────────────────────────────────────
  ✅ Real-time quote engine
     · Premium calculation via PolicyCenter quote API in <3 seconds
     · Itemised quote breakdown: base + surcharges + discounts + taxes by coverage line
     · 30-day quote validity with quote ID displayed to member
     · A/B test on quote presentation format launched (itemised vs summary)
     · Funnel step tracking instrumented: quote generation to acceptance
```

### PI 3 — Jan–Mar 2025 · Quote-to-Buy Conversion & Binding

```
Sprint 9–10 ────────────────────────────────────────────────────────────────
  ✅ Quote-to-buy conversion flow
     · Quote acceptance → digital agreement → payment → bind in single session
     · PolicyCenter bind API: policy number issued within 10 seconds of bind
     · Digital declarations page generated and available for download post-bind
     · Coverage effective immediately upon bind confirmation
     · Email confirmation with policy number within 2 minutes

Sprint 11–12 ────────────────────────────────────────────────────────────────
  ✅ Conversion funnel optimisation
     · Abandonment events firing at every funnel step (step name, time-on-step, reason)
     · Weekly funnel dashboard live: conversion rate by step, A/B test significance
     · Real-time prioritisation: top drop-off step identified and addressed each sprint
     · PO made real-time decisions to unblock 3 engineering dependencies mid-sprint
```

### PI 4 — Apr–Jun 2025 · Policy Management & Handoff

```
Sprint 13–14 ────────────────────────────────────────────────────────────────
  ✅ Mid-term policy changes & endorsements
     · In-term coverage change flow via PolicyCenter endorsement API
     · Driver addition post-bind: premium pro-rated adjustment displayed before confirm
     · Vehicle addition mid-term: VIN lookup + coverage assignment + endorsement
     · Updated declarations page available within 5 minutes of endorsement
     · Email confirmation within 2 minutes

Sprint 15–16 ────────────────────────────────────────────────────────────────
  ✅ Metrics framework, DoD audit & structured handoff
     · All feature success metrics instrumented and live in dashboard
     · DoD audit: 100% of shipped stories verified against all criteria
     · Backlog handed off with full documentation, AC, and Copilot workflow guide
     · Stakeholder demo of full end-to-end experience delivered to USAA leadership
```

---

## Epics & Feature Breakdown

### Epic 1 — Coverage Selection Experience

**Objective:** Deliver a transparent, self-serve coverage selection experience that enables USAA members to choose the right tier without agent assistance, backed by PolicyCenter coverage API.

| Feature | Status | Sprint | Priority |
|---------|--------|--------|----------|
| Tiered coverage comparison (3 tiers side-by-side) | ✅ Done | Sprint 3 | High |
| Real-time premium recalculation on coverage change | ✅ Done | Sprint 4 | High |
| Plain-language coverage explainer tooltips | ✅ Done | Sprint 3 | Medium |
| Coverage selection completion rate tracking | ✅ Done | Sprint 4 | High |
| Accessibility audit — WCAG 2.1 AA | ✅ Done | Sprint 4 | Medium |

---

### Epic 2 — Driver & Vehicle Profile Management

**Objective:** Enable members to manage drivers and vehicles on their policy digitally, with real-time premium impact display and direct PolicyCenter integration.

| Feature | Status | Sprint | Priority |
|---------|--------|--------|----------|
| Add driver flow with license validation | ✅ Done | Sprint 5 | High |
| Premium impact display on driver addition | ✅ Done | Sprint 5 | High |
| VIN lookup with auto-populated vehicle details | ✅ Done | Sprint 5 | High |
| Multi-driver / multi-vehicle profile overview | ✅ Done | Sprint 6 | Medium |
| Driver-to-vehicle coverage assignment | ✅ Done | Sprint 6 | Medium |
| Inline edit and remove for drivers/vehicles | ✅ Done | Sprint 6 | Medium |

---

### Epic 3 — Quote-to-Buy Conversion Flow

**Objective:** Maximise quote-to-bind conversion by delivering a fast, frictionless end-to-end flow from quote acceptance to policy activation — with full funnel instrumentation to identify and close drop-off points.

| Feature | Status | Sprint | Priority |
|---------|--------|--------|----------|
| Real-time quote generation via PolicyCenter | ✅ Done | Sprint 7 | High |
| Itemised quote breakdown (base + surcharges + discounts) | ✅ Done | Sprint 7 | High |
| Quote acceptance → digital agreement → bind | ✅ Done | Sprint 9 | High |
| Policy number issuance within 10 seconds of bind | ✅ Done | Sprint 9 | High |
| Conversion funnel abandonment event tracking | ✅ Done | Sprint 8 | High |
| Weekly funnel analytics dashboard | ✅ Done | Sprint 11 | High |
| A/B test: quote presentation format | ✅ Done | Sprint 8 | Medium |

---

### Epic 4 — Guidewire PolicyCenter API Integration

**Objective:** As the primary product authority on PolicyCenter integrations, define every API contract with complete requirements, acceptance criteria, and performance SLAs — ensuring zero re-work from engineering due to ambiguous specifications.

| Feature | Status | Sprint | Priority |
|---------|--------|--------|----------|
| API contract template and governance framework | ✅ Done | Sprint 1 | High |
| Coverage API contract (quote, coverage options) | ✅ Done | Sprint 2 | High |
| Driver/vehicle API contracts | ✅ Done | Sprint 4 | High |
| Quote and bind API contracts | ✅ Done | Sprint 6 | High |
| Policy/endorsement API contracts | ✅ Done | Sprint 12 | High |
| API error handling & graceful degradation | ✅ Done | Sprint 4 | High |
| API performance monitoring (<3s SLA) | ✅ Done | Sprint 8 | Medium |

---

## User Stories

### Epic 1 — Coverage Selection Experience

#### US-001 · Side-by-Side Coverage Tier Comparison
```
As a USAA member shopping for auto insurance,
I want to compare coverage tiers side by side with plain-language descriptions
and price deltas,
So that I can choose the right coverage without needing to speak to an agent.

Acceptance Criteria:
  GIVEN a member reaches the coverage selection step in the quote flow,
  WHEN the coverage screen renders,
  THEN at least 3 coverage tiers display side-by-side with plain-language
       benefit descriptions for each coverage line
   AND the monthly premium for each tier is displayed prominently
   AND a price delta vs the member's current coverage is highlighted
   AND the PolicyCenter coverage API responds within 3 seconds
   AND the screen passes WCAG 2.1 AA accessibility audit.

Note: AC generated with Copilot assist; reviewed and approved by PO.
Priority: High | Points: 13 | Sprint: 3 | Epic: 1
```

#### US-002 · Real-Time Premium Recalculation on Coverage Change
```
As a member customising my coverage,
I want the premium to update in real time as I adjust options,
So that I understand the cost impact of each choice before committing.

Acceptance Criteria:
  GIVEN a member is on the coverage selection screen,
  WHEN they change any coverage option (deductible, limit, or add-on),
  THEN the monthly premium recalculates via PolicyCenter quote API in <3 seconds
   AND a loading indicator is visible during recalculation
   AND the previous premium remains visible for comparison until the new value loads
   AND if the API call fails, the last valid premium remains displayed with an
       inline error message and a retry option.

Priority: High | Points: 8 | Sprint: 4 | Epic: 1
```

#### US-003 · Plain-Language Coverage Explainers
```
As a first-time insurance buyer,
I want contextual plain-language explanations for each coverage term,
So that I can make an informed decision without leaving the page.

Acceptance Criteria:
  GIVEN a member sees a coverage term they don't understand,
  WHEN they tap or click the info icon next to the term,
  THEN a non-blocking tooltip or bottom drawer opens with a plain-language
       explanation of 60 words or fewer
   AND a real-world example sentence is included
   AND a "Learn more" link navigates to the USAA knowledge base article
   AND no page reload or navigation away from the coverage screen occurs.

Priority: Medium | Points: 5 | Sprint: 3 | Epic: 1
```

---

### Epic 2 — Driver & Vehicle Profile Management

#### US-004 · Add Driver to Active Policy
```
As a USAA policyholder,
I want to add a driver to my policy online without calling an agent,
So that I can update my coverage quickly when a household member starts driving.

Acceptance Criteria:
  GIVEN an authenticated policyholder opens the driver management screen,
  WHEN they enter a new driver's name, date of birth, license number, and state,
  THEN the driver is validated against the license database in <5 seconds
   AND the premium impact of adding the driver is displayed before confirmation
   AND the driver is added to the PolicyCenter policy record on member confirmation
   AND a digital confirmation email is sent within 2 minutes
   AND if license validation fails, a plain-language error is shown with
       instructions to contact an agent for exceptions.

Priority: High | Points: 13 | Sprint: 5 | Epic: 2
```

#### US-005 · VIN Lookup for Vehicle Addition
```
As a member adding a vehicle to my policy,
I want to enter a VIN and have vehicle details auto-populate,
So that I don't have to manually enter year, make, model, and trim.

Acceptance Criteria:
  GIVEN a member enters a 17-character VIN in the vehicle addition flow,
  WHEN the VIN is submitted,
  THEN year, make, model, and trim pre-populate from the VIN decoder API in <3 seconds
   AND all auto-populated fields remain editable by the member before submitting
   AND if the VIN is unrecognised, an inline error displays with a clear message
       and a fallback to fully manual vehicle entry
   AND invalid VIN format (not 17 chars) surfaces an inline validation error
       before API submission.

Priority: High | Points: 8 | Sprint: 5 | Epic: 2
```

#### US-006 · Multi-Driver / Multi-Vehicle Profile Overview
```
As a policyholder with multiple drivers and vehicles,
I want a single overview screen showing all drivers, vehicles, and coverage assignments,
So that I can manage my policy without navigating multiple separate screens.

Acceptance Criteria:
  GIVEN an authenticated member navigates to policy management,
  WHEN the profile overview screen loads,
  THEN all insured drivers display with name, license status, and risk tier
   AND all insured vehicles display with VIN, year, make, model, and assigned coverage tier
   AND inline Edit and Remove actions are available on each driver and vehicle card
   AND the PolicyCenter policy API populates all data within 3 seconds
   AND removing a driver or vehicle triggers a premium recalculation
       displayed before confirmation.

Priority: Medium | Points: 8 | Sprint: 6 | Epic: 2
```

#### US-007 · Driver-to-Vehicle Coverage Assignment
```
As a policyholder,
I want to assign primary drivers to specific vehicles on my policy,
So that my coverage accurately reflects who drives each vehicle.

Acceptance Criteria:
  GIVEN a policyholder is in the driver/vehicle management screen,
  WHEN they assign a driver as primary on a vehicle,
  THEN the assignment is reflected in the PolicyCenter policy record in <3 seconds
   AND a premium impact is calculated and shown before the member confirms
   AND each vehicle can have exactly one primary driver
   AND a vehicle with no primary driver assigned surfaces a warning banner.

Priority: Medium | Points: 5 | Sprint: 6 | Epic: 2
```

---

### Epic 3 — Quote-to-Buy Conversion Flow

#### US-008 · Real-Time Quote Generation via PolicyCenter
```
As a member who has completed coverage and profile steps,
I want a real-time premium quote generated immediately,
So that I can see my final monthly cost before deciding to bind.

Acceptance Criteria:
  GIVEN a member has completed coverage selection and driver/vehicle profiles,
  WHEN they advance to the quote step,
  THEN the PolicyCenter quote API generates a full premium breakdown in <3 seconds
       including: base premium, all surcharges, applicable discounts, and taxes
   AND the quote is itemised by coverage line (bodily injury, comprehensive, etc.)
   AND a quote ID is displayed and is valid for 30 days from generation
   AND if the quote API fails, the member is shown a plain-language error with a retry
       and a callback scheduling option.

Note: AC Copilot-assisted; approved by PO after architect review of PolicyCenter quote API spec.
Priority: High | Points: 21 | Sprint: 7 | Epic: 3
```

#### US-009 · Digital Policy Binding
```
As a member who has accepted a quote,
I want to bind my policy digitally in one session,
So that I'm covered immediately without printing or mailing paperwork.

Acceptance Criteria:
  GIVEN a member has accepted their quote and is at the bind step,
  WHEN they review and electronically sign the digital agreement,
  THEN the PolicyCenter bind API activates the policy within 10 seconds
   AND a policy number is displayed on screen and emailed within 2 minutes
   AND coverage is effective immediately upon bind confirmation
   AND the member is redirected to their policy dashboard with policy details
   AND the digital declarations page is available for download within 5 minutes
       of binding.

Priority: High | Points: 21 | Sprint: 9 | Epic: 3
```

#### US-010 · Conversion Funnel Abandonment Tracking
```
As a Development PO,
I want every quote-to-buy funnel step tracked with abandonment events,
So that I can identify the highest drop-off point and prioritise optimisation
work in the next sprint using real data.

Acceptance Criteria:
  GIVEN a member enters the quote-to-buy flow at any step,
  WHEN they exit the flow without completing the next action (timeout, back, or close),
  THEN an abandonment event fires within 5 seconds capturing:
       step name, time-on-step, session ID, and exit reason
   AND a weekly funnel dashboard shows conversion rate per step
   AND A/B test statistical significance is visible per variant
   AND the PO can export funnel data to CSV for sprint review preparation.

Priority: High | Points: 8 | Sprint: 8 | Epic: 3
```

---

### Epic 4 — Guidewire PolicyCenter API Integration

#### US-011 · PolicyCenter API Contract Definition Framework
```
As the primary product authority on Guidewire PolicyCenter integrations,
I want every API contract defined with clear requirements and AC before
engineering begins,
So that development teams have unambiguous specifications and no re-work occurs.

Acceptance Criteria:
  GIVEN a new PolicyCenter API endpoint is identified for a user story,
  WHEN the PO publishes the API contract specification,
  THEN the spec must include: endpoint URL and method, request/response schema,
       all error codes with plain-language descriptions, auth method,
       SLA target, and Given/When/Then acceptance criteria
   AND the spec is reviewed by the architect and approved by the PO
       before the story enters the sprint
   AND the contract is linked in the Jira story as a required artifact
   AND Copilot-drafted AC is tagged [Copilot Draft] until PO approval.

Priority: High | Points: 8 | Sprint: 1 | Epic: 4
```

#### US-012 · PolicyCenter API Error Handling & Graceful Degradation
```
As a USAA member using the digital experience,
I want the platform to handle PolicyCenter API errors gracefully,
So that a backend timeout never results in a blank screen or lost quote data.

Acceptance Criteria:
  GIVEN a PolicyCenter API call times out or returns a 5xx error,
  WHEN the member is mid-flow (coverage selection, quote, or bind step),
  THEN a plain-language error message displays within 500ms of the timeout
   AND all previously entered data is preserved in session state
   AND the member is offered a prominent Retry button and a "Schedule a callback" option
   AND the error is logged with correlation ID, timestamp, and endpoint for engineering triage
   AND no stack trace, technical error message, or raw API response is shown to the member.

Priority: High | Points: 8 | Sprint: 4 | Epic: 4
```

#### US-013 · Mid-Term Policy Endorsement via PolicyCenter
```
As an active USAA policyholder,
I want to make mid-term coverage changes online without contacting an agent,
So that I can update my policy whenever my situation changes.

Acceptance Criteria:
  GIVEN a member with an active policy initiates a coverage change or driver/vehicle addition,
  WHEN they submit the endorsement request,
  THEN the PolicyCenter endorsement API creates the mid-term change
   AND the premium adjustment (pro-rated for remaining policy term) is displayed
       before the member confirms
   AND the updated declarations page is available for download within 5 minutes
   AND the member receives an email confirmation within 2 minutes
   AND the endorsement is reflected on the policy dashboard within 60 seconds.

Priority: High | Points: 13 | Sprint: 13 | Epic: 4
```

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                  USAA Insurance Digital Experience                       │
├──────────────────────────────────────────────────────────────────────────┤
│   Member Digital Channels                                                │
│   Web (responsive) · iOS app · Android app                               │
├──────────────────────────────────────────────────────────────────────────┤
│   Experience Layer                                                       │
│   Coverage selection · Driver/vehicle profiles                           │
│   Quote generation · Policy binding · Policy management                 │
├──────────────────────────────────────────────────────────────────────────┤
│                      API Gateway                                         │
├────────────────┬───────────────┬──────────────┬──────────────────────────┤
│  Guidewire     │  Guidewire    │  Guidewire   │  Guidewire               │
│  PolicyCenter  │  PolicyCenter │  PolicyCenter│  PolicyCenter            │
│  Coverage API  │  Driver/Veh.  │  Quote API   │  Bind / Policy API       │
│  <3s SLA       │  API <3s SLA  │  <3s SLA     │  <10s bind SLA           │
├────────────────┴───────────────┴──────────────┴──────────────────────────┤
│  Supporting Services                                                     │
│  VIN Decoder API · License Validation · Payment Processing               │
│  Notification Service (email) · Document Generation (declarations page)  │
├──────────────────────────────────────────────────────────────────────────┤
│  Analytics & Monitoring                                                  │
│  Conversion funnel tracking · Abandonment events                        │
│  API performance monitoring · A/B testing framework                     │
└──────────────────────────────────────────────────────────────────────────┘

Backlog & Delivery:
  GitHub Copilot → Draft AC → PO Review → Jira → Sprint → Deploy → Measure
  PI Planning (quarterly) → Living Roadmap → Sprint Goals → DoD Gate → Release
```

---

## Guidewire PolicyCenter API Authority

As **Development PO**, primary product authority for all PolicyCenter integrations meant:

### API Contract Requirements (mandatory for every integration story)

Every PolicyCenter API contract published by the PO must include:

| Section | Required Content |
|---------|-----------------|
| Endpoint | URL, HTTP method, environment (dev/staging/prod) |
| Request schema | All request parameters with data types, required/optional flags, and example values |
| Response schema | Full response structure, all fields, data types, and example response |
| Error codes | Every possible error code with plain-language description and recommended UX handling |
| Auth method | Authentication approach (OAuth token, API key, etc.) |
| SLA target | Response time SLA (default: <3 seconds for read, <10 seconds for bind) |
| Acceptance criteria | Full Given/When/Then AC including error states, timeouts, and edge cases |
| Architect sign-off | Confirmed by architecture team before sprint entry |
| PO approval | PO sign-off required before story is marked Ready |

### PolicyCenter Integrations Owned

| API | Endpoint purpose | SLA |
|-----|-----------------|-----|
| Coverage API | Retrieve available coverage options, tiers, and pricing | <3s |
| Quote API | Generate real-time premium quote with full breakdown | <3s |
| Driver API | Add, update, and validate insured drivers | <5s (incl. license validation) |
| Vehicle API | Add vehicles, retrieve VIN data, assign coverage | <3s |
| Bind API | Activate policy, issue policy number, generate declarations | <10s |
| Policy API | Retrieve policy details, manage profiles, mid-term changes | <3s |
| Endorsement API | Process mid-term coverage changes and driver/vehicle additions | <5s |

---

## Copilot-Assisted Backlog Process

### Workflow

```
1. PO identifies a new story need (stakeholder request, funnel data, sprint retro)
2. PO enters story title and context into GitHub Copilot prompt
3. Copilot generates draft user story + Given/When/Then acceptance criteria
4. PO reviews draft: checks accuracy, measurability, edge cases, API constraints
5. PO revises AC — particularly for PolicyCenter error handling and SLA requirements
6. Reviewed story is tagged [Copilot Reviewed] and added to Jira backlog
7. Architect reviews any stories with PolicyCenter API contracts
8. Team estimates in refinement; DoR verified
9. Story enters sprint; AC is the Definition of Done gate
```

### Copilot Usage Rules

- Copilot output is always draft — never final
- All Copilot-generated AC must be reviewed and approved by the PO before sprint entry
- Drafts are tagged `[Copilot Draft]` in Jira until PO review is documented
- PolicyCenter API-specific AC (error codes, SLA thresholds, schema details) must be validated against the published API contract — Copilot cannot generate these accurately without the contract as context
- Target: ≥85% of Copilot-drafted AC accepted without major revision (measures prompt quality and review efficiency)

---

## Wireframes

All wireframes in `/wireframes/figma/`:

```
wireframes/
├── figma/
│   ├── coverage-selection-tiers.fig          — 3-tier comparison, price delta, explainer tooltip
│   ├── add-driver-flow.fig                   — License input, validation, premium impact
│   ├── vin-lookup-vehicle-add.fig            — VIN entry, auto-populate, manual fallback
│   ├── quote-summary-bind.fig                — Itemised quote, 30-day validity, accept CTA
│   ├── policy-binding-agreement.fig          — Digital agreement, sign, bind confirmation
│   ├── policy-management-dashboard.fig       — Active policy, drivers, vehicles, endorsement
│   ├── endorsement-flow.fig                  — Mid-term change, pro-rated premium, confirm
│   ├── funnel-analytics-dashboard.fig        — Step-by-step conversion, abandonment, A/B
│   ├── coverage-explainer-tooltip.fig        — Non-blocking drawer, plain-language, learn more
│   └── api-error-graceful-degradation.fig    — Error state, retry, callback option
```

**Tool:** Figma (high-fidelity) · All screens validated against PolicyCenter API response schemas and WCAG 2.1 AA

---

## KPIs & Product Metrics

### Conversion Funnel Metrics

| Step | Metric | Target |
|------|--------|--------|
| Coverage selection completion | % who complete and advance | ≥85% |
| Quote generation success rate | % where PolicyCenter returns valid quote | ≥99% |
| Quote-to-acceptance rate | % of generated quotes accepted | ≥70% |
| Quote-to-bind conversion | % of accepted quotes that bind | ≥60% |
| Bind success rate | % of bind attempts that succeed in <10s | ≥99.5% |

### API Performance Metrics

| API | SLA Target | Monitoring |
|-----|-----------|------------|
| Coverage API | <3 seconds | API performance dashboard |
| Quote API | <3 seconds | API performance dashboard |
| Driver API (incl. validation) | <5 seconds | API performance dashboard |
| VIN Decoder | <3 seconds | API performance dashboard |
| Bind API | <10 seconds | API performance dashboard |
| Policy/Endorsement API | <5 seconds | API performance dashboard |

### Delivery Metrics

| Metric | Target | Status |
|--------|--------|--------|
| Sprint velocity | 50+ points/sprint | ✅ Maintained |
| DoD adherence | 100% of stories | ✅ Maintained |
| Copilot AC approval rate | ≥85% without major revision | ✅ Achieved |
| API contracts published before sprint | 100% of integration stories | ✅ Maintained |
| Stories meeting DoR before sprint entry | ≥95% | ✅ Maintained |

---

## Tech Stack & Tools

### Core Platform
- **Guidewire PolicyCenter** — Coverage, Driver/Vehicle, Quote, Bind, Policy, Endorsement APIs

### AI Tooling
- **GitHub Copilot** — Backlog refinement, user story drafting, AC generation, quality review

### Project Management
- **Jira** — Epics, user stories, sprints, velocity tracking, backlog management
- **Confluence** — Product documentation, API contracts, PI planning notes, DoD

### Design
- **Figma** — High-fidelity wireframes, prototypes for sprint review demos and UAT

### Supporting APIs
- VIN Decoder API — Vehicle detail lookup
- License Validation API — Driver license verification
- Payment Processing — Policy premium collection at bind
- Notification Service — Email confirmations and declarations

### Agile Framework
- SAFe PI Planning (quarterly)
- Scrum ceremonies (daily through sprint review)
- Living product roadmap aligned to PI cycles

---

## Agile Ceremonies

| Ceremony | Frequency | Duration | Owner |
|----------|-----------|----------|-------|
| Daily stand-up | Daily | 15 min | PO-led |
| Sprint planning | Bi-weekly | 2 hours | PO + Team |
| Backlog refinement | Weekly | 1 hour | PO (Copilot-assisted) |
| Sprint review | Bi-weekly | 1 hour | PO |
| Sprint retrospective | Bi-weekly | 45 min | Scrum Master |
| PI planning | Quarterly | 2 days | PO + Architects + Stakeholders |
| Stakeholder feedback | Weekly | 30 min | PO |
| Architect co-design session | Weekly | 1 hour | PO + Architecture team |

---

## Team & Stakeholders

| Role | Responsibility |
|------|----------------|
| Development PO (Saad Haider) | Backlog, roadmap, API authority, ceremonies, DoD, stakeholder alignment |
| Solution Architects | PolicyCenter API design, technical solution co-design |
| Frontend Engineers | Web and mobile experience delivery |
| Backend / Integration Engineers | PolicyCenter API integration implementation |
| QA Engineers | Test plans, regression, UAT, API contract validation |
| UX/UI Designers | Figma wireframes, user flows, prototype for sprint review |
| USAA Business Stakeholders | Requirements, priorities, sprint review feedback |
| USAA Insurance SMEs | Coverage rules, regulatory requirements, business logic |

### Stakeholder Communication
- **Daily:** Stand-up status (engineering team)
- **Bi-weekly:** Sprint review demo to USAA stakeholders
- **Weekly:** Stakeholder feedback session — gathered and incorporated into backlog
- **Quarterly:** PI planning — full roadmap review with all stakeholders and architects
- **Per release:** Release notes + stakeholder notification

---

## Definition of Done

The **Development PO owns the Definition of Done** and enforces it as the final gate before every production deploy.

A story is **Done** when all of the following criteria are met:

- [ ] Code reviewed and approved by ≥1 engineer
- [ ] Acceptance criteria verified by PO (each criterion checked individually)
- [ ] QA regression test passed (web + applicable mobile platforms)
- [ ] PolicyCenter API contract validated: response schema, error codes, SLA met
- [ ] API performance benchmark met (<3s for coverage/quote/vehicle, <10s for bind)
- [ ] Accessibility check passed (WCAG 2.1 AA — automated + manual)
- [ ] Copilot-generated AC tagged `[Copilot Reviewed]` with PO approval documented
- [ ] Jira ticket updated to Done with PO sign-off notes
- [ ] Confluence release notes updated
- [ ] Stakeholder demo completed or scheduled (for major features)
- [ ] PO sign-off documented in Jira before production deploy

---

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for full guidelines — story format, Copilot AC workflow, PR process, API contract requirements, Definition of Ready, and backlog governance.

---

*Repository maintained by Muhammad Saad Haider — Development Product Owner, USAA via Apex Systems (Jul 2024 – Jun 2025)*
*[LinkedIn](https://www.linkedin.com/in/muhammad-s-haider/) · saaduhaider@gmail.com*
*Last updated: May 2026*
