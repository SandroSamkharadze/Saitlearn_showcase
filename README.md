# Sait Learn — Digital SAT Preparation Platform

**Live Application:** [saitlearn.com](https://saitlearn.com)

Sait Learn is a full-stack Digital SAT practice platform featuring 3,400+ structured Reading, Writing, and Math questions, real-time mathematical typesetting, and user progress tracking.

> *Note: The production source repository is kept private to protect user data, payment webhook secrets, and proprietary question datasets.*

## Interface Preview

### Landing & Platform Overview
![Landing Page](./screenshots/landinginterface.png)
[](./screenshots/tiers.png)
[](./screenshots/pricing.png)

### Practice Engine
![Question Interface](./screenshots/infoandideas.png)
[](./screenshots/infoandideas2.png)
[](./screenshots/mathquestion.png)


### Performance Analytics Dashboard
![Dashboard](./screenshots/dashboard.png)

![](./screenshots/recenttests.png)

## Technical Architecture

* **Frontend:** Next.js (App Router), TypeScript, Tailwind CSS, and KaTeX for client-side LaTeX math rendering.
* **Backend & Database:** Supabase (PostgreSQL) with Row-Level Security (RLS) policies isolating per-user attempt histories and profile state.
* **Authentication:** Supabase Auth handling session management and protected routes.
* **Content Pipeline:** Automated AI-assisted question generation and validation pipeline producing 3,400+ structured SAT items.
* **Payments:** Dodo Payments integration with server-side webhook verification for subscription provisioning.
* **Deployment:** Hosted on Vercel with edge caching and automated production builds.
