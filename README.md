# Home Care Agency Platform: Client Deployment (Las Vegas)

> 🔒 **Showcase repo.** This system was built for a real business and holds client data, so the source code and the client's identity are private. This page covers the engagement and what I shipped.

## The engagement
A home care business owner in the Las Vegas area had two bottlenecks: **winning new clients** and **hiring enough caregivers**. I scoped the work with her directly, then designed, built, and deployed the system, and I still operate it.

## What I built
- **Client-intake funnel:** a website and intake flow that captures families looking for care and routes them into her CRM
- **Caregiver-recruiting funnel:** a separate funnel to attract and collect caregiver applicants
- **AI caregiver screener:** an AI agent that pre-qualifies applicants before a human reviews them, so the owner spends her time on the best candidates
- **Owner dashboard:** she manages leads and applicants from her own login, powered by [LeadReff](https://github.com/AminShawa/leadreff)
- **Platform operations:** I run it as the operator, including access control, billing, and support

## Why it matters
This is forward-deployed work end to end: sit with the operator, find the real constraint, ship software into her day-to-day, and stay accountable for the results.

## Tech
React · TypeScript · Supabase · Claude API (built on the LeadReff platform)

## Screenshots
**Owner dashboard** (demo with example data): the day's priorities, new applicants, families waiting for a call back, and an AI assistant the owner can ask "who should I call first?"

![Home care owner dashboard](screenshots/home-care-1-owner-dashboard.png)
