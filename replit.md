# Kem's Antiques & Collectables

## Overview

Kem's Antiques & Collectables is a vintage e-commerce web application for browsing and purchasing antique items. The application features a curated collection of antiques including vintage audio equipment, timepieces, books, furniture, and other collectables. The design embraces a vintage aesthetic with elegant typography and a warm color palette that reflects the nature of the business.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React with TypeScript, using Vite as the build tool and development server.

**Routing**: Client-side routing implemented with Wouter, a lightweight React router. The application includes routes for Home, Shop, About, and Contact pages.

**UI Component Library**: The application uses shadcn/ui components built on top of Radix UI primitives. This provides accessible, customizable components with consistent styling through Tailwind CSS.

**Design System**:
- Typography uses Google Fonts: Playfair Display (headings), Lora (body text), and Cormorant Garamond (accents)
- Tailwind CSS with custom theme configuration for consistent spacing, colors, and responsive design
- Color scheme features warm, vintage-inspired tones defined through CSS custom properties
- Component variants defined using class-variance-authority for consistent UI patterns

**State Management**: TanStack Query (React Query) for server state management and data fetching. The application uses a custom query client configuration with specific caching and refetching strategies.

**Styling Approach**: 
- Utility-first CSS with Tailwind
- Custom CSS variables for theming
- Responsive design with mobile-first breakpoints
- Vintage aesthetic with elevated shadow effects and warm color palette

### Backend Architecture

**Server Framework**: Express.js running on Node.js with TypeScript.

**Development Setup**: 
- The application uses Vite's middleware mode in development for HMR and fast refresh
- Custom logging middleware tracks API request duration and responses
- Raw body capture for webhook handling (particularly for payment processing)

**Storage Layer**: 
- Abstract storage interface (`IStorage`) with initial in-memory implementation (`MemStorage`)
- Designed to be swapped with database-backed implementation
- Current schema defines a basic User model with username and password

**Database Schema**: 
- Drizzle ORM configured for PostgreSQL (via Neon serverless driver)
- Schema location: `shared/schema.ts`
- Migration output directory: `./migrations`

**API Design**: Routes are prefixed with `/api` and registered through a centralized routing function. The storage interface is injected into route handlers for data operations.

### Data Storage Solutions

**ORM**: Drizzle ORM chosen for type-safe database queries with PostgreSQL.

**Database Provider**: Configured to use Neon serverless PostgreSQL (via `@neondatabase/serverless` package).

**Schema Validation**: Zod schemas generated from Drizzle tables for runtime validation of insert operations.

**Session Storage**: `connect-pg-simple` package included for PostgreSQL-backed session storage (configuration pending).

### Authentication and Authorization

The application includes foundational authentication infrastructure:
- User schema with username and password fields
- Storage methods for user creation and retrieval
- No authentication implementation currently active (routes are empty)

Planned approach appears to be session-based authentication given the inclusion of `connect-pg-simple` for session storage.

### External Dependencies

**Payment Processing**: Stripe integration prepared with `@stripe/stripe-js` and `@stripe/react-stripe-js` packages (implementation pending).

**UI Components**: 
- Radix UI primitives for accessible component foundations
- Lucide React for iconography
- React Hook Form with Zod resolvers for form validation
- date-fns for date manipulation
- cmdk for command palette interface

**Development Tools**:
- Replit-specific plugins for development banner, cartographer, and runtime error overlay
- TypeScript for type safety across client and server
- ESBuild for server-side bundling in production

**Fonts**: Google Fonts (Playfair Display, Lora, Cormorant Garamond) loaded via CDN in the HTML template.

**Assets**: Static assets including storefront images and generated product images stored in `attached_assets` directory and imported directly into components.

## Deployment

The application is configured for deployment as a standalone website using Replit's Autoscale deployment.

**Deployment Type**: Autoscale - automatically scales based on traffic and usage, ideal for web applications with variable traffic patterns.

**Build Process**: 
- Frontend: Vite builds and bundles the React application
- Backend: ESBuild bundles the Express server
- Output: All production files are compiled to the `dist` directory
- Build command: `npm run build`

**Production Server**: 
- Runs the Express server serving both the API and the pre-built frontend
- Start command: `npm start` (runs `NODE_ENV=production node dist/index.js`)
- Port: 5000 (required for Replit deployments)

**To Publish**:
1. Click the "Publish" button in the Replit workspace
2. The build process will automatically run
3. The website will be deployed and accessible via a public URL
4. Custom domains can be configured in the deployment settings

**Note**: The current setup uses in-memory storage. For production use, consider connecting a PostgreSQL database through Replit's database provisioning for persistent data storage.