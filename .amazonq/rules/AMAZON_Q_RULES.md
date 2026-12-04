# Amazon Q Developer Rules for Smart Appointment Slot Optimizer

## 🎯 Project Context
This is an enterprise-grade appointment scheduling system with dynamic slot generation. The backend uses NestJS + Prisma + PostgreSQL, and the frontend uses Next.js 14 + Tailwind CSS.

---

## 🏗️ Architecture Principles

### Backend Architecture (NestJS)
- **Modular Design**: Each feature has its own module (auth, providers, appointments, slot-engine, etc.)
- **Request Flow**: Controller → Service → Repository (Prisma) → Database
- **Dependency Injection**: Use NestJS DI container for all services
- **Transaction Safety**: Use Prisma transactions for booking operations to prevent race conditions
- **RESTful API**: Follow REST principles with proper HTTP methods and status codes

### Frontend Architecture (Next.js 14)
- **App Router**: Use Next.js 14 App Router structure
- **Server/Client Components**: Distinguish between server and client components appropriately
- **API Integration**: All API calls through `lib/api.ts` with proper error handling
- **State Management**: Use React hooks for local state, no external state management library

---

## 📁 File Organization Rules

### Backend Structure
```
backend/src/
├── [feature]/
│   ├── [feature].module.ts      # Feature module with imports/exports
│   ├── [feature].controller.ts  # HTTP endpoints and request handling
│   ├── [feature].service.ts     # Business logic
│   ├── dto/                     # Data Transfer Objects with validation
│   │   ├── create-[feature].dto.ts
│   │   └── update-[feature].dto.ts
│   └── entities/                # (Optional) Domain entities
```

**Rules:**
- Keep each module self-contained with clear boundaries
- DTOs must use class-validator decorators for validation
- Services contain business logic, controllers only handle HTTP
- Use Prisma Client directly in services (no separate repository layer unless needed)

### Frontend Structure
```
frontend/
├── app/
│   ├── (dashboard)/            # Dashboard routes group
│   ├── [route]/
│   │   └── page.tsx            # Route page component
│   ├── layout.tsx              # Root layout
│   └── page.tsx                # Home page
├── components/
│   ├── dashboard/              # Dashboard-specific components
│   └── [Component].tsx         # Reusable components
└── lib/
    └── api.ts                  # API client with axios
```

**Rules:**
- Use route groups for related pages
- Keep components small and focused
- All API calls through `lib/api.ts`
- Use Tailwind CSS for styling (no CSS modules)

---

## 🔐 Authentication & Security

### JWT Authentication
- **Token Storage**: Frontend stores JWT in localStorage
- **Token Validation**: Backend validates on every protected route using JwtAuthGuard
- **Password Hashing**: Always use bcrypt with salt rounds (10)
- **Never**: Store plain text passwords or expose JWT_SECRET

### Role-Based Access Control
- **Roles**: ADMIN (Provider) and USER (Patient)
- **Guards**: Use `@Roles()` decorator with RolesGuard
- **Enforcement**: Check roles in guards, not in service logic

### Security Checklist
- ✅ Validate all inputs using DTOs with class-validator
- ✅ Use Prisma ORM to prevent SQL injection
- ✅ Configure CORS to allow only frontend domain
- ✅ Never expose sensitive data in error messages
- ✅ Use HTTPS in production

---

## 💾 Database Rules (Prisma + PostgreSQL)

### Schema Management
- **Migrations**: Always create migrations for schema changes
- **Naming**: Use camelCase for fields, PascalCase for models
- **Relations**: Define both sides of relationships explicitly
- **Indexes**: Add indexes for frequently queried fields

### Prisma Best Practices
```typescript
// ✅ Good: Use transactions for critical operations
await prisma.$transaction(async (tx) => {
  const appointment = await tx.appointment.create({ ... });
  await tx.notification.create({ ... });
});

// ✅ Good: Use select to fetch only needed fields
const user = await prisma.user.findUnique({
  where: { id },
  select: { id: true, email: true, name: true }
});

// ❌ Bad: N+1 queries
for (const appointment of appointments) {
  const provider = await prisma.provider.findUnique({ ... });
}

// ✅ Good: Use include or nested queries
const appointments = await prisma.appointment.findMany({
  include: { provider: true }
});
```

### Transaction Rules
- Use transactions for booking appointments (prevents double-booking)
- Use row-level locking for concurrent operations
- Always handle transaction rollback on errors

---

## 🎨 Frontend Development Rules

### Component Guidelines
```typescript
// ✅ Good: Client component with 'use client' directive
'use client';
import { useState } from 'react';

export default function BookingForm() {
  const [date, setDate] = useState('');
  // ...
}

// ✅ Good: Server component (default)
export default async function ProvidersPage() {
  const providers = await fetchProviders();
  return <div>{/* ... */}</div>;
}
```

### Styling with Tailwind
- Use Tailwind utility classes directly in JSX
- Use `clsx` or `cn` utility for conditional classes
- Follow mobile-first responsive design
- Use consistent spacing scale (4, 8, 16, 24, 32, etc.)

