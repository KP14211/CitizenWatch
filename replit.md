# CitizenWatch

## Overview

CitizenWatch is a civic engagement platform that enables citizens to document public infrastructure issues and ensure government accountability. The application allows users to capture photos of civic problems (like potholes, garbage, broken street lights), automatically generates official certificates with government officials' information, and shares reports on social media to promote transparency.

The platform is built as a Progressive Web App (PWA) optimized for mobile devices, designed to work seamlessly in areas with limited connectivity. It features a modern, mobile-first interface with camera integration, location services, and automated reporting workflows.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript for type safety and modern development
- **Routing**: Wouter for lightweight client-side routing
- **UI Components**: Radix UI with shadcn/ui for accessible, customizable components
- **Styling**: Tailwind CSS with CSS variables for consistent theming
- **State Management**: TanStack Query for server state management and caching
- **Mobile-First Design**: Responsive layout optimized for mobile devices with bottom navigation

### Backend Architecture
- **Runtime**: Node.js with Express.js for the REST API server
- **Language**: TypeScript throughout the entire stack for consistency
- **Database ORM**: Drizzle ORM for type-safe database operations
- **Authentication**: Replit Auth with OpenID Connect for secure user management
- **Session Management**: PostgreSQL-backed sessions with connect-pg-simple
- **File Handling**: Multer for image upload processing

### Data Storage Solutions
- **Primary Database**: PostgreSQL (configured for Neon serverless)
- **Schema Management**: Drizzle migrations with PostgreSQL dialect
- **Session Storage**: Database-backed sessions for scalability
- **File Storage**: Local file system for uploaded images (uploads/ directory)

### Core Data Models
- **Users**: Profile information with Replit Auth integration
- **Officials**: Government officials (Prime Minister and Chief Ministers by state)
- **Reports**: Civic issue reports with photos, location, and metadata
- **Sessions**: Secure session management for authenticated users

### Authentication and Authorization
- **Provider**: Replit Auth with OpenID Connect protocol
- **Session Management**: Secure HTTP-only cookies with PostgreSQL storage
- **Route Protection**: Middleware-based authentication for API endpoints
- **User Management**: Automatic user creation and profile updates

### Service Layer Architecture
- **Location Service**: Reverse geocoding using Google Maps API for address resolution
- **Certificate Service**: PDF generation for official civic issue documentation
- **Twitter Service**: Social media integration for public accountability
- **Officials Service**: Government official data management and initialization

### API Design
- **RESTful Endpoints**: Standard HTTP methods for resource management
- **Error Handling**: Centralized error middleware with proper status codes
- **File Uploads**: Multipart form data handling for image submissions
- **Response Format**: Consistent JSON responses with proper error messages

### Development and Build Tools
- **Build System**: Vite for fast development and optimized production builds
- **TypeScript**: Strict type checking across client, server, and shared code
- **Development Server**: Hot module replacement with Vite dev server
- **Code Organization**: Monorepo structure with shared types and utilities

### Mobile and Camera Integration
- **Camera Access**: Native browser camera API with fallback handling
- **Image Processing**: Client-side image capture and blob handling
- **Location Services**: Browser geolocation API with permission management
- **Progressive Web App**: Optimized for mobile installation and offline usage

## External Dependencies

### Database and Storage
- **Neon Database**: Serverless PostgreSQL database with connection pooling
- **Drizzle ORM**: Type-safe database queries and schema management
- **connect-pg-simple**: PostgreSQL session store for Express

### Authentication Services
- **Replit Auth**: OpenID Connect authentication provider
- **Passport.js**: Authentication middleware for Express
- **openid-client**: OpenID Connect client implementation

### Maps and Location Services
- **Google Maps Geocoding API**: Reverse geocoding for address resolution
- **Browser Geolocation API**: Native device location access

### Social Media Integration
- **Twitter API**: Planned integration for sharing civic issue reports
- **X (Twitter) OAuth**: Authentication for social media posting

### UI and Frontend Libraries
- **Radix UI**: Accessible React component primitives
- **Lucide React**: Modern icon library
- **TanStack Query**: Server state management and caching
- **Wouter**: Lightweight React router
- **date-fns**: Date manipulation and formatting

### Development Tools
- **Vite**: Fast build tool and development server
- **TypeScript**: Static type checking
- **Tailwind CSS**: Utility-first CSS framework
- **PostCSS**: CSS processing and autoprefixing

### File Processing
- **Multer**: Multipart form data and file upload handling
- **Sharp**: Image processing and optimization (planned)

### Monitoring and Development
- **Replit Extensions**: Development environment integration
- **Runtime Error Overlay**: Development error handling