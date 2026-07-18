# System Architecture

# AM PrintTrack ERP

Version: 1.0

---

# 1. Introduction

This document defines the complete architecture of the AM Printers ecosystem, which consists of two interconnected systems:

1. Public Website (AM Printers)
2. Private ERP Portal (AM PrintTrack ERP)

Although both are deployed together, they serve different purposes while sharing the same backend infrastructure and PostgreSQL database.

---

# 2. Overall System Architecture

```
                         Internet
                             │
                             ▼
                 www.amprinters.com
                             │
          ┌──────────────────┴──────────────────┐
          │                                     │
          ▼                                     ▼
 Public Website                        Admin Portal
 (AM Printers)                    (AM PrintTrack ERP)
          │                                     │
          └──────────────┬──────────────────────┘
                         │
                    REST API (HTTPS)
                         │
                Express.js Backend
                         │
                  Prisma ORM Layer
                         │
                   PostgreSQL Database
```

---

# 3. Public Website Architecture

Purpose:

- Company Branding
- Customer Information
- Marketing
- Lead Generation
- Contact Information

The website is publicly accessible without authentication.

### Website Pages

```
Home

About Us

Services

Products

Portfolio / Gallery

Contact Us

Admin Login
```

### User Flow

```
Visitor

↓

Homepage

↓

Explore Company Information

↓

Contact Company

OR

↓

Admin Login

↓

Redirect to ERP Login
```

---

# 4. ERP Portal Architecture

The ERP Portal is the operational heart of the company.

Purpose:

- Delivery Challan Management
- Labour Management
- Attendance
- Salary
- Production
- Expenses
- Reports
- Analytics

Only authenticated users can access this section.

---

# 5. ERP User Flow

```
Open Website

↓

Admin Login

↓

Login Page

↓

Authentication

↓

Dashboard

↓

Choose Module

├── Companies
├── Challans
├── Labour
├── Attendance
├── Salary
├── Production
├── Expenses
├── Reports
└── Settings
```

---

# 6. Delivery Challan Flow

```
Dashboard

↓

Companies

↓

Open Company Folder

↓

Create Challan

↓

Fill Challan Form

↓

Save to Database

↓

Generate PDF

↓

View / Download / Print
```

---

# 7. Labour Flow

```
Dashboard

↓

Labour

↓

Select Employee

↓

Attendance Calendar

↓

Mark Attendance

↓

Monthly Attendance

↓

Salary Calculation
```

---

# 8. Expense Flow

```
Dashboard

↓

Expenses

↓

Add Expense

↓

Choose Category

↓

Save

↓

Monthly Reports

↓

Analytics
```

---

# 9. Analytics Flow

```
Production

Attendance

Expenses

Revenue

↓

Dashboard Analytics

↓

Daily

Weekly

Monthly

Yearly Graphs
```

---

# 10. Application Layers

The application follows a layered architecture.

```
Presentation Layer

↓

Business Logic Layer

↓

Data Access Layer

↓

Database Layer
```

---

## Presentation Layer

Technology

- React
- TypeScript
- Tailwind CSS
- ShadCN UI
- Framer Motion

Responsibilities

- UI
- Forms
- Navigation
- Validation
- Charts

---

## Business Layer

Technology

- Node.js
- Express.js
- TypeScript

Responsibilities

- Authentication
- Validation
- Business Rules
- PDF Generation
- Report Generation

---

## Data Layer

Technology

- Prisma ORM

Responsibilities

- Database Queries
- Relationships
- Transactions

---

## Database Layer

Technology

- PostgreSQL

Responsibilities

- Persistent Storage
- Relations
- Constraints
- Indexes

---

# 11. Authentication Architecture

```
Login Page

↓

Username + Password

↓

Backend

↓

bcrypt Verify

↓

JWT Generated

↓

Client Stores Token

↓

Protected Routes

↓

Dashboard
```

There will be:

- No Signup
- No Public Registration

Users are manually created by the owner.

---

