# EventHub

## Overview

EventHub is a full-stack event management application that allows users to create, discover, and RSVP to local events. The application features user authentication, event creation and management, RSVP functionality, and a responsive web interface. Built with a modern React frontend and Express.js backend, it provides a complete platform for community event organization and participation.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **Styling**: Tailwind CSS with shadcn/ui component library for consistent design
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Routing**: Wouter for client-side routing
- **Forms**: React Hook Form with Zod validation for type-safe form handling
- **UI Components**: Radix UI primitives with custom styling through shadcn/ui

### Backend Architecture  
- **Framework**: Express.js with TypeScript
- **Session Management**: Express sessions with PostgreSQL storage via connect-pg-simple
- **Authentication**: Replit OAuth integration using OpenID Connect
- **API Design**: RESTful API endpoints with structured error handling
- **Request Logging**: Custom middleware for API request/response logging

### Database Layer
- **Database**: PostgreSQL with Neon serverless driver
- **ORM**: Drizzle ORM for type-safe database operations
- **Schema Management**: Drizzle Kit for migrations and schema management
- **Data Models**: Users, Events, RSVPs, and Sessions tables with proper relationships

### Authentication & Authorization
- **Authentication Provider**: Replit OAuth with OpenID Connect
- **Session Storage**: PostgreSQL-backed sessions with configurable TTL
- **User Management**: Automatic user creation/updates on authentication
- **Authorization**: Route-level authentication middleware with user context

### Development Workflow
- **Build System**: Vite for frontend bundling, ESBuild for backend bundling
- **Type Safety**: Shared TypeScript types between frontend and backend
- **Development Server**: Hot module reloading with integrated error handling
- **Code Quality**: TypeScript strict mode with path aliases for clean imports

## External Dependencies

### Database & Storage
- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **Session Storage**: PostgreSQL-based session persistence

### Authentication Services
- **Replit Auth**: OAuth provider integration for user authentication
- **OpenID Connect**: Standard authentication protocol implementation

### UI & Design System
- **Radix UI**: Headless UI component primitives
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide React**: Icon library for consistent iconography
- **Google Fonts**: Web fonts (Inter, DM Sans, Fira Code, Geist Mono)

### Development Tools
- **Replit Integration**: Development environment with live preview and error reporting
- **Vite Plugins**: Runtime error overlay and cartographer for enhanced development experience

### Key Libraries
- **Form Handling**: React Hook Form with Hookform Resolvers
- **Validation**: Zod for runtime type checking and validation
- **Date Handling**: date-fns for date formatting and manipulation
- **HTTP Client**: Native fetch API with custom request wrapper
- **WebSocket**: Native WebSocket implementation for Neon database connections