# Institute Device Management System

## Overview

This is a comprehensive device management system designed for educational institutions to track classrooms, devices (computers, monitors, cables, etc.), and maintenance incidents. The application enables staff to manage hardware inventory, software configurations, hardware upgrades, and incident reporting with role-based access control (admin, professor, student).

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Tooling:**
- React with TypeScript for type safety
- Vite as the build tool and development server
- Wouter for client-side routing (lightweight alternative to React Router)
- TanStack Query (React Query) for server state management and caching
- React Hook Form with Zod for form validation

**UI Design System:**
- Shadcn/ui component library with Radix UI primitives
- Tailwind CSS for styling with custom design tokens
- Material Design-inspired aesthetic focused on data density and clarity
- Full dark/light mode support with custom color palette
- Typography: Inter for UI, JetBrains Mono for technical details

**Component Architecture:**
- Reusable UI components in `client/src/components/ui/`
- Feature-based page organization in `client/src/pages/`
- Custom hooks for authentication (`useAuth`) and other shared logic
- Centralized query client configuration with custom fetch wrapper

### Backend Architecture

**Server Framework:**
- Express.js with TypeScript
- RESTful API design pattern
- Middleware for logging, JSON parsing, and error handling

**Database Layer:**
- PostgreSQL database via Neon serverless
- Drizzle ORM for type-safe database access
- Schema-first design with Drizzle Zod for runtime validation
- Connection pooling via `@neondatabase/serverless`

**Database Schema:**
- `users` - User accounts with role-based access (admin/professor/student)
- `classrooms` - Physical classroom locations and metadata
- `devices` - Hardware inventory (computers, monitors, cables, etc.)
- `computerHardware` - Detailed computer specifications
- `computerSoftware` - Software installation tracking
- `computerUpgrades` - Hardware upgrade history
- `incidents` - Issue tracking and maintenance records
- `sessions` - Session storage for authentication

**Storage Layer:**
- Abstract storage interface pattern for database operations
- CRUD operations encapsulated in storage module
- Type-safe queries using Drizzle ORM's query builder

### Authentication & Authorization

**Authentication Provider:**
- Replit Auth via OpenID Connect (OIDC)
- OAuth2/OIDC flow with automatic user provisioning
- Passport.js strategy for session management

**Session Management:**
- PostgreSQL-backed session store using `connect-pg-simple`
- HTTP-only, secure cookies with 7-day TTL
- Session secret from environment variables

**Authorization Model:**
- Role-based access control (RBAC) with three tiers:
  - **Admin**: Full access to all features including user management
  - **Professor**: Can create/edit classrooms, devices, and incidents
  - **Student**: Read-only access to view data

**Middleware:**
- `isAuthenticated` - Verifies user session
- `isAdmin` - Restricts access to admin-only routes
- `isAdminOrProfessor` - Allows admin and professor access

### API Structure

**Endpoints:**
- `GET /api/auth/user` - Fetch current authenticated user
- `GET /api/classrooms` - List all classrooms
- `POST /api/classrooms` - Create classroom (professor+)
- `PATCH /api/classrooms/:id` - Update classroom (professor+)
- `DELETE /api/classrooms/:id` - Delete classroom (professor+)
- `GET /api/devices` - List all devices
- `POST /api/devices` - Create device (professor+)
- Similar CRUD patterns for incidents, computer hardware, software, and upgrades
- `GET /api/users` - List users (admin only)
- `PATCH /api/users/:id/role` - Update user role (admin only)

**Response Patterns:**
- JSON responses for all API endpoints
- Standard error format with status codes
- Query invalidation on mutations for cache freshness

## External Dependencies

### Core Services

**Database:**
- Neon PostgreSQL serverless database
- Connection string via `DATABASE_URL` environment variable
- WebSocket support for real-time connections

**Authentication:**
- Replit Auth OIDC provider
- Issuer URL: `https://replit.com/oidc` (configurable)
- Client ID from `REPL_ID` environment variable

### Third-Party Libraries

**UI Components:**
- Radix UI primitives for accessible components
- Lucide React for icons
- date-fns for date formatting

**State Management:**
- TanStack Query for server state
- React Hook Form for form state
- Zod for schema validation

**Development Tools:**
- Replit-specific Vite plugins for development experience
- TypeScript for type checking
- ESBuild for production builds

### Environment Variables

Required environment variables:
- `DATABASE_URL` - PostgreSQL connection string
- `SESSION_SECRET` - Secret for session encryption
- `REPL_ID` - Replit application identifier
- `ISSUER_URL` - OIDC issuer URL (optional, defaults to Replit)
- `REPLIT_DOMAINS` - Allowed domains for the application