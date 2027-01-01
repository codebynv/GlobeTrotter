# 🌍 GlobeTrotter

<div align="center">

## Intelligent Multi-City Travel Planning Platform

**Discover destinations. Build itineraries. Track budgets. Optimize trips. Share journeys.**

<p>
  <a href="https://globetrotter-app-lime.vercel.app/">
    <img src="https://img.shields.io/badge/🚀%20Live%20Demo-GlobeTrotter-0A84FF?style=for-the-badge" alt="Live Demo">
  </a>
  <a href="https://github.com/codebynv/GlobeTrotter">
    <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github" alt="GitHub">
  </a>
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/Status-Hackathon%20Ready-success?style=for-the-badge" alt="Status">
</p>

**Odoo × LDCE Ahmedabad Hackathon 26**

</div>

---

## ✈️ What is GlobeTrotter?

Planning a multi-city trip often means switching between destination research, activity planning, calendars, budgets, and spreadsheets.

**GlobeTrotter brings that workflow into one platform.**

```text
DISCOVER
   ↓
PLAN
   ↓
OPTIMIZE
   ↓
VISUALIZE
   ↓
SHARE
```

The platform helps travelers turn multiple destinations into a structured, budget-aware and actionable journey.

---

## 🌟 Key Features

### 🔐 Authentication
- Email/password signup and login
- Persistent sessions
- Secure logout
- Protected routes
- Profile management

### 🌎 Destination Discovery
- Search cities
- Filter by region
- Explore country, popularity and cost information
- Browse curated destinations

### 🧳 Multi-City Trip Planning
- Create personalized trips
- Define start and end dates
- Set budget and currency
- Add multiple destination stops
- Edit, delete and reorder trip stops

### 🎯 Activity Planning
- Discover activities for each city
- Filter by category
- View duration and estimated cost
- Schedule activities by date and time
- Reorder or remove scheduled activities

### 🗓️ Smart Itinerary
- Day-wise organization
- City-based planning
- Chronological activity timeline
- Activity cost visibility
- Dynamic trip summaries

### 💰 Budget & Expenses
- Trip budget tracking
- Expense recording
- Category-wise breakdown
- Activity cost inclusion
- Average daily cost
- Remaining budget
- Over-budget warnings

### 📅 Calendar & Timeline
- Interactive monthly calendar
- Activity indicators
- Day-based agenda
- Timeline view
- City and activity context

### 🧠 Trip Intelligence
GlobeTrotter includes a deterministic **Trip Intelligence Engine** that evaluates the actual itinerary.

It considers:
- Budget health
- Activity density
- Travel pace
- Schedule balance
- Free vs. busy days

Example:

> ⚠️ Day 4 is overloaded with activities.

> 💡 Move one activity to a lighter day to improve the trip's pacing.

The intelligence layer is **explainable and deterministic** and does not depend on an external AI API.

### 🔗 Public Trip Sharing
- Generate public share links
- Read-only public itinerary
- Activate/deactivate sharing
- Copy-to-clipboard support
- Share without exposing private profile data

### 📋 Copy Trip
Authenticated users can copy a shared itinerary into their own account while preserving the planning structure without copying private expenses or share settings.

---

## 🧭 Complete User Journey

```text
Landing
   ↓
Signup / Login
   ↓
Dashboard
   ↓
Create Trip
   ↓
Add Cities
   ↓
Add Activities
   ↓
Build Itinerary
   ↓
Budget & Expenses
   ↓
Calendar / Timeline
   ↓
Trip Intelligence
   ↓
Share Trip
   ↓
Public Itinerary
   ↓
Copy Trip
```

---

## 🧠 Trip Intelligence

Instead of acting as a simple itinerary database, GlobeTrotter analyzes the structure of a trip.

```text
Trip Health: 86 / 100

Budget Health       ✓ Healthy
Activity Density    ⚠ High on Day 4
Travel Pace         ✓ Balanced
Schedule Balance    ✓ Good

Recommendation:
Move one activity from Day 4 to a lighter day
to improve the overall trip pace.
```

This gives users practical feedback on schedule pressure, budget health and travel pacing.

---

## 🏗️ Architecture

```text
┌───────────────────────────────┐
│          Next.js App          │
│      React + TypeScript       │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│       Data Access Layer       │
│   Auth • Trips • Activities   │
│   Expenses • Sharing • Logic  │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│           Supabase            │
│      Auth + PostgreSQL        │
│          + RLS Policies       │
└───────────────────────────────┘
```

---

## 🗄️ Database Architecture

```text
profiles
   │
   └── trips
        │
        ├── trip_stops ─── cities
        │        │
        │        └── trip_activities ─── activities
        │
        ├── expenses
        │
        └── trip_shares
```

### Main Tables

