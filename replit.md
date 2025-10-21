# Dynamic Portfolio Generator

## Overview
A full-stack web application that allows users to create professional portfolios and download them as PDF documents. Built with React, TypeScript, Express, and MongoDB (with in-memory fallback).

## Project Status
**Current Status**: Fully functional with in-memory storage
**Last Updated**: October 20, 2025

## Architecture

### Frontend (React + TypeScript)
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for client-side routing
- **State Management**: TanStack Query for server state
- **UI Components**: Shadcn UI components with Tailwind CSS
- **Forms**: React Hook Form with Zod validation
- **PDF Generation**: jsPDF with autotable plugin

### Backend (Node.js + Express)
- **Framework**: Express.js with TypeScript
- **Database**: MongoDB (with in-memory fallback)
- **Authentication**: JWT tokens with bcrypt password hashing
- **File Upload**: Multer for profile photo uploads
- **Validation**: Zod schemas shared between frontend and backend

## Features

### User Authentication
- User registration with name, email, and password
- Secure login with JWT tokens
- Password hashing with bcrypt
- Protected routes requiring authentication

### Portfolio Builder
1. **Personal Information**
   - Full name, email, phone, address
   - Short bio
   - Profile photo upload (drag & drop or click)

2. **Skills**
   - Soft skills (communication, leadership, etc.)
   - Technical skills (programming languages, frameworks, etc.)
   - Tag-based input with add/remove functionality

3. **Education** (Optional, Multiple Entries)
   - Institute name
   - Degree
   - Year of graduation
   - Grade/CGPA

4. **Work Experience** (Optional, Multiple Entries)
   - Company name
   - Job duration
   - Job responsibilities

5. **Projects & Publications** (Optional, Multiple Entries)
   - Project title
   - Description
   - Link (optional)

### PDF Export
- Professional PDF generation with all portfolio data
- Includes profile photo in circular format
- Clean, readable layout optimized for printing
- Automatic page breaks
- Direct download to user's device

### Data Persistence
- **In-Memory Mode** (default): Data stored in server memory
  - Works immediately without configuration
  - Data persists during server uptime
  - Perfect for development and testing

- **MongoDB Mode** (optional): Data stored in MongoDB
  - Requires MONGODB_URI environment variable
  - Permanent data persistence
  - Recommended for production use

## Project Structure

```
├── client/                 # Frontend application
│   ├── src/
│   │   ├── components/    # UI components
│   │   │   ├── ui/        # Shadcn base components
│   │   │   ├── app-sidebar.tsx
│   │   │   ├── personal-info-section.tsx
│   │   │   ├── skills-section.tsx
│   │   │   ├── education-section.tsx
│   │   │   ├── work-experience-section.tsx
│   │   │   └── projects-section.tsx
│   │   ├── lib/
│   │   │   ├── auth-context.tsx     # Authentication context
│   │   │   ├── pdf-generator.ts     # PDF generation logic
│   │   │   └── queryClient.ts       # TanStack Query setup
│   │   ├── pages/
│   │   │   ├── login.tsx
│   │   │   ├── register.tsx
│   │   │   └── dashboard.tsx
│   │   └── App.tsx
│   └── index.html
├── server/                 # Backend application
│   ├── middleware/
│   │   └── auth.ts        # JWT authentication middleware
│   ├── db.ts              # MongoDB connection
│   ├── storage.ts         # Data access layer
│   ├── routes.ts          # API routes
│   └── index.ts
├── shared/                 # Shared code
│   └── schema.ts          # Zod schemas & TypeScript types
└── uploads/               # Uploaded profile photos

```

## API Routes

### Authentication
- `POST /api/auth/register` - Register new user
  - Body: `{ name, email, password }`
  - Returns: `{ token, user }`

- `POST /api/auth/login` - Login user
  - Body: `{ email, password }`
  - Returns: `{ token, user }`

