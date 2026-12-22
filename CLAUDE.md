# EventHub

Full-stack event ticket booking platform built for QA training. Users browse events, book tickets, manage bookings and create events. Each user works in an isolated sandbox.

- **Frontend** (`frontend/`, port 3000): Next.js 14 App Router, React 18, TypeScript + JSX, Tailwind, React Query v5
- **Backend** (`backend/`, port 3001): Express, Prisma 5, MySQL 8, JWT auth (7-day expiry). Swagger UI at `/api/docs`
- **Tests** (`tests/`): Playwright E2E, Chromium only

## Commands

Run from the repo root.

```bash
npm run setup      # install backend and frontend dependencies
npm run db:push    # push the Prisma schema to MySQL
npm run seed       # seed the 10 static events
npm run dev        # frontend + backend
npm test           # all Playwright tests
npx playwright test tests/<file>.spec.js --reporter=line   # one file
npx playwright test -g "TC-001"                            # one test
```

Checks that CI runs on pull requests:

```bash
(cd backend && npx prisma validate && npx prisma format)   # commit the result if format changes the schema
(cd frontend && npx tsc --noEmit && npm run build)
```

Env files: copy `backend/.env.example` to `backend/.env` and `frontend/.env.local.example` to `frontend/.env.local`.

## Tests run against the hosted app

`playwright.config.ts` and the existing spec point to `https://eventhub.rahulshettyacademy.com`, not localhost. The suite does not need the local servers, and it does not exercise local code changes unless you change the URL. Some examples in the `playwright-best-practices` skill still show `http://localhost:3000`; the config is the source of truth.

Tests run serially because they share one account: `rahulshetty1@gmail.com` / `Magiclife1!`

## Architecture

- Backend layers: Routes → Validators → Controllers → Services → Repositories → Prisma. Business rules live in services.
- Services throw the errors in `backend/src/utils/errors.js`; `backend/src/middleware/errorHandler.js` turns them into HTTP responses.
- Frontend data flow: page → hook in `frontend/lib/hooks/` → module in `frontend/lib/api/`.
- `frontend/lib/api/` has parallel `.js` and `.ts` modules, and both are in use: the hooks import `bookingsApi.js` and `eventsApi.js`, while `frontend/app/bookings/page.tsx` imports `bookings.ts`. Check the import before editing one.

## Business rules

- Max 6 user-created events and 9 bookings per user. Going over the limit deletes the oldest (for bookings, preferring one from a different event).
- Booking ref is `<first letter of the event title, uppercase>-XXXXXX`. The README's `EVT-XXXXXX` is outdated.
- Available seats are computed per user from that user's bookings, so booking lowers the count and cancelling restores it without updating the event row. Exception: at the 9-booking limit with every booking on the same event, a new booking permanently reduces that event's seats.
- Refund eligibility is client-side only: 1 ticket is eligible, more than 1 is not.
- Opening another user's booking returns 403, shown as "Access Denied".
- Seeded events (`isStatic: true`) cannot be edited or deleted.

## Skills (`.claude/skills/`)

- `eventhub-domain`: business rules, API reference, user flows and UI selectors
- `playwright-best-practices`: locator, assertion and structure standards
- Run by the user: `/create-scenarios`, `/test-strategy`, `/generate-tests`, `/review-tests`

## Conventions

- Tests: plain JavaScript in `tests/<feature-name>.spec.js`, titles prefixed with the scenario ID from `docs/test-scenarios.md` (`TC-001: …`), with step comments.
- Locator priority: `data-testid` > role > label/placeholder > ID > CSS class. Keep existing `data-testid` values stable.
- No `page.waitForTimeout()`; use web-first assertions such as `expect(locator).toBeVisible()`.
- Each test is self-contained: login → action → assert.
- Backend: JavaScript with JSDoc. Frontend: TypeScript for pages and hooks, Tailwind utility classes.

## Deployment

A push to `main` triggers `deploy.yml` (production, over SSH) and `playwright.yml`. Work on a branch and open a pull request.