| Table | Purpose |
|---|---|
| `profiles` | User profile information |
| `trips` | User-created travel plans |
| `cities` | Curated destination catalog |
| `trip_stops` | Cities included in a trip |
| `activities` | Curated activities |
| `trip_activities` | Activities scheduled within trip stops |
| `expenses` | Trip expense records |
| `trip_shares` | Public sharing tokens |

---

## 🛡️ Security

GlobeTrotter uses **Supabase Row Level Security (RLS)** to isolate user-owned data.

- Users access their own private trips.
- Private trip data is isolated between users.
- Public shared trips are intentionally read-only.
- Share tokens can be activated or deactivated.
- Copy Trip derives ownership from the authenticated session.
- Service-role credentials are not exposed to the client.
- Environment secrets are kept outside the repository through local environment files and deployment environment variables.

---

## 🛠️ Technology Stack

### Frontend
- **Next.js 16**
- **React 19**
- **TypeScript**
- **Tailwind CSS**
- **Lucide React**

### Backend / Data
- **Supabase**
- **PostgreSQL**
- **Supabase Auth**
- **Row Level Security**

### Architecture
- Next.js App Router
- Reusable component architecture
- Centralized data-access layers
- Typed database models
- Deterministic Trip Intelligence Engine

---

## 📁 Project Structure

