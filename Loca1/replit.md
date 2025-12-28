# Community Market (Loca)

## Overview
A community marketplace web application where users can buy, sell, and find work from their neighbors. Built with a Node.js/Express backend and React frontend.

## Project Architecture
- **Frontend**: React + Vite + TailwindCSS with Radix UI components
- **Backend**: Express.js server with session-based authentication (Passport.js)
- **Database**: PostgreSQL with Drizzle ORM
- **Build System**: Vite for frontend, esbuild for server bundling

## Directory Structure
```
/client        - React frontend (Vite)
  /src
    /components - UI components
    /hooks      - Custom React hooks
    /lib        - Utilities
    /pages      - Page components
/server        - Express backend
  auth.ts      - Authentication setup
  db.ts        - Database connection
  routes.ts    - API routes
  vite.ts      - Vite dev server integration
/shared        - Shared code between client/server
  schema.ts    - Drizzle database schema
  routes.ts    - Shared route definitions
/script        - Build scripts
```

## Key Commands
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run db:push` - Push database schema changes

## Database Schema
- **users** - User accounts with username/password
- **products** - Marketplace product listings
- **jobs** - Job/gig postings
- **requests** - Community requests for help/services

## Features
- User registration and authentication
- Product marketplace with WhatsApp contact
- Job listings with salary information
- Community request board

## Environment
- Port: 5000 (both frontend and backend)
- Database: PostgreSQL (DATABASE_URL)