### Portfolio (Protected)
- `GET /api/portfolio` - Get user's portfolio
  - Headers: `Authorization: Bearer <token>`
  - Returns: Portfolio data or null

- `POST /api/portfolio` - Create/update portfolio
  - Headers: `Authorization: Bearer <token>`
  - Body: `{ data: PortfolioData }`
  - Returns: Updated portfolio

### File Upload (Protected)
- `POST /api/upload/photo` - Upload profile photo
  - Headers: `Authorization: Bearer <token>`
  - Body: FormData with 'photo' field
  - Returns: `{ url: string }`

## Environment Variables

### Optional
- `MONGODB_URI` - MongoDB connection string (defaults to in-memory storage if not provided)
- `MONGODB_DB_NAME` - Database name (default: portfolio_generator)
- `JWT_SECRET` - Secret key for JWT signing (default: development key)

### Pre-configured
- `SESSION_SECRET` - Already configured in Replit

## User Flow

1. **Landing** → Redirects to Login or Dashboard based on auth state
2. **Register** → Create account → Auto-login → Dashboard
3. **Login** → Dashboard
4. **Dashboard** → Multi-section form with sidebar navigation
   - Navigate between: Personal Info, Skills, Education, Experience, Projects
   - Upload profile photo
   - Add/remove dynamic entries
   - Auto-validation on form submit
5. **Save** → Portfolio saved to storage
6. **Generate PDF** → Validates required fields → Downloads PDF

## Design System

### Colors
- **Primary**: Professional blue (HSL: 220 90% 50%)
- **Background**: Light gray for light mode, dark for dark mode
- **Card**: White/dark surface with subtle borders
- **Text**: Three-level hierarchy (primary, secondary, tertiary)

### Typography
- **Primary Font**: Inter (UI and body text)
- **Heading Font**: Poppins (section headers)
- **Mono Font**: JetBrains Mono (skill tags)

### Components
- Cards with rounded corners and subtle shadows
- Sidebar navigation with active state indicators
- Tag-based inputs for skills
- Dynamic multi-entry forms for education/work/projects
- Avatar component for profile photos
- Toast notifications for user feedback

## Technical Decisions

### Why In-Memory Storage by Default?
- Works immediately without external dependencies
- Perfect for development and testing
- Easy to switch to MongoDB by adding environment variable

### Why JWT Authentication?
- Stateless authentication
- Easy to scale horizontally
- Works well with React SPA architecture

### Why Shadcn UI?
- Highly customizable components
- Built on Radix UI primitives
- Excellent accessibility
- Tailwind CSS integration

### Why jsPDF?
- Client-side PDF generation (no server dependency)
- Good support for images and tables
- Lightweight and fast

## Development

### Running Locally
```bash
npm run dev
```
Server runs on `http://localhost:5000`

### Adding MongoDB Support
1. Get MongoDB connection string (MongoDB Atlas or local)
2. Add to Replit Secrets: `MONGODB_URI=mongodb+srv://...`
3. Restart the server
4. Storage automatically switches to MongoDB

## Known Limitations

### In-Memory Storage Mode
- Data is lost when server restarts
- Not suitable for production
- Single-instance only (doesn't scale horizontally)

### Profile Photos
- Stored in filesystem (not in database)
- 5MB size limit
- Only .jpg, .jpeg, .png formats

## Future Enhancements

Potential features for future development:
- Multiple PDF templates/themes
- Portfolio sharing via public URLs
- Export to other formats (DOCX, HTML)
- Portfolio analytics
- Resume parsing (auto-fill from uploaded resume)
- Custom branding options
- Social media integration
- Portfolio preview before PDF generation

## User Preferences
None documented yet.

## Recent Changes
- October 20, 2025: Initial project setup with complete MVP features
  - User authentication system
  - Multi-section portfolio builder
  - PDF generation
  - In-memory storage with MongoDB fallback
  - Responsive UI with Tailwind CSS