```text
GlobeTrotter/
│
├── public/
│
├── src/
│   ├── app/
│   │   ├── login/
│   │   ├── signup/
│   │   ├── dashboard/
│   │   ├── trips/
│   │   ├── explore/
│   │   ├── shared/
│   │   └── profile/
│   │
│   ├── components/
│   │   ├── ui/
│   │   ├── layout/
│   │   ├── trips/
│   │   ├── itinerary/
│   │   ├── explore/
│   │   ├── budget/
│   │   ├── calendar/
│   │   ├── sharing/
│   │   └── intelligence/
│   │
│   ├── context/
│   ├── lib/
│   │   ├── api/
│   │   ├── intelligence/
│   │   └── supabase/
│   │
│   └── types/
│
├── supabase/
│   ├── migrations/
│   │   └── 001_initial_schema.sql
│   └── seed.sql
│
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

---

## 🧪 Demo Dataset

The project includes curated reference data for demonstration:

- **30 cities**
- **120 activities**

The dataset supports destination discovery, activity search, itinerary construction and budget calculations.

---

## 🚀 Run Locally

### 1. Clone

```bash
git clone https://github.com/codebynv/GlobeTrotter.git
cd GlobeTrotter
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
```

**Do not commit `.env.local`.**

### 4. Start development server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

### 5. Production build

```bash
npm run build
```

---

## 🌐 Live Demo

### 🚀 Production

**https://globetrotter-app-lime.vercel.app/**

---

## 🏆 Hackathon Context

Built for the **GlobeTrotter problem statement** at the **Odoo × LDCE Ahmedabad Hackathon 26**.

The project focuses on combining:

**Real Data + Useful Intelligence + Complete Travel Workflow**

Users can move from destination discovery to itinerary creation, budgeting, optimization and sharing in one application.

---

## 📌 Project Status

**Hackathon Ready 🚀**

Core functionality implemented across:

- Authentication
- Trip CRUD
- Multi-city itinerary management
- Destination and activity discovery
- Budget and expense tracking
- Calendar and timeline
- Public trip sharing
- Copy Trip
- Trip Intelligence
- Supabase/PostgreSQL integration
- Row Level Security

---

## 👥 Team

| Role | Member |
|---|---|
| Team Leader | **Nirav Vala** |
| Team Member | **Yash Chauhan** |

---

<div align="center">

### 🌍 Plan less manually. Travel more intelligently.

**GlobeTrotter — Intelligent Multi-City Travel Planning Platform**

[🚀 Live Demo](https://globetrotter-app-lime.vercel.app/) · [📦 Repository](https://github.com/codebynv/GlobeTrotter)

</div>

## Trip-planning validation checklist

When changing a trip or itinerary workflow, verify the full lifecycle rather than only the happy path:

- Create a trip with valid start and end dates.
- Add, edit, reorder, and remove itinerary items.
- Check that date ranges and destination associations remain consistent after edits.
- Verify budget totals after adding or removing planned activities.
- Test empty, loading, and error states for Supabase-backed data.
- Confirm that refresh and a new session preserve saved trip data as expected.

For database or environment changes, document the required setup in the pull request and keep secrets out of the repository.

## Trip data integrity checks

When updating trip planning features, check that dates, destination stops, activities, and budget totals remain consistent after create, edit, reorder, and delete operations. Verify that an activity remains associated with the correct destination after stops are reordered. For Supabase-backed changes, test both an empty result and a failed request, and confirm that saved data is still present after a page refresh.

## Trip ownership and date-boundary review

For changes involving saved trips or itinerary dates, verify both access boundaries and calendar behavior:

- Confirm a signed-in user can read and modify only trips they are authorized to access.
- Check that public sharing exposes only the intended trip fields and does not grant edit access.
- Test trips that begin or end on the same date, cross month boundaries, and span a year boundary.
- Keep date-only itinerary values consistent across browser time zones; avoid shifting a planned day because of implicit UTC conversion.
- Recalculate budget summaries from the saved itinerary after edits rather than relying only on stale client state.

## Shared-trip privacy review

Before publishing a trip through a share link, verify the intended visibility boundary:

- Confirm that private notes and account-specific fields are not included in the public response.
- Test an expired, invalid, or revoked share link.
- Ensure a visitor without edit permission cannot change itinerary items or budget values.
- Check that copied trips are independent records and edits do not affect the source trip.
- Verify that unsharing a trip takes effect on subsequent requests, not only in the current browser session.

## Itinerary change review

When a trip plan is edited, verify that the affected day, destination order, dates, and linked activities remain consistent. Check how the interface handles removed stops and empty days, and make sure shared views do not expose private trip details unexpectedly.

## Budget calculation checks

For itinerary budget changes, verify how costs are grouped by trip and currency. Test missing prices, zero-cost activities, edited or deleted stops, and rounding so the displayed total reflects the current saved itinerary.

## Trip sharing lifecycle

Review the complete sharing lifecycle: create a share link, open it as a visitor, revoke it, and try the same link again. Confirm that the server enforces the current sharing state and that revocation is not only a client-side display change.

## Itinerary date-boundary review

Check itinerary behavior around calendar boundaries:

- Confirm the trip start date is not later than the end date.
- Test an itinerary that begins and ends on the same day.
- Review activities scheduled close to midnight and across time zones.
- Ensure date changes do not silently move an activity to a different trip day.
- Keep displayed dates consistent between itinerary views, summaries, and shared trip pages.
- Explain invalid date combinations before saving rather than silently correcting them.

## Itinerary edit and deletion safeguards

Review what happens when a saved trip or activity is changed:

- Confirm an edit updates the intended itinerary item rather than creating a duplicate.
- Check that deleting an activity does not remove unrelated trip data.
- Make destructive actions clear before they are confirmed.
- Recalculate trip summaries after an activity or destination is removed.
- Handle edits to a trip that is currently shared with another viewer.
- Keep the user informed when a change cannot be saved.


## Itinerary Time-Zone Display

Store itinerary timestamps in a consistent machine-readable time standard and retain the destination's time-zone identifier for display. Show local departure and arrival times with clear zone context, especially when a trip crosses time zones or daylight-saving transitions. Validate date boundaries when editing multi-city schedules.


## Currency Conversion Transparency

Store the original trip cost with its currency and keep converted display values separate. Record the exchange-rate source and effective date when conversion is used, and make it clear that displayed totals may change with rates. Avoid summing amounts from different currencies without conversion.


## Itinerary Conflict Detection

Validate that a proposed activity does not overlap another activity in the same itinerary, accounting for its start and end times. Include travel or transfer buffers where relevant, and distinguish a confirmed conflict from a tight connection warning. Re-run validation after edits to dates, times, or destinations.


## Transfer Buffer Planning

Allow realistic transfer time between activities in different parts of a city or between transport modes. Keep travel duration distinct from the activity's scheduled time, flag plans with insufficient buffers, and let users review the assumption used for each transfer. Recheck buffers when a destination or transport option changes.


## Accommodation Check-In and Check-Out

Store accommodation check-in and check-out dates separately from the overall trip dates. Validate that the check-out follows check-in, show local property times clearly, and flag gaps or overlaps when a traveler changes cities. Include enough arrival and departure context to help users plan transport around property policies.


## Trip Budget Categories

Break the trip budget into useful categories such as transport, accommodation, meals, activities, and contingency. Keep planned and actual amounts distinct, preserve each expense's currency, and show how category totals contribute to the overall estimate. Recalculate summaries after itinerary or expense edits without losing manually entered amounts.


## Trip Budget Categories

Break the trip budget into useful categories such as transport, accommodation, meals, activities, and contingency. Keep planned and actual amounts distinct, preserve each expense's currency, and show how category totals contribute to the overall estimate. Recalculate summaries after itinerary or expense edits without losing manually entered amounts.


## Transport Booking Reference Management

Keep booking references attached to the relevant transport segment and label the provider or service clearly. Avoid exposing sensitive booking details in public itinerary views, and make it easy to distinguish confirmed reservations from tentative plans. Validate reference edits and preserve the trip history when a booking changes.


## Itinerary Collaboration Permissions

Define which collaborators can view, edit, invite others, or manage a shared itinerary. Apply permissions consistently to itinerary items, notes, and booking details, and make the current access level visible to the owner. Test permission changes and invitation revocation against both existing and newly added content.
