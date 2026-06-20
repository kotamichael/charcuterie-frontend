# Charcuterie Frontend

Frontend application for a modern charcuterie board ordering and event management platform.

This project is being built as a production-style portfolio application to demonstrate modern frontend engineering practices, full-stack integration, cloud deployment, and user experience design.

The application will serve as the customer-facing experience for browsing products, requesting quotes, booking events, and managing orders.

## Tech Stack

### Frontend

* Next.js 16
* React 19
* TypeScript
* Tailwind CSS 4

### API Integration

* FastAPI Backend
* REST APIs
* OpenAPI Documentation

### Deployment

* Vercel

### Planned Additions

* TanStack Query
* React Hook Form
* Zod
* Better Auth or Clerk
* Storybook
* Playwright

---

## Architecture

```text
Browser
   │
   ▼
Next.js
   │
   ▼
FastAPI Backend
   │
   ▼
PostgreSQL
```

The frontend is intentionally separated into its own repository to mirror modern production environments where frontend and backend services are independently deployed and scaled.

---

## Project Structure

```text
app/
├── page.tsx          # Home page
├── layout.tsx        # Root layout
├── globals.css       # Global styles
└── favicon.ico

public/
```

Planned structure:

```text
app/
├── page.tsx
├── layout.tsx
├── products/
├── events/
├── orders/
├── account/
└── admin/

components/
├── ui/
├── forms/
├── products/
├── orders/
└── layout/

lib/
├── api/
├── hooks/
├── types/
└── utils/
```

---

## Local Development

### Prerequisites

* Node.js 22+
* pnpm

### Install Dependencies

```bash
pnpm install
```

### Start Development Server

```bash
pnpm dev
```

Application available at:

```text
http://localhost:3000
```

---

## Environment Variables

Create:

```text
.env.local
```

Example:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

The frontend communicates with the FastAPI backend through this base URL.

---

## Planned Features

### Marketing Site

* Landing page
* Product showcase
* Service descriptions
* Contact information

### Customer Features

* Request quote workflow
* Event booking
* Order tracking
* Customer account management

### Administrative Features

* Order management dashboard
* Customer management
* Event calendar
* Revenue reporting

### Future AI Features

* Automated quote generation
* Board recommendations
* Customer segmentation
* Event planning assistance

---

## Engineering Goals

This project is intentionally designed to demonstrate skills relevant to:

* Full Stack Engineer
* Senior Software Engineer
* Data Platform Engineer
* Product Engineer

Areas of focus include:

* Modern React architecture
* Server and client components
* Type-safe API integration
* Responsive UI design
* Cloud deployment
* CI/CD
* Authentication
* Analytics instrumentation

---

## Development Milestones

### Week 1 - Frontend Foundation

* Initialized Next.js application
* Configured TypeScript
* Configured Tailwind CSS
* Established project structure
* Separated frontend and backend repositories

### Upcoming

* [ ] Design system
* [ ] Navigation layout
* [ ] API client
* [ ] Customer quote workflow
* [ ] Order management screens
* [ ] Authentication
* [ ] Analytics dashboards
* [ ] Production deployment

---

## Backend Repository

The frontend communicates with a separate FastAPI backend service responsible for:

* Customer management
* Order management
* Event scheduling
* Analytics
* AI-assisted workflows

This separation mirrors common production architectures and allows frontend and backend services to evolve independently.
