# Development Rules

# AM PrintTrack ERP

Version: 1.0

---

# Purpose

This document defines the development standards, coding rules, architecture boundaries, libraries, and best practices for AM PrintTrack ERP.

Every contributor and AI coding assistant must follow these rules to maintain consistency, scalability, security, and code quality.

---

# 1. General Rules

- Write clean, modular, and maintainable code.
- Prefer readability over clever code.
- Follow SOLID principles where applicable.
- Avoid code duplication (DRY).
- Keep components and functions small and focused.
- Write reusable code whenever possible.
- Separate business logic from UI.
- Never hardcode sensitive values.

---

# 2. Tech Stack (Must Use)

## Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- ShadCN UI
- Framer Motion
- React Router
- React Hook Form
- TanStack Query
- Axios
- Recharts

## Backend

- Node.js
- Express.js
- TypeScript
- Prisma ORM
- PostgreSQL
- JWT
- bcrypt
- Zod
- Puppeteer

---

# 3. Libraries to Avoid

Do NOT use unless explicitly approved.

## Frontend

- jQuery
- Bootstrap
- Material UI
- Redux (use Context API or Zustand if needed)
- Moment.js (use date-fns)
- Any unmaintained library

## Backend

- Sequelize
- TypeORM
- Callback-based libraries
- Deprecated packages

---

# 4. Folder Rules

Every feature should have its own folder.

Do not place unrelated files together.

Example

```
components/

pages/

hooks/

services/

controllers/

routes/

middlewares/

utils/
```

Never create "misc" or "temp" folders.

---

# 5. Component Rules

Each React component should have a single responsibility.

Avoid components larger than ~300 lines.

Split large pages into reusable components.

Prefer composition over inheritance.

---

# 6. API Rules

Frontend MUST NEVER communicate directly with PostgreSQL.

Flow

```
Frontend

↓

REST API

↓

Express

↓

Prisma

↓

PostgreSQL
```

Never bypass the backend.

---

# 7. API Response Format

Every API should return a consistent response.

Success

```json
{
  "success": true,
  "message": "Challan created successfully",
  "data": {}
}
```

Error

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": []
}
```

Avoid inconsistent response structures.

---

# 8. Error Handling

Always handle errors gracefully.

Never expose internal server errors to users.

Backend

- Use centralized error middleware.
- Return proper HTTP status codes.
- Log unexpected errors.

Frontend

- Show user-friendly messages.
- Prevent application crashes.
- Display loading and empty states.

---

# 9. Validation Rules

Validate all incoming data.

Frontend

- Required fields
- Data types
- Input length
- Basic formatting

Backend

- Never trust frontend validation.
- Validate every request using Zod.
- Reject invalid requests with clear messages.

---

# 10. Authentication Rules

- No Signup page.
- Login only.
- Passwords must be hashed using bcrypt.
- Never store plain-text passwords.
- Use JWT for authentication.
- Protect all private routes.
- Implement automatic logout on expired tokens.

---

# 11. Authorization Rules

Every protected endpoint must verify:

- User authentication
- User permissions
- User role (future support)

Never assume a user has access.

---

# 12. Database Rules

- Use Prisma for all database access.
- Never write raw SQL unless absolutely necessary.
- Use transactions for multi-step operations.
- Enforce foreign keys and constraints.
- Use UUIDs for primary keys.

---

# 13. PDF Rules

All PDFs must be generated on the backend.

Never generate official challans on the frontend.

Generated PDFs should be:

- Printable
- Consistent
- Professional
- Branded

---

# 14. File Upload Rules

Allowed

- Company Logo
- Profile Images
- PDF Reports (future)

Not Allowed

- Executable files
- Scripts
- Unknown file types

Validate:

- MIME type
- File size
- Extension

---

# 15. UI Rules

The UI should be:

- Responsive
- Modern
- Professional
- Consistent
- Accessible

Use:

- Cards
- Tables
- Modals
- Drawers
- Toast notifications

Avoid inconsistent spacing and colors.

---

# 16. Animation Rules

Use Framer Motion only.

Animations should be:

- Smooth
- Fast
- Purposeful

Avoid excessive or distracting animations.

---

# 17. Form Rules

Every form must include:

- Validation
- Loading state
- Disabled submit during processing
- Success feedback
- Error feedback

Never allow duplicate submissions.

---

# 18. Logging Rules

Log:

- Server errors
- Authentication failures
- Important actions (future audit logs)

Never log:

- Passwords
- JWT tokens
- Sensitive user data

---

# 19. Naming Conventions

## Files

Use kebab-case.

Example

```
login-page.tsx

company-card.tsx

challan-form.tsx
```

## Components

PascalCase.

```
LoginPage

DashboardCard

CompanyFolder
```

## Variables

camelCase.

```
companyName

challanNumber
```

## Constants

UPPER_SNAKE_CASE.

```
MAX_FILE_SIZE

JWT_SECRET
```

---

# 20. Git Rules

Use feature branches.

Examples

```
feature/login

feature/dashboard

feature/challan-module

fix/auth-bug

refactor/api
```

Commit messages

```
feat:

fix:

refactor:

docs:

style:

test:
```

---

# 21. Security Rules

Never expose:

- .env
- API keys
- Database credentials
- JWT secret
- Passwords

Enable:

- CORS
- Helmet
- Rate limiting
- Input sanitization

---

# 22. Performance Rules

- Lazy load pages.
- Optimize images.
- Avoid unnecessary re-renders.
- Use pagination for large datasets.
- Cache server state with TanStack Query.

---

# 23. Accessibility Rules

Ensure:

- Keyboard navigation
- Proper labels
- Sufficient color contrast
- Semantic HTML
- Screen reader compatibility where feasible

---

# 24. Testing Rules (Future)

Write tests for:

- Authentication
- API endpoints
- Business logic
- PDF generation
- Critical UI components

---

# 25. API Boundaries

Frontend is responsible for:

- UI
- Forms
- Navigation
- Client-side validation
- Displaying data

Backend is responsible for:

- Authentication
- Authorization
- Business logic
- Database access
- PDF generation
- Validation
- Report generation

Database is responsible for:

- Data persistence
- Relationships
- Constraints
- Transactions

No layer should perform another layer's responsibilities.

---

# 26. Features to Build

- Public Website
- Authentication
- Dashboard
- Company Management
- Delivery Challan Management
- PDF Generation
- Labour Management
- Attendance
- Salary Management
- Production Tracking
- Expense Management
- Reports
- Analytics
- Settings

---

# 27. Features to Avoid (Until Planned)

Do NOT implement without approval:

- Payment Gateway
- Online Customer Portal
- Live Chat
- AI Features
- Machine Learning
- GraphQL
- Microservices
- WebSockets
- Multi-tenancy
- Inventory Module
- Mobile App

These features may be added in future phases.

---

# 28. Code Quality Checklist

Before merging any feature:

- Code compiles without errors.
- No TypeScript errors.
- No ESLint warnings.
- No unused imports or variables.
- Proper error handling implemented.
- Validation completed.
- Responsive UI verified.
- API documented if changed.
- Code follows this document.

---

# 29. Guiding Principle

Every decision should prioritize:

1. Security
2. Maintainability
3. Scalability
4. Performance
5. User Experience
6. Code Readability

If a solution is clever but difficult to maintain, choose the simpler and more maintainable approach.
