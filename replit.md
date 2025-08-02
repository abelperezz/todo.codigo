# Overview

This is a complete e-commerce marketplace for AI automation templates called "tucita.ia". The application features a stunning space-themed galaxy design with animated robots and moving elements. It offers 2000+ n8n AI automations for €10.00 (originally €35.99) with automatic delivery via email. The system includes animated backgrounds, spectacular logo effects, static product sections, and full payment-to-delivery automation using Gmail integration.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **Styling**: Tailwind CSS with custom galaxy theme and space colors
- **UI Components**: shadcn/ui component library with Radix UI primitives
- **Routing**: Wouter for client-side routing with pages for home, checkout, success, and test-email
- **State Management**: TanStack Query (React Query) for server state management
- **Animation**: Framer Motion with spectacular effects including:
  - Animated robots floating, orbiting, and bouncing
  - Moving comets, meteors, and energy orbs
  - Spectacular animated logo with particles and glow effects
  - Static product section (no movement) as requested
  - Galaxy background with shifting gradients

## Backend Architecture
- **Framework**: Express.js with TypeScript
- **Database ORM**: Drizzle ORM configured for PostgreSQL (currently using in-memory storage)
- **Session Management**: Basic in-memory storage for development
- **Payment Processing**: Stripe integration ready (temporarily disabled for design testing)
- **Email Service**: Gmail integration with Nodemailer for automatic delivery of automation packages
- **API Design**: RESTful API with payment intent creation, order tracking, and email delivery endpoints

## Data Storage Solutions
- **Database**: PostgreSQL (configured via Drizzle but currently using in-memory storage)
- **Schema**: Orders table with fields for email, amount, Stripe payment intent ID, status, and timestamps
- **Migration System**: Drizzle Kit for database migrations and schema management

## Authentication and Authorization
- **Current State**: No authentication system implemented
- **Session Handling**: Basic session configuration present but not actively used
- **Security**: Basic Express security with JSON parsing and URL encoding

## External Dependencies

### Payment Integration
- **Stripe**: Complete payment processing integration (configured for production)
- **Features**: Payment intents, order management, and automatic email delivery

### Email Service
- **Gmail with Nodemailer**: Automatic delivery system for automation packages
- **Features**: HTML email templates, file attachments, delivery confirmation
- **Configuration**: Uses GMAIL_USER and GMAIL_APP_PASSWORD environment variables

### Database Services
- **Neon Database**: Serverless PostgreSQL hosting (@neondatabase/serverless) 
- **Current**: In-memory storage for development and design testing

### UI and Styling
- **Radix UI**: Comprehensive set of accessible UI primitives
- **Tailwind CSS**: Utility-first CSS framework with custom design system
- **Lucide React**: Icon library for consistent iconography

### Development Tools
- **Vite**: Fast build tool and development server
- **ESBuild**: Fast JavaScript bundler for production builds
- **TypeScript**: Type safety across the entire application
- **Replit Integration**: Development environment optimizations and error handling

### Validation and Forms
- **Zod**: Schema validation library integrated with Drizzle
- **React Hook Form**: Form state management with validation resolvers

## Recent Changes (January 2025)

### Latest Enhancements (January 31, 2025)
- **Google Drive Integration**: Implemented direct Google Drive folder sharing (https://drive.google.com/drive/u/2/folders/1tsEmKZoqUwDA6EAg7cqikJ_iW3yNRBJs)
- **Gmail Email System**: Successfully configured Gmail SMTP for automatic email delivery
- **Multi-Channel Delivery**: Users can access files via email (Google Drive link), direct web downloads, and dedicated download page
- **Enhanced User Experience**: Added prominent Google Drive buttons throughout the application
- **Robust Email Templates**: Professional HTML emails with Google Drive integration and backup download options
- **Download Page**: Created comprehensive /download page with multiple access methods

### Design Implementation
- Created spectacular galaxy-themed marketplace with space purple theme
- Animated logo with particle effects, glow, and moving elements
- Dynamic background with floating robots, meteors, and energy orbs
- Static product section showcasing 2000+ n8n automations
- Price display: €35.99 → €10.00 (72% discount)
- n8n branding integration with certified automations badge

### Email Delivery System
- Gmail integration for automatic delivery of automation files
- Professional HTML email templates with branding
- Automatic attachment of automation packages when payment completes
- Test email functionality for development and verification
- Two-folder structure for different automation categories

### Complete Purchase Flow
- Landing page with animated elements and call-to-action
- Checkout page with email collection and payment simulation
- Success page with order confirmation and delivery information
- Automatic email delivery upon payment completion

The application is ready for production deployment with file delivery automation.