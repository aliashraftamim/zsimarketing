# ZSI Marketing

A Next.js marketing / booking web app for a chauffeur car service: a hero section with a car booking form, a quick price check, a fleet showcase, and a professional chauffeurs section, with login and persisted auth state.

**Live site:** https://zsimarketing.vercel.app

## Features

- **Hero with booking form** — Landing hero section with an integrated car booking form for quick service access.

- **Quick Price Check** — A section to check pricing details quickly.

- **Discover Our Fleet** — Showcase of the vehicles available for booking.

- **Professional Chauffeurs** — Section introducing the chauffeur team.

- **Auth** — Login flow under the `(auth)` route group, with form validation and error handling, and user token state persisted with Redux Persist.

- **Responsive UI** — Tailwind CSS layout designed to work across desktop, tablet, and mobile.

## Tech stack

- Next.js 14 (App Router) + React 18 + TypeScript

- Redux Toolkit, React Redux, Redux Persist for state and persisted auth tokens

- Tailwind CSS

- React Icons

## Setup

```bash
git clone https://github.com/aliashraftamim/zsimarketing.git
cd zsimarketing
npm install
npm run dev
```

Then open http://localhost:3000.

Other scripts:

```bash
npm run build   # production build
npm run start   # run the production build
npm run lint    # Next.js ESLint
```

## Project structure

```text
src/
├── app/                   # App Router: layout, globals.css, not-found
│   └── (mainLayout)/      # main pages, including (auth)/ login routes
├── components/
│   ├── homePage/          # Hero, QuickPriceCheck, DiscoverFleet,
│   │                      # ProfessionalChauffeurs
│   ├── Shared/  commonHeading/  ui/
├── redux/                 # Redux store and slices
├── providers/             # app providers (store / persistence)
├── services/Auth/         # auth service calls
├── config/  constents/  types/
```

## Notes

- Auth and booking actions depend on the backend API the app is configured to call; the marketing sections render without it, but login and booking submission need that API reachable.