### API Integration
```typescript
// ✅ Good: Use api.ts helper
import api from '@/lib/api';

const response = await api.get('/providers');
const data = response.data;

// ✅ Good: Handle errors properly
try {
  await api.post('/appointments', appointmentData);
  showToast('Booking successful', 'success');
} catch (error) {
  showToast(error.response?.data?.message || 'Booking failed', 'error');
}
```

---

## 🧪 Testing & Validation

### Input Validation (Backend)
```typescript
// ✅ Always use DTOs with validation decorators
import { IsUUID, IsISO8601, IsNotEmpty } from 'class-validator';

export class CreateAppointmentDto {
  @IsUUID()
  @IsNotEmpty()
  providerId: string;

  @IsISO8601()
  @IsNotEmpty()
  startTime: string;

  @IsISO8601()
  @IsNotEmpty()
  endTime: string;
}
```

### Error Handling
```typescript
// ✅ Backend: Use NestJS exceptions
throw new ConflictException('Time slot is no longer available');
throw new NotFoundException('Provider not found');
throw new UnauthorizedException('Invalid credentials');

// ✅ Frontend: Show user-friendly messages
catch (error) {
  const message = error.response?.data?.message || 'An error occurred';
  showToast(message, 'error');
}
```

---

## ⚡ Core Algorithm: Slot Engine

### Slot Generation Logic
The slot engine is the heart of the system. When modifying:

1. **Fetch Working Hours**: Get provider's working hours for the requested date
2. **Create Time Intervals**: Generate intervals from start to end time
3. **Subtract Breaks**: Remove lunch breaks, prayer times, emergency blocks
4. **Subtract Bookings**: Remove existing appointment time slots
5. **Filter by Duration**: Only return slots that fit the service duration
6. **Return Available Slots**: Send as JSON array

### Performance Considerations
- Cache working hours and breaks for frequently accessed providers
- Use database indexes on appointment startTime and endTime
- Optimize date calculations using date-fns library
- Avoid N+1 queries when fetching related data

---

## 📝 Code Style & Conventions

### TypeScript
- Use strict mode (`"strict": true` in tsconfig.json)
- Prefer interfaces for object shapes, types for unions/intersections
- Use async/await over promises
- Avoid `any` type; use `unknown` if type is truly unknown

### Naming Conventions
- **Files**: kebab-case (e.g., `create-appointment.dto.ts`)
- **Classes**: PascalCase (e.g., `AppointmentService`)
- **Functions/Variables**: camelCase (e.g., `getAvailableSlots`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `JWT_SECRET`)
- **Interfaces**: PascalCase with 'I' prefix optional (e.g., `User` or `IUser`)

### Code Organization
```typescript
// ✅ Good: Organized imports
// 1. External libraries
import { Injectable, NotFoundException } from '@nestjs/common';
import { PrismaService } from '@/prisma/prisma.service';

// 2. Internal modules
import { CreateAppointmentDto } from './dto/create-appointment.dto';

// 3. Types/Interfaces
import { Appointment } from '@prisma/client';
```

---

## 🚀 Development Workflow

### Adding New Features

#### Backend Feature
1. Create feature module: `nest g module [feature]`
2. Create controller: `nest g controller [feature]`
3. Create service: `nest g service [feature]`
4. Create DTOs in `dto/` folder with validation
5. Update Prisma schema if database changes needed
6. Run migration: `npm run prisma:migrate dev`
7. Implement business logic in service
8. Add endpoints in controller with proper guards
9. Test with Postman or curl

#### Frontend Feature
1. Create page in `app/[route]/page.tsx`
2. Create components in `components/` if reusable
3. Add API calls in `lib/api.ts` or component
4. Style with Tailwind CSS
5. Add error handling and loading states
6. Test in browser

### Database Changes
```bash
# 1. Update schema.prisma
# 2. Create migration
npm run prisma:migrate dev --name add_new_field

# 3. Generate Prisma Client
npm run prisma:generate

# 4. Update seed.ts if needed
npm run prisma:seed
```

---

## 🐛 Debugging & Troubleshooting

### Common Issues

**Issue: "Slot already booked" race condition**
- Solution: Use Prisma transactions with row-level locking

**Issue: CORS errors in frontend**
- Solution: Check FRONTEND_URL in backend .env matches frontend URL

**Issue: JWT token expired**
- Solution: Implement token refresh or increase JWT_EXPIRES_IN

**Issue: Prisma Client not generated**
- Solution: Run `npm run prisma:generate` after schema changes

### Logging
```typescript
// ✅ Backend: Use NestJS Logger
import { Logger } from '@nestjs/common';

private readonly logger = new Logger(AppointmentService.name);

this.logger.log('Creating appointment for user: ' + userId);
this.logger.error('Failed to create appointment', error.stack);
```

---

## 📦 Dependencies Management

