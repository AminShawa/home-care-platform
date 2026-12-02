# Home Care Operations Platform

Intake website, owner dashboard, and AI agent built for a home care agency in Las Vegas.

**Source:** Private (built for a client; the client's identity is not published)

## Status

| Component | Status |
|---|---|
| Client-intake website with two-step care request form | Live |
| Platform layer (CRM, client login, invoicing, payments), built on [LeadReff](https://github.com/AminShawa/leadreff) | Live |
| Owner dashboard and AI agent | Working prototype on example data |
| AI caregiver screener (chat backend) | Built, not yet deployed |
| Two-way SMS and per-client infrastructure | Planned |

## Overview

The agency had two constraints: hiring caregivers fast enough, and calling back families (especially private-pay families) before they went elsewhere. Its operations were spread across job boards, a personal phone, spreadsheets, and paper schedules. The project consolidates them into one system.

## Owner dashboard and AI agent

- **Dashboard:** daily priorities, unified messages, applicant and family pipelines, weekly schedule with call-off coverage, billing, and results by ad source
- **Agent design:** a tool-calling agent with 24 tools covering data lookup (applicants, families, schedule, invoices), pipeline and scheduling actions, and communication
- **Human-in-the-loop:** every outbound action (texts, emails, invoices, coverage requests) appears as an approval card and is sent only after the owner approves it

## Tech

React, TypeScript, Supabase, Stripe, Claude API

## Screenshots

Owner dashboard (prototype, example data)

![Home care owner dashboard](screenshots/home-care-1-owner-dashboard.png)
