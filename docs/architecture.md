# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Keep route components responsible for presentation and request state, and use the shared `getJson` API client for `/api/*` calls. Use React Router for capability routes, Bootstrap for layout, and explicit loading, empty, and accessible error states.
- Logic tier decision: Keep Express route handlers thin and put validation and MongoDB operations in the backend service layer. Convert expected client and reference errors into deliberate 4xx responses, and avoid exposing Mongoose cast errors or internal failures as 500 responses unless they are genuine server faults.
- Data tier decision: Define Mongoose schemas for users, teams, activities, and workouts in `octofit-tracker/backend/src/models`, with required fields and appropriate defaults. Seed representative records for the API capabilities and preserve unrelated existing records when seeding repeatedly.
- Activity tracking approach: Accept `userId`, `teamId`, `type`, and `minutes`; validate object IDs and verify both references exist before creating an activity. Store the referenced user/team IDs, the submitted type/minutes, calculated points, and `occurredAt`, with malformed or missing input returning 4xx responses.
- Team management approach: Require `name` and `mascot`, default `members` to an empty array, and accept/return submitted member IDs. Reject teams without a name with 400; preserve team name and mascot in create/list responses.
- Leaderboard approach: Aggregate each team's activity points, sort descending, and emit `{ teamName, totalPoints, rank }` entries with consecutive 1-based ranks.
- Workout suggestions approach: Decode and match the requested email to a user, using that user's fitness goal or recent activity types to select workouts and an explanatory reason. Return a deliberate 4xx for unknown users and ensure the first suggestion matches the user's goal/activity pattern.

## Test plan

Implement from the data tier upward: data contracts and seeding, API behavior, then presentation behavior. Run the smallest relevant test suite after each tier; run builds after the related implementation passes. MongoDB Memory Server provides isolated data for backend tests.

| Check | Command | Meaning of failure |
| --- | --- | --- |
| Data tier | `npm run test:data --prefix octofit-tracker/backend` | Mongoose validation/default/relationship contracts or idempotent seed behavior do not satisfy the data contract. |
| API/logic tier | `npm run test:api --prefix octofit-tracker/backend` | Express routes/services, validation, reference checks, aggregation, or workout matching do not satisfy the API contract. |
| Presentation tier | `npm test --prefix octofit-tracker/frontend` | Route components/API calls or accessible loading, empty, data, and error states do not satisfy the frontend contract. |
| Backend build | `npm run build --prefix octofit-tracker/backend` | Backend TypeScript or project compilation fails; fix type/build errors after contract tests pass. |
| Frontend build | `npm run build --prefix octofit-tracker/frontend` | Frontend TypeScript or Vite compilation/bundling fails; fix build errors after presentation tests pass. |

The focused backend suites should pass before advancing tiers. After the implementation changes, rerun all five checks so data/API behavior and both builds remain compatible. A 501 or route-placeholder failure usually indicates incomplete logic, while validation assertion failures identify missing or incorrect Mongoose contracts.
