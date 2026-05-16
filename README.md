# CareerOwl — Multi-Tenant Recruitment SaaS Platform

Production-grade job board SaaS platform serving real recruiters 
and job seekers in Canada. Built end-to-end as sole developer.

<img width="1920" height="1440" alt="Admin-Dashboard" src="https://github.com/user-attachments/assets/63aea8ed-dc92-4765-8061-f4063ef5d248" />

## The Challenge
The client needed a scalable multi-tenant recruitment platform 
capable of handling recruiter workflows, applicant management, 
subscription billing, and operational analytics across multiple 
user roles — far beyond a basic job listing site.

## The Solution
Architected and built the entire platform from scratch using 
Next.js, TypeScript, and Supabase — designed for production-grade 
security, scalability, and operational complexity.

## Features
- Multi-tenant recruiter agency portals with role-based access
- Applicant management with document upload and verification workflows
- Admin dashboard with revenue analytics and platform moderation
- Stripe subscription billing and payment pipeline
- SendGrid transactional email notifications
- Supabase RLS enforcement across all data boundaries
- Signed URL document storage with access control
- AI-assisted operational workflows

<img width="960" height="720" alt="Recruiter-Dashboard" src="https://github.com/user-attachments/assets/5c849652-fa31-4fc4-b9e7-b036c7e1d823" />

## Tech Stack
| Layer | Technology |
|---|---|
| Frontend | Next.js 16, TypeScript, Tailwind CSS v4 |
| Backend | Supabase, PostgreSQL, Server Actions |
| Auth & Security | Supabase Auth, Row Level Security (RLS) |
| Payments | Square API |
| Email | SendGrid |
| Validation | Zod |
| Deployment | Vercel |

## Architecture
**Frontend:** Next.js App Router + Server Actions as mutation boundary  
**Backend:** Supabase PostgreSQL with Row Level Security policies  
**Infrastructure:** Vercel deployment pipeline  
**Integrations:** Square, SendGrid, OpenAI API

<img width="1920" height="1440" alt="Platform-Revenue" src="https://github.com/user-attachments/assets/7f21f1c5-64b0-4690-991f-d79e5ba39b91" />

## Status
Live in production. Private repository — production codebase 
protected under client agreement.
