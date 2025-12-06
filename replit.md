# Overview

Pocket Health Coach is an AI-powered preventive healthcare assistant focused on early detection and daily management of chronic disease risks including diabetes, hypertension, and cardiovascular conditions. The application is built as a full-stack web platform using React for the frontend and Express.js for the backend, with support for multi-channel communication through WhatsApp, SMS, IVR, and smartphone apps.

The website serves as the primary interface for user onboarding, education, and administration, featuring pages for explaining the service, technology overview, user registration, community features, AI health chat, meal logging with photo analysis, symptom tracking, and an admin dashboard for healthcare providers.

# Recent Changes (December 2024)

- **OpenAI GPT-5 Integration**: All AI features now use GPT-5 for health coaching, meal analysis, symptom interpretation, and weekly summaries
- **Twilio Multi-Channel**: Full integration with WhatsApp, SMS, and voice calls for communication
- **Meal Logging Page**: Complete meal logging with photo upload and AI-powered nutritional analysis
- **Symptom Tracking Page**: Symptom reporting with severity assessment and AI-powered risk interpretation  
- **Admin Dashboard**: Upgraded with real-time data from API, patient monitoring, and alert management
- **User Registration**: Full database persistence with welcome message delivery via preferred channel

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **Routing**: Wouter for lightweight client-side routing
- **UI Components**: Radix UI primitives with shadcn/ui component library for consistent design
- **Styling**: Tailwind CSS with CSS custom properties for theming
- **State Management**: TanStack Query for server state and data fetching
- **Form Handling**: React Hook Form with Zod validation schemas

## Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **Development**: tsx for TypeScript execution in development
- **Production Build**: esbuild for server bundling, Vite for client assets
- **API Structure**: RESTful endpoints with /api prefix
- **Middleware**: Custom logging, JSON/URL-encoded body parsing, error handling

## Data Layer
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Schema**: Users, meal logs, symptom reports, coaching messages, health summaries, routing alerts, gamification points
- **Storage Interface**: Abstracted storage layer with PostgreSQL implementation
- **Database Provider**: Neon Database (serverless PostgreSQL)
- **Migrations**: Drizzle Kit for schema migrations and database management

## Frontend Pages
- **Home** (`/`): Landing page with feature highlights
- **How It Works** (`/how-it-works`): User flow explanation
- **Technology** (`/technology`): Tech stack overview
- **Get Started** (`/get-started`): User registration with health profile collection
- **Health Chat** (`/chat`): AI-powered health coaching interface
- **Meals** (`/meals`): Meal logging with photo upload and nutritional analysis
- **Symptoms** (`/symptoms`): Symptom tracking with AI-powered risk assessment
- **Community** (`/community`): Peer support and gamification features
- **Admin** (`/admin`): Healthcare provider dashboard with patient monitoring

## API Endpoints

### User Management
- `POST /api/users/register` - Register new user with health profile
- `GET /api/users` - List all users (admin)
- `GET /api/users/:id` - Get user by ID

### Health Coaching
- `POST /api/chat` - Send message to AI health coach (authenticated or guest)
- `GET /api/chat/history/:userId` - Get chat history for user

### Meal Logging
- `POST /api/meals` - Log a meal (text or photo-based)
- `GET /api/meals/:userId` - Get meal history for user
- `POST /api/meals/analyze-photo` - Analyze meal photo with AI vision

### Symptom Tracking
- `POST /api/symptoms` - Report symptoms with severity
- `GET /api/symptoms/:userId` - Get symptom history for user
- `POST /api/symptoms/interpret` - Get AI interpretation of symptoms

### Analytics & Admin
- `GET /api/analytics/summary` - Get analytics summary (total users, active users, alerts)
- `GET /api/routing/alerts` - Get all routing alerts
- `POST /api/routing/create-alert` - Create a routing alert for high-risk user

### Communication
- `POST /api/webhooks/twilio/incoming` - Handle incoming Twilio messages

# External Dependencies

## Database Services
- **Neon Database**: Serverless PostgreSQL hosting (@neondatabase/serverless)
- **Drizzle ORM**: Type-safe database toolkit with PostgreSQL dialect

## AI and Communication Services
- **OpenAI GPT-5**: Conversational AI for health coaching, meal analysis, symptom interpretation
- **Twilio**: Multi-channel messaging (WhatsApp, SMS, voice calls)

## UI and Component Libraries
- **Radix UI**: Headless component primitives for accessibility
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide Icons**: Icon library for consistent iconography
- **Framer Motion**: Animation library for smooth transitions
- **Google Fonts**: Inter font family for typography

## Development Tools
- **Replit Integration**: Development environment plugins for cartographer and dev banner
- **Date Handling**: date-fns for date manipulation
- **Validation**: Zod schemas for runtime type validation
- **Build Tools**: Vite, esbuild, PostCSS with autoprefixer

## Authentication and Security
- **Session Storage**: PostgreSQL-backed sessions with connect-pg-simple
- **Data Validation**: Zod schemas for input validation
- **Privacy by Design**: User consent tracking and data encryption

# Development Commands

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run db:push      # Push schema changes to database
npm run db:studio    # Open Drizzle Studio for database inspection
```

# Environment Variables

- `DATABASE_URL` - PostgreSQL connection string
- `OPENAI_API_KEY` - OpenAI API key for GPT-5
- `SESSION_SECRET` - Session encryption secret
- `TWILIO_ACCOUNT_SID` - Twilio account SID
- `TWILIO_AUTH_TOKEN` - Twilio auth token
- `TWILIO_PHONE_NUMBER` - Twilio phone number for SMS/voice
- `TWILIO_WHATSAPP_NUMBER` - Twilio WhatsApp number
