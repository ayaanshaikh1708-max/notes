# Notes Management - Modern SaaS Platform

A modern notes management platform built with Next.js, featuring categories, image uploads, PDF export, and sharing capabilities.

## 🚀 Features

- **User Authentication**: Register and login with username/password
- **Categories**: Organize notes into custom categories with colors
- **Rich Notes**: Create notes with text content and multiple images
- **PDF Export**: View and download notes as PDFs
- **Sharing**: Share categories and notes with different permission levels
- **Modern UI**: Clean, responsive design with dark/light mode support

## 🛠️ Tech Stack

- **Frontend**: Next.js 15 (App Router)
- **UI**: shadcn/ui components with Tailwind CSS
- **Backend**: Next.js API routes
- **Database**: MySQL with Prisma ORM
- **Authentication**: JWT-based auth
- **File Upload**: Multiple image upload support
- **PDF Generation**: jsPDF for note export

## 📋 Prerequisites

- Node.js 18+ 
- MySQL database
- npm or yarn

## 🚀 Getting Started

### 1. Clone and Install

```bash
git clone <your-repo-url>
cd notes-management
npm install
```

### 2. Environment Setup

Create a `.env.local` file in the root directory:

```env
# Database
DATABASE_URL="mysql://root:password@localhost:3306/notes_management"

# JWT Secret
JWT_SECRET="your-super-secret-jwt-key-change-this-in-production"

# Next.js
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-nextauth-secret-change-this-in-production"
```

### 3. Database Setup

```bash
# Generate Prisma client
npx prisma generate

# Run database migrations
npx prisma db push

# (Optional) Seed the database
npx prisma db seed
```

### 4. Start Development Server

```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) to see the application.

## 📁 Project Structure

```
src/
├── app/                    # Next.js App Router
│   ├── api/               # API routes
│   │   ├── auth/          # Authentication endpoints
│   │   ├── categories/    # Category management
│   │   ├── notes/         # Note management
│   │   └── upload/        # File upload handling
│   ├── dashboard/         # Dashboard pages
│   ├── login/             # Login page
│   ├── register/          # Registration page
│   └── globals.css        # Global styles
├── components/            # Reusable components
│   └── ui/               # shadcn/ui components
├── contexts/             # React contexts
├── lib/                  # Utility functions
│   ├── auth.ts          # Authentication utilities
│   ├── prisma.ts        # Prisma client
│   └── utils.ts         # General utilities
└── middleware.ts         # Next.js middleware
```

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user

### Categories
- `GET /api/categories` - Get user's categories
- `POST /api/categories` - Create new category
- `PUT /api/categories/[id]` - Update category
- `DELETE /api/categories/[id]` - Delete category

### Notes
- `GET /api/notes` - Get notes for a category
- `POST /api/notes` - Create new note
- `PUT /api/notes/[id]` - Update note
- `DELETE /api/notes/[id]` - Delete note

### File Upload
- `POST /api/upload` - Upload images for notes

## 🎨 UI Components

Built with shadcn/ui components:
- Button, Card, Input, Label
- Dialog, Dropdown Menu
- Avatar, Badge, Separator
- And more...

## 🔐 Authentication

- JWT-based authentication
- Protected routes with middleware
- User context for state management
- Secure password hashing with bcrypt

## 📱 Responsive Design

- Mobile-first approach
- Responsive grid layouts
- Touch-friendly interactions
- Dark/light mode support

## 🚀 Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy!

### Other Platforms

The app can be deployed to any platform that supports Next.js:
- Netlify
- Railway
- DigitalOcean App Platform
- AWS Amplify

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

If you encounter any issues or have questions:
1. Check the existing issues
2. Create a new issue with detailed information
3. Provide steps to reproduce the problem

---

**Happy Note Taking! 📝**