### Backend Key Dependencies
- `@nestjs/core`, `@nestjs/common` - NestJS framework
- `@nestjs/jwt`, `@nestjs/passport` - Authentication
- `@prisma/client` - Database ORM
- `bcrypt` - Password hashing
- `class-validator`, `class-transformer` - Validation
- `date-fns`, `date-fns-tz` - Date handling

### Frontend Key Dependencies
- `next` - Next.js framework
- `react`, `react-dom` - React library
- `axios` - HTTP client
- `tailwindcss` - Styling
- `lucide-react` - Icons
- `recharts` - Charts

### Adding Dependencies
```bash
# Backend
cd backend && npm install [package]

# Frontend
cd frontend && npm install [package]
```

---

## 🌍 Environment Variables

### Backend Required Variables
```env
DATABASE_URL="postgresql://..."  # PostgreSQL connection
JWT_SECRET="..."                 # Secret for JWT signing
JWT_EXPIRES_IN="7d"             # Token expiration
PORT=3000                        # Server port
NODE_ENV="development"           # Environment
FRONTEND_URL="http://..."        # CORS configuration
```

### Frontend Required Variables
```env
NEXT_PUBLIC_API_URL="http://localhost:3000/api"
```

**Rules:**
- Never commit `.env` files
- Use `.env.example` for documentation
- Validate required env vars on startup
- Use different values for dev/staging/production

---

## 📊 API Design Principles

### RESTful Endpoints
```
GET    /api/providers           # List all providers
GET    /api/providers/:id       # Get single provider
POST   /api/providers           # Create provider
PATCH  /api/providers/:id       # Update provider
DELETE /api/providers/:id       # Delete provider
```

### Response Format
```typescript
// ✅ Success Response
{
  "id": "uuid",
  "name": "Dr. Smith",
  "email": "smith@example.com"
}

// ✅ Error Response
{
  "statusCode": 400,
  "message": "Validation failed",
  "error": "Bad Request"
}

// ✅ List Response
{
  "data": [...],
  "total": 100,
  "page": 1,
  "limit": 10
}
```

### HTTP Status Codes
- `200 OK` - Successful GET, PATCH
- `201 Created` - Successful POST
- `204 No Content` - Successful DELETE
- `400 Bad Request` - Validation error
- `401 Unauthorized` - Authentication required
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Resource not found
- `409 Conflict` - Booking conflict, duplicate resource
- `500 Internal Server Error` - Unexpected error

---

## 🎯 Performance Optimization

### Backend Optimization
- Use database indexes on frequently queried fields
- Implement pagination for list endpoints
- Use `select` in Prisma queries to fetch only needed fields
- Cache static data (working hours, services) with Redis (future)
- Use database connection pooling

### Frontend Optimization
- Use Next.js Image component for images
- Implement lazy loading for large lists
- Debounce search inputs
- Use React.memo for expensive components
- Minimize bundle size by code splitting

---

## 📚 Documentation Requirements

### Code Documentation
```typescript
/**
 * Generates available time slots for a provider on a specific date
 * 
 * @param providerId - UUID of the provider
 * @param date - ISO 8601 date string (YYYY-MM-DD)
 * @param duration - Service duration in minutes
 * @returns Array of available time slots
 * @throws NotFoundException if provider not found
 */
async getAvailableSlots(providerId: string, date: string, duration: number) {
  // Implementation
}
```

### When to Document
- Complex algorithms (slot engine)
- Public API endpoints
- Non-obvious business logic
- Configuration options
- Deployment procedures

---

## 🚨 Critical Rules (Never Break)

1. **Never store plain text passwords** - Always use bcrypt
2. **Never commit .env files** - Use .env.example instead
3. **Never expose JWT_SECRET** - Keep it secure
4. **Always use transactions for bookings** - Prevent race conditions
5. **Always validate inputs** - Use DTOs with class-validator
6. **Never use `any` type** - Use proper TypeScript types
7. **Always handle errors** - Use try-catch and proper error responses
8. **Never delete user data without confirmation** - Implement soft deletes if needed
9. **Always test booking flow** - It's the core feature
10. **Never bypass authentication** - Always use guards on protected routes

---

## 🎓 Learning Resources

### NestJS
- Official Docs: https://docs.nestjs.com
- Authentication: https://docs.nestjs.com/security/authentication

### Prisma
- Official Docs: https://www.prisma.io/docs
- Best Practices: https://www.prisma.io/docs/guides/performance-and-optimization

### Next.js
- Official Docs: https://nextjs.org/docs
- App Router: https://nextjs.org/docs/app

---

## 📞 Support & Maintenance

### Before Making Changes
1. Read the README.md for project overview
2. Check existing code patterns in similar features
3. Review Prisma schema for database structure
4. Test locally before committing

### After Making Changes
1. Test the feature manually
2. Check for TypeScript errors: `npm run build`
3. Update documentation if needed
4. Commit with clear, descriptive messages

---

**Last Updated**: 2024
**Maintained By**: Amazon Q Developer for Smart Appointment Slot Optimizer
