# BHP Website — Frontend

**English** · [Tiếng Việt](README.vi.md)



React and TypeScript web client for tutoring-center administration and student assessment. The application consumes Management and Exam APIs through the shared gateway and is served as static assets by Nginx in Docker.

[System architecture and integration documentation](https://github.com/PhDuy2005/DoAn1_BhpWebsite)

## Features

- Management routes for users, registrations, classes, timetables, study weeks, attendance, learning resources and costs.
- Student routes for courses, schedules and learning resources.
- Exam administration routes for questions, exam creation/editing and OMR.
- Student examination and result routes.
- OpenAPI TypeScript code generation for the two backend services.

## Technology stack

React 19 · TypeScript 5.8 · Vite 6 · Ant Design · TanStack Query · React Router · Axios · Zustand · Nginx

## Integrated deployment

Use the [DoAn1_BhpWebsite](https://github.com/PhDuy2005/DoAn1_BhpWebsite) repository for the complete system and shared Docker Compose configuration.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# Edit development settings before running.
docker compose up --build -d
```

## Local development

Use Node.js 22 and npm (the Docker builder also uses Node 22). Work on branch `APIGateway_implement` and ensure the backend gateway is reachable. Install dependencies with `npm ci`.

## Configuration

| Variable | Local default / guidance |
| --- | --- |
| `VITE_APP_API_URL_MS` | http://localhost:8084 |
| `VITE_APP_API_URL_ES` | http://localhost:8084 |

Vite sets `envDir` to the **parent** of the frontend directory. In the integration checkout (`DoAn1_BhpWebsite/Project_1`), Vite reads the integration root `.env`. For a standalone clone, copy this repository's `.env.example` to `.env` in the clone's parent directory, or set the variables in the process environment before running Vite. A `.env` inside the frontend directory is not the configured Vite env directory. Avoid overwriting an existing parent `.env`.

Compose reads the integration root `.env` for interpolation and passes the two URLs as Docker build arguments. They are embedded in the browser build; rebuild after changing them. `vite.config.ts` also defines `process.env.GEMINI_API_KEY` from the parent environment. A referenced value can be embedded in client assets and exposed: do not put secrets there. Removing this definition requires a separate code change.

## Start the development server

```bash
npm ci
npm run dev
```

Open `http://localhost:3000`. For production-style local deployment, use Docker Compose from the integration repository. Vite variables are public build-time settings, not a place for secrets.

## API types and source organization

With the gateway running, execute `npm run codegen:ms` and `npm run codegen:es` to regenerate API types. The existing `npm run codegen` script invokes pnpm. React Router defines public, authenticated student and role-guarded admin routes in `src/app/router.tsx`; authorization remains the backend?s responsibility. TanStack Query manages server state and Zustand is available for client state. The source tree separates application routes (`src/app/routes/`), feature modules (`src/features/`), reusable components (`src/components/`), hooks (`src/hooks/`), library utilities (`src/lib/`) and generated API types (`src/types/`).

See the [codebase guide](docs/CODEBASE_STRUCTURE.react-spring-mysql.v2.md), [Management API guide](docs/guide/API%20Guide%200%20-%20Danh%20muc%20module.md), and [Exam API overview](docs/es-guide/API_GUIDE_0_OVERVIEW.md); verify older guides against current endpoints.

## Screenshots

Screenshots from the academic project report, with visible identifying details masked in selected images. These illustrate the report-time UI, not a verified capture of the latest HEAD.

| Landing page | Course catalog |
| --- | --- |
| ![Landing page](docs/images/screenshots/landing.png) | ![Course catalog](docs/images/screenshots/courses.png) |

| Management dashboard | Timetable management |
| --- | --- |
| ![Management dashboard](docs/images/screenshots/dashboard.png) | ![Timetable management](docs/images/screenshots/timetable.png) |

| Question bank | Exam management |
| --- | --- |
| ![Question bank](docs/images/screenshots/question-bank.png) | ![Exam management](docs/images/screenshots/exam-management.png) |

| Student exam details (before starting) | OMR paper-code and upload setup |
| --- | --- |
| ![Student exam details (before starting)](docs/images/screenshots/exam-detail.png) | ![OMR paper-code and upload setup](docs/images/screenshots/omr-upload.png) |


## Build and checks

```bash
npm run lint
npm run build
```

The build produces static assets in `dist/`. The Docker image serves them with Nginx.
