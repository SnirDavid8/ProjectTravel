# ProjectTravel

A full-stack group trip planner for friends traveling together: plan the itinerary day by day, split tasks and bookings, and settle shared expenses fairly — without the spreadsheet chaos.

## Why this project

Group trips fail on logistics, not on destinations: who booked what, who paid, who owes whom, and what happens on which day. ProjectTravel keeps the route, the tasks, and the money in one place, with permissions so organizers can edit and everyone else can view.

## Planned features

- Trip itinerary organized by days, with route planning at the center
- Shared tasks and bookings per trip
- Shared expenses with fair splitting and settlement calculation
- Authentication with view/edit permissions per trip member
- Background jobs for recalculation, reminders, and summaries

## Stack

- Frontend: React, Vite, TypeScript, Tailwind CSS (shadcn/ui planned)
- Backend: Node.js and Express (next stage)
- Database: MongoDB with Mongoose (next stage; many-to-many relations between trips, members, tasks, and expenses)
- Tooling: Git with feature branches, VS Code, AI-assisted development with human review of every change

## Getting started

The frontend skeleton runs today:

```bash
cd frontend
npm install
npm run dev
```

Backend setup instructions will be added with the Express and MongoDB stage.

## Status

Actively developed in weekly stages. Stage 0 (project setup) is done. Stage 1 (project skeleton) is in progress: the frontend with Tailwind is verified, and the `@/` import alias, shadcn/ui, the Express server, and the MongoDB connection are next. Planned stages after that: authentication, trips and permissions, day-by-day itinerary, tasks, expenses and settlement, then polish and presentation.

## How I work on this

I build this project in the terminal with Git and an AI coding assistant. My role in that workflow is judgment: I review every suggested change, run it, test edge cases, and decide what actually ships. Nothing goes in just because the AI produced it.
