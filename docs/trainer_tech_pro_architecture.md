# System Architecture: Trainer Tech Pro

## Overview

Trainer Tech Pro is a SaaS platform designed for solopreneurs in the fitness industry. It provides scheduling, payments, CRM, messaging, and program delivery with a focus on simplicity, flexibility, and support for parent-child workflows.

## Architecture Goals

- Launch quickly using pre-integrated tools
- Scale modularly as revenue grows
- Minimize maintenance for non-technical users
- Support flexible integrations and extensibility
- Secure data, especially youth-related information

## High-Level System Components

### 1. **Frontend**

- **Technology**: React + Tailwind CSS + Expo (mobile optional)
- **Functionality**:
  - Trainer dashboard (session packs, clients, settings)
  - Client portal (session booking, program view)
  - Parent portal (book for child, manage info)
- **Hosting**: Railway or Vercel

### 2. **Backend**

- **Technology**: Supabase (PostgreSQL, RLS, Functions, Auth)
- **Functionality**:
  - Auth: email/password or magic links
  - Session credit management (decrement on booking)
  - Role-based access: parent, trainer, child
  - Session pack logic (validity, limits)
  - API wrappers for Stripe, Acuity, ConvertKit

### 3. **Database Schema (Key Tables)**

- `users` — includes parent/trainer/child roles
- `sessions` — bookings, status, timestamps
- `session_packs` — purchased packages + remaining credits
- `children` — child profiles linked to parents
- `programs` — linked to Notion templates or files
- `community_tags` — map ConvertKit tags to community groups

### 4. **Integrations**

| Tool | Purpose |
|------|---------|
| **Stripe** | Checkout, payment tracking |
| **PayPal** | Optional payments |
| **Acuity API** | Booking and calendar syncing |
| **Google Calendar** | Alternate scheduling |
| **ConvertKit** | CRM, automations, onboarding |
| **MailerLite** | Alternate CRM option |
| **Verbal.ai** | Async voice messaging |
| **Notion / Docs** | Program delivery |
| **Telegram** | Lightweight community group hosting |

### 5. **Security & Privacy**

- Supabase Row-Level Security (RLS) to isolate data
- Parent-child scoping: children cannot access payment or booking details
- Auth policies by role type
- Stripe Webhooks secured via signature validation
- Audit logging for sensitive operations

### 6. **Scalability & Maintenance**

- Deploy using Railway for simple CI/CD
- Modular functions (e.g., `bookSession()`, `useCredits()`)
- Future-ready for native app integration
- Extendable via Zapier or webhook events

## Future Enhancements

- Native mobile app with offline support
- AI assistant for program suggestions and retention nudges
- Progress dashboard and charting
- In-app community threads (replaces Telegram)
- Group session waitlists and credit refund logic
- Marketplace for public trainer profiles

## Deployment Stack

| Layer | Tool |
|-------|------|
| Frontend | React, Tailwind, Expo (optional) |
| Backend | Supabase |
| Hosting | Railway |
| CRM | ConvertKit / MailerLite |
| Payments | Stripe / PayPal |
| Scheduling | Acuity / Google Calendar |
| Messaging | Verbal.ai, email |
| Docs | Notion, Google Docs |
| Automation | ConvertKit, Zapier (optional) |

## Diagrams

*(Placeholder: ERD and component diagram should be created using dbdiagram.io or Mermaid syntax)*

## Appendix

- All user flows mapped in PRD
- Stripe & ConvertKit integration playbooks
- Supabase schema design draft (if needed)

