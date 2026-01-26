---
stepsCompleted: [step-01-init, step-02-discovery, step-03-success, step-04-journeys, step-05-domain, step-06-innovation, step-07-project-type, step-08-scoping, step-09-functional, step-10-nonfunctional, step-11-polish]
inputDocuments: [product-brief-ResolutionTracker-2026-01-25.md]
documentCounts:
  briefCount: 1
  researchCount: 0
  brainstormingCount: 0
  projectDocsCount: 0
workflowType: 'prd'
classification:
  projectType: web_app
  domain: productivity
  complexity: medium
  projectContext: greenfield
---

# Product Requirements Document - ResolutionTracker

**Author:** Soumyadeep
**Date:** 2026-01-26

## Table of Contents

1.  [Executive Summary](#executive-summary)
2.  [Success Criteria](#success-criteria)
3.  [Product Scope](#product-scope)
4.  [User Journeys](#user-journeys)
5.  [Domain-Specific Requirements](#domain-specific-requirements)
6.  [Innovation & Novel Patterns](#innovation--novel-patterns)
7.  [Web App Specific Requirements](#web-app-specific-requirements)
8.  [Functional Requirements](#functional-requirements)
9.  [Non-Functional Requirements](#non-functional-requirements)

---

## Executive Summary

**ResolutionTracker** is an intelligent, accountability-focused habit tracking web app designed to bridge the gap between setting resolutions and achieving them. Unlike passive tracking apps that rely entirely on user willpower, ResolutionTracker reduces friction through **Zero-UI Logging** (chat/email-based) and enforces consistency via **Social Enforcement Protocols** (automated weekly reports to human partners).

Targeted at busy professionals who suffer from "analysis paralysis," the system leverages AI to provide "Smart Defaults"—instantly generating structured plans from vague goals—and acts as a proactive accountability partner. The primary differentiator is the shift from passive recording to active, socially-reinforced coaching.

---

## Success Criteria

### User Success
*   **Habit Consistency:** Measuring the percentage of active weeks where logging occurred, aiming to establish a consistent rhythm rather than just goal completion.
*   **Relative Improvement Index:** Tracking user sentiment via periodic check-ins ("Are you better off today than when you started?") to measure perceived value.

### Business Success
*   **AI Smartness (Plan Acceptance):** Targeting >70% acceptance rate for AI-generated plans/templates without major manual overhaul, validating the AI's "understanding" of the user.
*   **Helpfulness Ratio:** Achieving positive "Yes" responses to periodic "Is this helping you track effectively?" pop-ups.

### Technical Success
*   **System Reliability:** Ensuring basic system stability for V1 (standard web app uptime).
*   **Email Delivery:** Reliable success rates for the weekly partner emails (critical loop feature).

---

## Product Scope

### MVP - Minimum Viable Product (Phase 1)
**Strategy:** "Core Loop MVP" - Prioritizing the Goal Setting → Logging → Reporting cycle.
*   **Generative Plan Onboarding:** Chat interface to accept high-level goals and output structured JSON plans.
*   **Natural Language Logger:** Omnichannel text/voice input parsing via PWA.
*   **The Accountability Loop:** Automated weekly email generation to partners.
*   **Basic User Profile:** Goal storage, active plan, logging history.

### Growth Features (Phase 2)
*   **Proactive Nudges:** AI initiating contact based on user patterns (mid-week check-ins).
*   **Partner Dashboard:** Dedicated UI for accountability partners to view history.
*   **Data Export:** Self-service JSON/CSV download.

### Vision (Phase 3)
*   **Wearable Integration:** Passive tracking via Apple Health/Fitbit.
*   **"The Coach":** Advanced data analysis to suggest proactive plan modifications.

---

## User Journeys

### Journey 1: The "Zero-Friction" Onboarding (Primary User)
**Persona:** Alex, the Busy Professional.
**Context:** It's Jan 2nd. Alex is motivated but overwhelmed.

1.  **Trigger:** Alex opens the web app on his phone.
2.  **Action:** Types: "I want to lose 5kg by March without cooking complicated meals."
3.  **System Response:** AI generates a JSON plan: "Daily: 20m Walk, No Sugar. Weekly: 3 Gym sessions."
4.  **Confirmation:** Alex clicks "Accept". No forms, no dates to config.
5.  **First Log:** That evening, he replies to the welcome email: "Walked 20 mins."
6.  **Result:** System logs it. Alex feels immediate capability without admin overhead.

### Journey 2: The Accountability Loop (Secondary User)
**Persona:** Sarah, Alex's Gym Buddy.
**Context:** She wants to help but forgets to ask Alex.

1.  **Trigger:** Sunday, 9 AM. System scheduled job triggers.
2.  **Action:** Sarah receives email: "Alex's Weekly Report - Week 1: 3/3 Gym Sessions completed!"
3.  **Reaction:** Surprised and impressed.
4.  **Intervention:** She texts Alex: "Saw your report! Crushing it!"
5.  **Result:** Social reinforcement delivered. Alex feels watched (positively) and motivated.

### Journey 3: The Maintenance Cycle (Admin/Ops)
**Persona:** Developer/Admin.
**Context:** Ensuring AI validity.

1.  **Trigger:** System alert: "High rejection rate on 'Weight Loss' info."
2.  **Investigation:** Admin views anonymized chat logs.
3.  **Fix:** Admin tweaks System Prompt to "prioritize walking for beginners."
4.  **Result:** Rejection rate drops without code deployment.

---

## Domain-Specific Requirements

### AI Safety & Compliance
*   **Medical Guardrails:** System prompt must instruct AI to detect medical keywords and output "Consult a Professional" disclaimer.
*   **User-Friendly Disclaimers:** Interface presents general wellness disclaimers ("For information only") without blocking friction.

### Data Privacy & Sovereignty
*   **Journal Encryption:** All user entry text (goals, daily logs) encrypted at rest in the database.
*   **Data Portability:** "Download My Data" button (JSON/CSV) to prevent lock-in fears.

---

## Innovation & Novel Patterns

### Detected Innovation Areas
*   **Frictionless Logic (Zero-UI):** Treating the "Logger" as a conversation rather than a form.
*   **Context-Aware Defaults:** Eliminating the "Blank Page" problem by having AI generate the *entire* plan instantly.
*   **Social Enforcement Protocol:** Automating the accountability loop to make social pressure a feature.

### Market Context
*   **Differentiation:** Bridges the gap between **Manual Trackers** (High Friction) and **Generic AI** (No Memory/Accountability).

### Validation Approach
*   **Engagement Rate:** Measure replies to "Welcome" email vs. web UI usage.
*   **Acceptance Rate:** Measure how often AI plans are accepted as-is.

### Risk Mitigation
*   **AI Hallucination:** Mitigated by Admin "System Prompt" controls.
*   **Email Fatigue:** Mitigated by strictly limiting partner emails to Weekly summaries.

---

## Web App Specific Requirements

### Architecture Overview
*   **Pattern:** Single Page Application (SPA) for app-like feel.
*   **Offline Strategy:** Service Worker caching for shell + LocalStorage for draft logs.
*   **Rendering:** Hybrid (SSR for public pages/SEO, CSR for dashboard).

### Platform Support
*   **Browsers:** Modern "Evergreen" browsers (Chrome, Safari, Edge, Firefox).
*   **Mobile:** Optimized for iOS Safari (Add to Homescreen) and Android Chrome.

### Technical Constraints
*   **Connectivity:** Standard REST API over HTTPS (V1).
*   **Accessibility:** Target WCAG 2.1 Level AA (Contrast & Touch Targets >44px).

---

## Functional Requirements

### 1. Authentication & User Management
*   **FR-01:** User can sign up using Email/Password.
*   **FR-02:** User can log in and maintain a persistent session (JWT/Session).
*   **FR-03:** User can reset their password via email link.
*   **FR-04:** User can update their profile settings (Timezone, Partner Email).

### 2. Onboarding & AI Planning
*   **FR-05:** User can input goals via natural language chat during onboarding.
*   **FR-06:** System must parse inputs and generate a structured JSON Plan (Daily Habits, Weekly Targets).
*   **FR-07:** User can "Accept" the generated plan to make it active.
*   **FR-08:** User can "Regenerate" the plan with feedback (e.g., "Make it easier").

### 3. Daily Logger (PWA)
*   **FR-09:** User can view their "Today's Plan" on the dashboard.
*   **FR-10:** User can log activities via free-text input (e.g., "Walked 5km").
*   **FR-11:** System must interpret text logs to mark specific Habits as "Completed".
*   **FR-12:** (PWA) The Logger interface must function without an internet connection, queuing logs for sync.

### 4. Accountability Engine
*   **FR-13:** System must aggregate logs into a "Weekly Summary" at a scheduled time.
*   **FR-14:** System must send the Weekly Summary email to the configured Partner Email address.
*   **FR-15:** System must handle "No Activity" scenarios (e.g., send "Missed Week" report).

### 5. Admin & Ops
*   **FR-16:** Admin can view anonymized system logs to debug AI parsing errors.
*   **FR-17:** Admin can update the System Prompt template for the AI planner without code deployment.

---

## Non-Functional Requirements

### Performance & Responsiveness
*   **Latency:** Critical UI interactions (logging) must feel instant (<100ms) using optimistic UI updates.
*   **Load Time:** App Shell must load in under 2 seconds on 4G.
*   **AI Latency:** Plan generation can take up to 10s, but must show a "Thinking..." indicator.

### Security (User Data Protection)
*   **Encryption:** All journal entries encrypted at rest (Azure SQL TDE).
*   **Auth:** Secure HTTP-only cookies for session management.
*   **Safety:** AI System Prompt protected from "Prompt Injection" attacks.

### Reliability & Hosting (Azure Cost-Optimized)
*   **Availability:** Target 99.5% uptime for Production.
*   **Cost Efficiency:** Architecture must fit within Azure "Free Tier" or "Shared" plans for POC phase (<$15/mo).
    *   *Stack:* Azure Static Web Apps + Azure Functions + Azure SQL (Free) or CosmosDB (Free).
*   **Scalability:** Serverless architecture to handle 0-100 concurrent users auto-scaling.
