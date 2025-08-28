# Adhil's MAX - Cinema Booking Application

## Overview

Adhil's MAX is a modern cinema booking application built with a React frontend and Express.js backend. The application allows users to browse films, select seats, optionally order food, and complete bookings through a multi-step interactive interface. The system features a clean, dark-themed UI built with shadcn/ui components and manages cinema data including films, seating arrangements, food items, and customer bookings.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript, using Vite as the build tool
- **UI Components**: shadcn/ui component library with Radix UI primitives
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **State Management**: React hooks for local state, TanStack Query for server state management
- **Routing**: Wouter for lightweight client-side routing
- **Form Handling**: React Hook Form with Zod validation through @hookform/resolvers

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **API Design**: RESTful endpoints for films, seats, food items, and bookings
- **Data Storage**: In-memory storage with interface abstraction for future database integration
- **Validation**: Zod schemas for request validation and type safety
- **Error Handling**: Centralized error middleware with structured error responses

### Data Models
- **Films**: Title, rating, timing, price, genre, and description
- **Seats**: Numbered seating with availability tracking
- **Food Items**: Concession stand items with pricing
- **Bookings**: Customer reservations linking films, seats, and optional food orders

### Development Environment
- **Hot Reload**: Vite development server with HMR
- **TypeScript**: Strict type checking across frontend and backend
- **Path Aliases**: Configured for clean imports (@/, @shared/)
- **Build Process**: Separate builds for client (Vite) and server (esbuild)

### Database Integration Ready
- **ORM**: Drizzle ORM configured for PostgreSQL
- **Migrations**: Drizzle Kit setup for schema management
- **Schema Definition**: Shared schema between frontend and backend
- **Connection**: Neon Database serverless driver configured

## External Dependencies

### Core Technologies
- **@neondatabase/serverless**: PostgreSQL serverless database driver
- **drizzle-orm**: Type-safe ORM for database operations
- **@tanstack/react-query**: Server state management and caching

### UI Framework
- **@radix-ui/***: Comprehensive set of UI primitives for accessible components
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Component variant management
- **lucide-react**: Icon library

### Development Tools
- **vite**: Frontend build tool and development server
- **tsx**: TypeScript execution for Node.js
- **esbuild**: Backend bundling for production
- **@replit/vite-plugin-***: Replit-specific development enhancements

### Form and Validation
- **react-hook-form**: Performant form library
- **zod**: TypeScript-first schema validation
- **drizzle-zod**: Integration between Drizzle schemas and Zod validation

### Date and Utility Libraries
- **date-fns**: Modern date utility library
- **clsx**: Conditional className utility
- **nanoid**: URL-safe unique ID generator