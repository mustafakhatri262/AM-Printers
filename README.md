<div align="center">

# 🖨️ AM PrintTrack ERP

### Smart Printing. Seamless Management.

A modern ERP (Enterprise Resource Planning) system built specifically for **AM Printers** to digitize and streamline printing operations, delivery challan management, labour tracking, production monitoring, expense management, and business analytics.

---

![React](https://img.shields.io/badge/React-19-blue?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?logo=typescript)
![Node.js](https://img.shields.io/badge/Node.js-22-green?logo=node.js)
![Express](https://img.shields.io/badge/Express.js-Backend-black?logo=express)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue?logo=postgresql)
![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

---

# 📖 Overview

AM PrintTrack ERP is a complete Printing Management System designed to replace manual paperwork and improve operational efficiency within a printing company.

The system consists of two major parts:

- 🌐 **AM Printers Website** (Public Website)
- 🔐 **AM PrintTrack ERP** (Private Admin Portal)

The goal is to centralize all business operations into one modern, secure, and scalable application.

---

# ✨ Features

## 🌐 Public Website

- Modern Landing Page
- About Us
- Services
- Products
- Portfolio
- Contact Us
- Admin Login

---

## 🔒 Admin Portal

- Secure Login
- Dashboard
- Company Management
- Delivery Challan Management
- PDF Generation
- Labour Management
- Attendance System
- Salary Management
- Production Tracking
- Expense Tracking
- Reports
- Business Analytics
- Settings

---

# 🚀 Tech Stack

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

---

## Backend

- Node.js
- Express.js
- TypeScript
- Prisma ORM
- JWT Authentication
- bcrypt
- Zod
- Puppeteer

---

## Database

- PostgreSQL
- Prisma ORM

---

## Deployment

Frontend

- Vercel

Backend

- Railway / Render

Database

- Supabase PostgreSQL

---

# 🏗️ Project Architecture

```
                     Internet
                          │
                          ▼
                 AM Printers Website
                          │
                 Admin Login Button
                          │
                          ▼
                AM PrintTrack ERP
                          │
                  Express REST API
                          │
                      Prisma ORM
                          │
                     PostgreSQL
```

---

# 📂 Project Structure

```
AM-PrintTrack-ERP/

│

├── frontend/

├── backend/

├── database/

├── docs/

├── README.md

├── LICENSE

└── .gitignore
```

---

# 📚 Documentation

| Document | Description |
|-----------|-------------|
| PRD.md | Product Requirements |
| ARCHITECTURE.md | System Architecture |
| DATABASE_SCHEMA.md | Database Design |
| RULES.md | Development Rules |
| PHASES.md | Development Roadmap |

---

# ⚙️ Installation

## Clone Repository

```bash
git clone <repository-url>
```

---

## Frontend

```bash
cd frontend

npm install

npm run dev
```

---

## Backend

```bash
cd backend

npm install

npm run dev
```

---

## Database

```bash
npx prisma migrate dev

npx prisma generate
```

---

# 🔑 Authentication

- Login Only
- No Signup
- Users are manually added to the PostgreSQL database.
- Passwords are securely hashed using bcrypt.
- JWT-based authentication protects all private routes.

---

# 📈 Development Phases

- ✅ Project Setup
- ✅ Public Website
- ✅ Authentication
- ✅ Dashboard
- ✅ Company Management
- ✅ Delivery Challans
- ✅ PDF Generation
- ✅ Labour Management
- ✅ Attendance
- ✅ Salary
- ✅ Production
- ✅ Expenses
- ✅ Reports
- ✅ Analytics
- ✅ Deployment

Refer to **PHASES.md** for the detailed roadmap.

---

# 🎯 Vision

AM PrintTrack ERP aims to become a complete ERP solution for printing businesses by replacing manual workflows with a centralized digital platform.

The long-term vision includes:

- Inventory Management
- QR & Barcode Support
- Multi-Branch Support
- AI-Based Analytics
- Mobile Application
- Multi-Tenant ERP

---

# 🤝 Contributing

Contributions are welcome.

Before contributing, please read:

- RULES.md
- ARCHITECTURE.md
- PHASES.md

Follow the established coding standards and project architecture.

---

# 📄 License

This project is licensed under the MIT License.

---

<div align="center">

### Built with ❤️ for AM Printers

**AM PrintTrack ERP**

*Smart Printing. Seamless Management.*

</div>
