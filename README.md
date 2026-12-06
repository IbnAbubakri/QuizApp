# QuizApp

A full-featured quiz application for students and administrators, built with React, Vite, and Supabase. Supports student quiz taking, admin question management, draft persistence, result review, and role-based access.

---

## Overview

QuizApp is an educational platform that enables students to take topic-based quizzes and administrators to manage questions, topics, and users. It features persistent draft saving via localStorage, Supabase-backed authentication and data storage, and an admin dashboard for oversight.

## Features

### For Students
- **Topic-based quizzes** — select a topic and answer questions within a timed session
- **Draft persistence** — in-progress quizzes are auto-saved to localStorage and can be resumed
- **Result review** — view scores, correct/incorrect answers, and explanations after submission
- **Student dashboard** — track quiz history and performance

### For Administrators
- **Question management** — create, edit, and organize questions by topic
- **User management** — view and manage student accounts
- **Analytics** — monitor quiz attempts and results

### Technical
- **Authentication** — Supabase Auth with email/password and role-based access control
- **Real-time data** — Supabase backend for questions, results, and user data
- **Local drafts** — quiz drafts persisted in browser localStorage for offline resilience
- **Responsive UI** — works on desktop and mobile devices
- **Accessibility** — skip-to-content links, keyboard navigation, ARIA labels

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, Vite 6 |
| Styling | Plain CSS |
| Icons | Lucide React |
| Backend/Auth | Supabase (PostgreSQL + Auth) |
| State | React Context API + localStorage |
| Testing | Vitest + React Testing Library |
| Linting | ESLint |

---

## Getting Started

### Prerequisites

- Node.js >= 18
- npm, yarn, pnpm, or bun
- A Supabase project (for backend data and auth)

### Installation

```bash
# Clone the repository
git clone https://github.com/IbnAbubakri/QuizApp.git
cd QuizApp

# Install dependencies
npm install

# Configure environment variables
cp .env.example .env
# Edit .env with your Supabase URL and anon key
```

### Environment Variables

Create a `.env` file based on `.env.example`:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### Running the App

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview

# Run tests
npm run test

# Run linter
npm run lint
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## Project Structure

```
quizapp/
├── src/
│   ├── App.jsx              # Main application component with routing
│   ├── main.jsx             # React entry point
│   ├── App.css              # Global styles
│   ├── components/          # React components
│   │   ├── StartScreen.jsx      # Quiz topic selection
│   │   ├── QuizScreen.jsx       # Active quiz interface
│   │   ├── SubmitScreen.jsx     # Quiz submission
│   │   ├── ResultScreen.jsx     # Results and review
│   │   ├── LoginPage.jsx        # Student login
│   │   ├── RegisterPage.jsx     # Student registration
│   │   ├── ForgotPassword.jsx   # Password reset
│   │   ├── AdminLogin.jsx       # Admin authentication
│   │   ├── AdminPanel.jsx       # Admin dashboard
│   │   ├── StudentDashboard.jsx # Student dashboard
│   │   ├── TopicIcon.jsx        # Topic icon component
│   │   └── ResultScreen.test.jsx
│   ├── hooks/
│   │   ├── useQuiz.js         # Quiz logic hook
│   │   ├── useConfirm.js      # Confirmation dialog hook
│   │   └── useQuiz.test.jsx
│   ├── lib/
│   │   ├── supabase.js        # Supabase client configuration
│   │   ├── AuthContext.jsx    # Authentication context
│   │   ├── validation.js      # Form validation
│   │   ├── calculatorEngine.js # Quiz scoring engine
│   │   └── saveAttempt.js     # Attempt persistence
│   └── test-setup.js          # Test configuration
├── supabase-schema.sql      # Database schema
├── supabase-rls.sql         # Row-level security policies
├── students-rpc.sql         # Student-related RPC functions
├── vercel.json              # Vercel deployment config
├── vite.config.js           # Vite configuration
└── package.json
```

---

## Database Schema

The application uses Supabase PostgreSQL with the following core entities:

- **profiles** — user accounts with role (student/admin)
- **topics** — quiz topic categories
- **questions** — quiz questions with options and correct answers
- **attempts** — quiz attempts by students
- **answers** — individual answers within an attempt

Row-level security (RLS) policies ensure students can only access their own data, while admins have full access.

See `supabase-schema.sql` for the complete schema definition.

---

## Deployment

### Vercel (Recommended)

1. Push the code to GitHub
2. Import the repository in Vercel
3. Add environment variables (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`)
4. Deploy

See `vercel.json` for the deployment configuration.

---

## Testing

```bash
# Run all tests
npm run test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

Tests cover components, hooks, and the calculator engine using Vitest and React Testing Library.

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

This project is private and licensed under the terms specified in the repository.

---

## Author

**Abubakri Faaruq Adebowale**  
GitHub: [@IbnAbubakri](https://github.com/IbnAbubakri)  
Email: faruqsuzay@gmail.com
