# AI Development Rules

This document provides guidelines for AI developers working on the Garage Manager application. Following these rules ensures consistency, maintainability, and adherence to the project's architectural patterns.

## Tech Stack

The application is built with the following technologies:

-   **Backend:** Python with FastAPI for the API, SQLAlchemy for the ORM, and Pydantic for data validation.
-   **Frontend:** A single-page application built with React and TypeScript, using Vite as the build tool.
-   **Database:** SQLite for local development and testing, with PostgreSQL for production. Migrations are handled by Alembic.
-   **Styling:** Tailwind CSS is used exclusively for styling all frontend components.
-   **Frontend State Management:** React Query (`@tanstack/react-query`) is the standard for managing server state (fetching, caching, mutations). Local UI state is handled with React's built-in hooks.
-   **Frontend Routing:** React Router (`react-router-dom`) is used for all client-side navigation.
-   **Frontend Forms:** React Hook Form (`react-hook-form`) is used for all form state management and validation.
-   **API Communication:** The Axios library is used for all HTTP requests from the frontend to the backend API.
-   **Containerization:** Docker and Docker Compose are used to create consistent development and production environments.
-   **Charts & Data Visualization:** The `recharts` library is used for displaying charts on the dashboard.

## Library and Framework Usage

### Backend

-   **API Endpoints:** All new API endpoints must be created within the FastAPI framework. Place new route files in the `app/routers/` directory and include them in `app/main.py`.
-   **Database Interaction:** Use the repository pattern for all database operations. Repositories are located in `app/repositories/`. Do not interact with the database directly from routers.
-   **Data Models:** Define database tables as SQLAlchemy models in the `app/models/` directory.
-   **Data Validation:** Use Pydantic schemas from `app/schemas/` for all request and response data validation.
-   **Database Migrations:** If you modify a SQLAlchemy model in `app/models/`, you must generate a corresponding Alembic migration file.

### Frontend

-   **Component Structure:** Create small, reusable components in `frontend/src/components/`. Page-level components should be placed in `frontend/src/pages/`.
-   **Data Fetching & Caching:** All server interactions (GET, POST, PATCH, DELETE) **must** be handled with React Query (`useQuery` for fetching, `useMutation` for modifying data). This ensures consistent caching, refetching, and error handling.
-   **Routing:** Use `react-router-dom` components (`<Routes>`, `<Route>`, `<Link>`, `<NavLink>`) for all navigation. Define all application routes in `frontend/src/App.tsx`.
-   **Forms:** All forms must be built using `react-hook-form` to manage state, validation, and submissions.
-   **Charts:** Use the `recharts` library for any new charts or data visualizations.

### Styling

-   **CSS:** Use Tailwind CSS utility classes directly in your JSX. Do not write custom CSS files or use inline `style` attributes.
-   **Component Libraries:** This project does not use a pre-built component library (like Material-UI or Shadcn). All components are custom-built using Tailwind CSS.

### General Rules

-   **Type Safety:** The project uses TypeScript. All new code must be strongly typed. Avoid using the `any` type. Define shared types in `frontend/src/types/index.ts`.
-   **Dependencies:** Before adding a new npm package or Python library, verify that no existing dependency can fulfill the requirement.
-   **Code Style:** Adhere to the existing code style, which is enforced by ESLint and Prettier.