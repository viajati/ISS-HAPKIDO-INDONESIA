# ISS Hapkido Indonesia

**Injury Surveillance System | Sports Health Informatics**

A web application supporting injury reporting, verification, education and analytics for Hapkido Indonesia. Developed as a freelance software project.

## Core capabilities

- Injury report submission, drafts and reporting history
- Report verification and user administration
- Coach, regional and national dashboards
- Cross-tabulation, data visualization and analytical reporting
- Injury education modules and user guidance
- Account registration, email verification and password recovery

## Technology

| Layer | Stack |
| --- | --- |
| Application | Next.js, React, TypeScript |
| Database and authentication | Supabase / PostgreSQL |
| Analytics | SQL, Chart.js, Recharts |
| Data processing | Papa Parse, SheetJS |
| Interface | Tailwind CSS, Radix UI |

## Architecture

```mermaid
flowchart LR
    A[Authorized users] --> B[Next.js interface]
    B --> C[API routes]
    C --> D[Supabase / PostgreSQL]
    D --> E[Reporting and analytics]
    E --> B
```

## Repository guide

- `src/app/`: application pages and API routes
- `src/components/`: reporting, dashboards, education and account interfaces
- `public/assets/`: educational and branding assets
- Root SQL scripts: database functions and maintenance scripts

## Local development

Use the existing pnpm lockfile and authorized development configuration.

```bash
pnpm install --frozen-lockfile
pnpm dev
```

Supabase configuration and appropriate database permissions are required. Do not run database maintenance scripts against production without review.

## Data privacy

Injury reports may contain sensitive health information. Use synthetic or authorized test records for demonstrations. Do not publish production records or credentials.

## Project status

Live application. Documentation changes do not alter application logic or deployment configuration.
