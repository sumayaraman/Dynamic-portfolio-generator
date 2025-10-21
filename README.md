# Dynamic Portfolio Generator

A full-stack web application that allows users to create professional portfolios and download them as PDF documents.

## Features

- **User Authentication**: Secure registration and login with JWT tokens and bcrypt password hashing
- **Multi-Section Portfolio Builder**: 
  - Personal Information with profile photo upload
  - Skills (Soft & Technical)
  - Education (multiple entries)
  - Work Experience (multiple entries)
  - Projects & Publications (multiple entries)
- **PDF Generation**: Download your portfolio as a professionally formatted PDF
- **Auto-Save**: Portfolio data is automatically saved to MongoDB
- **Responsive Design**: Beautiful UI built with Tailwind CSS and Shadcn components

## Tech Stack

### Frontend
- React 18
- TypeScript
- Tailwind CSS
- Shadcn UI Components
- Wouter (Routing)
- TanStack Query (Data fetching)
- jsPDF (PDF generation)

### Backend
- Node.js
- Express.js
- MongoDB
- JWT Authentication
- Bcrypt (Password hashing)
- Multer (File uploads)

## Setup Instructions

### Prerequisites
- Node.js 20+
- MongoDB instance (local or cloud like MongoDB Atlas)

### Environment Variables

Create a `.env` file in the root directory with the following variables:

\`\`\`env
MONGODB_URI=mongodb://localhost:27017
MONGODB_DB_NAME=portfolio_generator
JWT_SECRET=your-secret-key-here
SESSION_SECRET=your-session-secret-here
\`\`\`

For production, use a secure MongoDB connection string from MongoDB Atlas or your preferred MongoDB hosting service.

### Installation

1. Install dependencies:
\`\`\`bash
npm install
\`\`\`

2. Start the development server:
\`\`\`bash
npm run dev
\`\`\`

The application will be available at `http://localhost:5000`

## Usage

1. **Register**: Create a new account with your name, email, and password
2. **Login**: Sign in to access your portfolio builder
3. **Build Portfolio**: 
   - Fill in your personal information and upload a profile photo
   - Add your soft and technical skills
   - Add education, work experience, and projects (all optional)
   - Use the sidebar to navigate between sections
4. **Save**: Click the Save button to save your progress
5. **Generate PDF**: Click "Generate PDF" to download your portfolio as a PDF file

## Project Structure

\`\`\`
├── client/               # Frontend React application
│   ├── src/
│   │   ├── components/   # Reusable UI components
│   │   ├── lib/          # Utilities and contexts
│   │   ├── pages/        # Page components
│   │   └── App.tsx       # Main app component
├── server/               # Backend Express application
│   ├── middleware/       # Express middleware
│   ├── db.ts            # MongoDB connection
│   ├── routes.ts        # API routes
│   └── storage.ts       # Data access layer
├── shared/              # Shared types and schemas
│   └── schema.ts        # Zod schemas and TypeScript types
└── uploads/             # Uploaded profile photos
\`\`\`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user

### Portfolio
- `GET /api/portfolio` - Get user's portfolio (authenticated)
- `POST /api/portfolio` - Create/update portfolio (authenticated)

### File Upload
- `POST /api/upload/photo` - Upload profile photo (authenticated)

## Features in Detail

### Portfolio Sections

1. **Personal Info**: Full name, email, phone, address, bio, and profile photo
2. **Skills**: Add unlimited soft and technical skills with tag-based input
3. **Education**: Multiple education entries with institute, degree, year, and grade
4. **Work Experience**: Multiple work entries with company, duration, and responsibilities
5. **Projects**: Showcase projects with title, description, and optional link

### PDF Export

The generated PDF includes:
- Professional header with profile photo
- All personal information
- Skills organized by category
- Education history
- Work experience with detailed responsibilities
- Projects and publications with links

## Security

- Passwords are hashed using bcrypt
- JWT tokens for secure authentication
- Protected API routes with authentication middleware
- File upload validation (size and type)

## Contributing

This project was built as a complete full-stack portfolio management solution.

## License

MIT