# 12. Folder Architecture

```
Company

│

├── Challan 001

├── Challan 002

├── Challan 003

└── Challan 004
```

The folders are virtual folders represented by database records rather than physical filesystem directories.

---

# 13. Database Architecture

Core Tables

```
Users

Companies

Challans

ChallanItems

Labours

Attendance

Salary

Production

Expenses

Reports

Settings
```

All modules are connected through foreign key relationships.

---

# 14. API Architecture

The frontend communicates only with the backend through REST APIs.

Example

```
POST /auth/login

GET /companies

POST /companies

GET /companies/:id

POST /challans

PUT /challans/:id

DELETE /challans/:id

GET /reports

GET /dashboard

POST /attendance

POST /expenses
```

Future versions may migrate to GraphQL if needed.

---

# 15. Frontend Folder Structure

```
frontend/

├── public/

├── src/

│   ├── assets/

│   ├── components/

│   │
│   ├── common/
│   ├── cards/
│   ├── charts/
│   ├── forms/
│   ├── modals/
│   ├── navbar/
│   ├── sidebar/
│   └── tables/

│   ├── layouts/

│   ├── pages/

│   │
│   ├── Home/
│   ├── About/
│   ├── Contact/
│   ├── Login/
│   ├── Dashboard/
│   ├── Companies/
│   ├── Challans/
│   ├── Labour/
│   ├── Attendance/
│   ├── Salary/
│   ├── Expenses/
│   ├── Reports/
│   └── Settings/

│   ├── hooks/

│   ├── services/

│   ├── context/

│   ├── routes/

│   ├── utils/

│   ├── types/

│   ├── constants/

│   ├── App.tsx

│   └── main.tsx
```

---

# 16. Backend Folder Structure

```
backend/

├── src/

│   ├── config/

│   ├── controllers/

│   ├── middleware/

│   ├── routes/

│   ├── services/

│   ├── repositories/

│   ├── prisma/

│   ├── models/

│   ├── utils/

│   ├── validation/

│   ├── auth/

│   ├── pdf/

│   ├── reports/

│   ├── analytics/

│   ├── constants/

│   ├── types/

│   ├── app.ts

│   └── server.ts
```

---

# 17. Database Folder

```
database/

├── schema.prisma

├── migrations/

├── seed.ts

└── backups/
```

---

# 18. Documentation Structure

```
docs/

├── PRD.md

├── ARCHITECTURE.md

├── DATABASE_SCHEMA.md

├── API_SPEC.md

├── USER_FLOW.md

├── DEVELOPMENT_ROADMAP.md

├── UI_GUIDELINES.md

└── CONTRIBUTING.md
```

---

# 19. Recommended Tech Stack

## Frontend

- React 19
- TypeScript
- Tailwind CSS
- ShadCN UI
- Framer Motion
- React Router
- React Hook Form
- TanStack Query
- Recharts
- Axios

---

## Backend

- Node.js
- Express.js
- TypeScript
- Prisma ORM
- JWT
- bcrypt
- Zod
- Multer
- Puppeteer

---

## Database

- PostgreSQL

Hosted on

- Supabase

---

## Storage (Future)

- AWS S3

or

- Cloudinary

---

## Deployment

Frontend

- Vercel

Backend

- Railway
or
- Render

Database

- Supabase PostgreSQL

---

# 20. Future Architecture

Future versions may include

- Mobile Application (React Native)
- QR Code Tracking
- Barcode Printing
- Inventory Management
- Multi-Branch Support
- Multi-Tenant ERP
- AI-based Production Forecasting
- Automated Report Generation
- WhatsApp Integration
- Email Notifications

---

# 21. Design Principles

The entire application should follow these principles:

- Modular
- Scalable
- Maintainable
- Responsive
- Secure
- Enterprise-grade
- Clean Architecture
- Component-Based Development
- Separation of Concerns
- Reusable UI Components

Every module should be independently maintainable while sharing a common authentication system, API layer, and PostgreSQL database.
