# Product Requirements Document (PRD)

# AM PrintTrack ERP

Version: 1.0
Status: Draft
Project Type: Web Application + Desktop Application (Future)
Company: AM Printers

---

# 1. Overview

AM PrintTrack ERP is a complete Printing Management System designed specifically for AM Printers. The system aims to replace manual paperwork and traditional record-keeping by digitizing the company's daily operations.

Initially, the software will focus on Delivery Challan Management but is designed to grow into a complete ERP solution capable of managing production, labour, salaries, expenses, analytics, reports, and business insights.

The software will consist of:

- Public Website
- Private Admin Portal

---

# 2. Problem Statement

Currently, all delivery challans and production records are maintained manually on paper.

This causes:

- Difficulty searching previous records
- Duplicate entries
- Risk of losing documents
- Time-consuming challan creation
- No production analytics
- Difficult expense tracking
- Poor labour management
- No centralized database

The objective is to digitize the complete workflow.

---

# 3. Objectives

The system should:

- Replace manual challan creation
- Maintain company-wise records
- Generate professional PDF challans
- Track production
- Track labour attendance
- Calculate salaries
- Track business expenses
- Generate reports
- Provide business analytics
- Store everything securely in PostgreSQL

---

# 4. Target Users

Primary Users

- Company Owner
- Production Manager
- Office Staff
- Accountant

Future Users

- Factory Supervisor
- Sales Department
- HR Department

---

# 5. Product Structure

The project consists of two major sections.

## A. Public Website

Purpose:

Company branding and customer information.

Pages

- Home
- About Us
- Services
- Portfolio
- Contact Us
- Admin Login

The website should represent the AM Printers brand professionally.

---

## B. Admin Portal

Name:

AM PrintTrack ERP

Purpose:

Internal business management system.

Accessible only through login.

No public registration.

---

# 6. Authentication

Features

- Login Only
- No Signup
- Users manually inserted into database
- Secure password hashing
- JWT Authentication
- Session Management
- Logout

Future

- Role Based Access Control

Roles

- Owner
- Admin
- Manager
- Employee

---

# 7. Dashboard

After login users enter the dashboard.

Dashboard should display

- Today's Production
- Monthly Production
- Pending Jobs
- Completed Jobs
- Total Companies
- Total Challans
- Labour Present Today
- Revenue Summary
- Expense Summary

Include:

- Cards
- Graphs
- Charts
- Quick Actions

---

# 8. Company Management

Instead of traditional folders, the interface should resemble Google Drive.

Each folder represents one client/company.

Example

📁 Nike

📁 Outfitters

📁 Ideas

📁 J.

Functions

- Create Company
- Edit Company
- Delete Company
- Search Company
- Open Company

---

# 9. Delivery Challan Module

Each company folder contains its own challans.

Functions

- Create Challan
- Edit Challan
- Delete Challan
- View Challan
- Download PDF
- Print PDF

Each challan contains

- Unique PO Number
- Company Name
- Date
- Number of Bags
- Garment Quantities

Sizes

- Small
- Medium
- Large
- XL
- 2XL

Future sizes can be added dynamically.

---

# 10. PDF Generation

Every challan automatically generates a printable PDF.

PDF should contain

- Company Name
- PO Number
- Date
- Quantity Table
- Number of Bags
- Signature Area
- Footer

Users can

- Download
- Print
- View

---

# 11. Labour Management

Manage all labour records.

Features

- Add Labour
- Edit Labour
- Delete Labour
- Search Labour

Store

- Name
- Phone
- Address
- Joining Date
- Salary

---

# 12. Attendance

Attendance should use a calendar interface.

Status

- Present
- Absent
- Late
- Half Day
- Leave

Generate

- Daily Report
- Monthly Report

---

# 13. Salary Module

Automatically calculate salary.

Include

- Attendance
- Overtime
- Bonus
- Deductions

Generate Salary Slip

Future

- Bank Transfer Integration

---

# 14. Daily Production

Track production daily.

Store

- Company
- Job Name
- Total Quantity
- Printed Quantity
- Remaining Quantity
- Completion Status

---

# 15. Expenses

Track business expenses.

Categories

- Labour
- Color
- Chemicals
- Rent
- Electricity
- Transportation
- Maintenance
- Miscellaneous

Generate

- Monthly Report
- Yearly Report

---

# 16. Analytics

Dashboard should provide

Production

Revenue

Expenses

Attendance

Company Performance

Charts

- Daily
- Weekly
- Monthly
- Yearly

---

# 17. Reports

Generate reports in

- PDF
- Excel

Filter

- Date
- Company
- PO Number
- Labour

---

# 18. Search

Global search.

Search by

- Company
- PO Number
- Labour
- Expense
- Date
- Job

---

# 19. Notifications (Future)

Reminder System

Examples

- Pending Jobs
- Salary Due
- Low Stock
- Unfinished Orders

---

# 20. Database

Database

PostgreSQL

ORM

Prisma

Tables

- Users
- Companies
- Challans
- Challan Items
- Labour
- Attendance
- Salaries
- Expenses
- Production
- Reports

---

# 21. Technology Stack

Frontend

- React
- TypeScript
- Tailwind CSS
- ShadCN UI
- Framer Motion

Backend

- Node.js
- Express.js
- TypeScript

Database

- PostgreSQL
- Prisma ORM

Authentication

- JWT
- bcrypt

PDF

- Puppeteer

Charts

- Recharts

Deployment

Frontend

- Vercel

Backend

- Railway / Render

Database

- Supabase PostgreSQL

---

# 22. Design Principles

The software should feel

- Modern
- Clean
- Fast
- Responsive
- Professional
- Premium

The dashboard should look similar to modern ERP systems.

---

# 23. Future Enhancements

- Inventory Management
- Raw Material Tracking
- Customer Management
- Invoice Generation
- GST/Tax Support
- Barcode Generation
- QR Code Tracking
- Stock Alerts
- Multi-Branch Support
- WhatsApp PDF Sharing
- Email Integration
- Mobile Application
- Dark Mode
- Cloud Backup
- Audit Logs
- Multi-language Support

---

# 24. Success Metrics

The system will be considered successful if it can

- Reduce manual paperwork by over 90%
- Generate challans within seconds
- Retrieve any historical record instantly
- Maintain accurate production history
- Simplify salary and attendance management
- Provide actionable business analytics
- Improve overall operational efficiency

---

# 25. Project Vision

AM PrintTrack ERP is intended to become a complete ERP platform for printing businesses.

The long-term vision is to transform it into a scalable commercial product that can be adopted by multiple printing companies while maintaining a modern user experience, high performance, and enterprise-grade reliability.
