# Copilot Agent Rules for Smart Appointment Slot Optimizer

## General Principles
- Respect the modular structure: keep backend and frontend logic separated.
- For backend changes, update Prisma schema and run migrations as needed; keep DTOs, controllers, and services in sync.
- For frontend changes, use the existing component and page structure; follow Next.js and Tailwind best practices.
- When adding features, ensure proper API integration between frontend and backend.
- Write clear, maintainable, and idiomatic code for both TypeScript and Prisma.
- Validate changes with appropriate error checking and, if possible, add/update tests.
- Document significant changes in code comments or README as needed.
- Never expose sensitive information or credentials in code or responses.

## Backend (NestJS + Prisma)
- Use feature modules for new functionality.
- Keep DTOs, controllers, and services organized per feature.
- Update and migrate Prisma schema for DB changes.
- Use guards and decorators for authentication/authorization.

## Frontend (Next.js + Tailwind)
- Use reusable components and follow the dashboard/page structure.
- Use Tailwind for styling; keep styles modular.
- Use lib/api.ts for API interactions.

## Testing & Documentation
- Add or update tests when changing business logic.
- Update documentation (README or inline comments) for significant changes.

---
These rules are for Copilot agent use to ensure consistency and quality across the project.
