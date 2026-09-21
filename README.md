# 🎓 Sherry LMS — Modern SaaS Learning Management System

[![Next.js 16](https://img.shields.io/badge/Next.js-16.2.4-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React 19](https://img.shields.io/badge/React-19.2.4-blue?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript 5](https://img.shields.io/badge/TypeScript-5.0-3178c6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4.0-38bdf8?style=for-the-badge&logo=tailwindcss)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-Auth_%26_Postgres-3ecf8e?style=for-the-badge&logo=supabase)](https://supabase.com/)
[![Turbopack](https://img.shields.io/badge/Bundler-Turbopack-000000?style=for-the-badge&logo=turbopack)](https://turbo.build/pack)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

**Sherry LMS** is a full-stack, portfolio-ready EdTech Software-as-a-Service (SaaS) platform built with modern web technologies. Designed for seamless course creation and interactive student learning, it features role-based access control, a structured curriculum builder, an integrated video learning player, student progress tracking, and real-time dashboard analytics.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
  - [👨‍🏫 Instructor Studio](#-instructor-studio)
  - [👩‍🎓 Student Learning Hub](#-student-learning-hub)
  - [🔐 Auth & Route Protection](#-auth--route-protection)
  - [🎨 Design & User Experience](#-design--user-experience)
- [Tech Stack](#-tech-stack)
- [Architecture & Design Pattern](#-architecture--design-pattern)
- [Database Schema & Data Model](#-database-schema--data-model)
- [Project Directory Structure](#-project-directory-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Configuration](#environment-configuration)
  - [Running the Application](#running-the-application)
- [Application Route Map](#-application-route-map)
- [Quality & Verification](#-quality--verification)
- [License](#-license)

---

## 🌟 Overview

Modern online learning requires fast page loads, clean course navigation, and zero distractions. **Sherry LMS** bridges instructors and students with tailored interfaces:

* **Instructors** get an administrative studio to create courses, structure curriculum into sections and lessons, set preview availability, and monitor student enrollments.
* **Students** experience a distraction-free video player environment with collapsible course outlines, progress tracking, and instant completion checkoffs.
* **Visitors** enjoy a high-conversion landing page with real-time statistics, course catalogs, and transparent pricing information.

---

## ✨ Key Features

### 👨‍🏫 Instructor Studio
* **Course Lifecycle Management:** Create, update, publish, or draft courses with custom titles, pricing, thumbnails, and difficulty levels.
* **Modular Curriculum Builder:** Organize courses into structured sections and lessons with position-based sequence ordering.
* **Access & Preview Controls:** Flag specific introductory lessons as "Preview Allowed" so prospective students can sample content before enrolling.
* **Student Roster & Requests:** Review enrollment requests and monitor learner participation per course.
* **Analytics Overview:** Real-time visibility into student counts, active courses, completion percentages, and engagement.

### 👩‍🎓 Student Learning Hub
* **Interactive Video Player:** Clean video player with responsive aspect ratios and fallback states.
* **Collapsible Curriculum Sidebar:** Browse sections and lessons while learning without leaving the player screen.
* **Real-Time Progress Tracking:** Mark lessons as completed to dynamically calculate and display course completion percentages.
* **Enrollment Request Flow:** Seamlessly request access to protected courses with status feedback.
* **Personalized Workspace:** Track in-progress courses, view completion certificates/badges, and resume learning where left off.

### 🔐 Auth & Route Protection
* **Supabase SSR Authentication:** Robust session handling using `@supabase/ssr` cookies.
* **Centralized AuthProvider:** Unified user state, profile roles, and reactive session sync across the entire app.
* **Edge Middleware Proxy:** Route guard ([`src/proxy.ts`](src/proxy.ts)) automatically protects private dashboards and redirects unauthenticated users to `/login`.
* **Graceful Network Resilience:** Built-in error boundaries that catch temporary DNS or connection drops without taking down the application.

### 🎨 Design & User Experience
* **Tailwind CSS v4:** Modern styling with customized design tokens, ambient background glows, and sleek dark mode navigation.
* **Optimistic UI Updates:** Instant UI feedback when toggling lesson completions or navigating courses.
* **Loading Skeletons & Empty States:** Meaningful fallback UI for all asynchronous states and empty data sets.
* **Toast Notifications:** Rich alert notifications powered by **Sonner** and **React Hot Toast**.

---

## 🛠️ Tech Stack

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Framework** | [Next.js 16 (App Router)](https://nextjs.org/) | Hybrid Server Components, layouts, and server actions |
| **Language** | [TypeScript 5](https://www.typescriptlang.org/) | Strict type safety and robust data contracts |
| **UI Library** | [React 19](https://react.dev/) | Modern concurrent rendering and state primitives |
| **Styling** | [Tailwind CSS 4](https://tailwindcss.com/) | Modern utility-first CSS design system |
| **Database & Auth** | [Supabase](https://supabase.com/) | PostgreSQL database, Authentication, Realtime, and SSR |
| **Icons** | [Lucide React](https://lucide.dev/) | Consistent, accessible modern icons |
| **Bundler** | [Turbopack](https://turbo.build/pack) | High-speed incremental dev bundler and production builds |
| **Feedback** | [Sonner](https://sonner.emilkowal.ski/) & [React Hot Toast](https://react-hot-toast.com/) | Accessible, customizable toast notifications |

---

## 🏛️ Architecture & Design Pattern

The application follows a **Domain-Driven Feature Module** pattern. Reusable components live in `shared/`, while domain-specific logic, queries, and interfaces are organized inside dedicated `features/` folders:

```mermaid
graph TD
    A[Client Browser] -->|Requests Route| B[Edge Middleware / proxy.ts]
    B -->|Public Routes| C[App Router / Marketing / Catalog]
    B -->|Protected Routes| D[Dashboard / Learn Flow]
    
    subgraph Client State & Providers
        E[AuthProvider] --> F[useAuthContext]
        F --> G[Navbar]
        F --> H[Dashboard Pages]
        F --> I[Course Player]
    end
    
    subgraph Feature Domains
        J[features/courses]
        K[features/lessons]
        L[features/sections]
        M[features/progress]
        N[features/enrollments]
    end
    
    subgraph Data Layer
        O[Supabase Auth]
        P[PostgreSQL Database]
        Q[Supabase Storage]
    end
    
    D --> E
    H --> J
    I --> K
    I --> M
    J --> P
    K --> P
    M --> P
    E --> O
```

---

## 🗄️ Database Schema & Data Model

The database is built on PostgreSQL via Supabase with relational integrity:

```mermaid
erDiagram
    PROFILES ||--o{ COURSES : "instructs"
    PROFILES ||--o{ ENROLLMENTS : "submits"
    PROFILES ||--o{ PROGRESS : "completes"
    COURSES ||--|{ SECTIONS : "contains"
    COURSES ||--o{ ENROLLMENTS : "has"
    SECTIONS ||--|{ LESSONS : "contains"
    LESSONS ||--o{ PROGRESS : "tracked_in"

    PROFILES {
        uuid id PK
        string full_name
        string email
        string role "student | instructor"
        string avatar_url
        timestamp created_at
    }

    COURSES {
        uuid id PK
        uuid instructor_id FK
        string title
        text description
        numeric price
        string thumbnail
        string category
        string level
        string status "draft | published | archived"
        timestamp created_at
    }

    SECTIONS {
        uuid id PK
        uuid course_id FK
        string title
        int order_index
        timestamp created_at
    }

    LESSONS {
        uuid id PK
        uuid section_id FK
        string title
        text description
        string video_url
        boolean is_preview
        int position
        timestamp created_at
    }

    ENROLLMENTS {
        uuid id PK
        uuid user_id FK
        uuid course_id FK
        string status "pending | active | cancelled"
        timestamp created_at
    }

    PROGRESS {
        uuid id PK
        uuid user_id FK
        uuid lesson_id FK
        boolean is_completed
        timestamp updated_at
    }
```

---

## 📂 Project Directory Structure

```text
modern-lms/
├── public/                 # Static assets, logos, and favicons
├── src/
│   ├── app/                # Next.js 16 App Router pages and layouts
│   │   ├── (marketing)/    # Route group: /about, /contact, /pricing
│   │   ├── courses/        # Public course catalog & course detail
│   │   ├── dashboard/      # Role-based student & instructor workspaces
│   │   ├── learn/          # Immersive video player and curriculum layout
│   │   ├── login/          # Authentication login page
│   │   ├── signup/         # Account registration page
│   │   ├── feedback/       # Course review and feedback forum
│   │   ├── layout.tsx      # Global root layout with AuthProvider and Navbar
│   │   └── page.tsx        # Main SaaS homepage and marketing hero
│   ├── features/           # Domain-driven feature modules
│   │   ├── auth/           # Auth services, types, and logout components
│   │   ├── courses/        # Course CRUD, hooks, cards, and editors
│   │   ├── enrollments/    # Enrollment workflow and request management
│   │   ├── lessons/        # Lesson management and video player UI
│   │   ├── progress/       # Progress tracking and completion toggles
│   │   ├── sections/       # Section ordering and curriculum structure
│   │   └── video/          # Video player integration and upload routes
│   ├── lib/                # Supabase browser and server client utilities
│   │   ├── supabase-client.ts
│   │   └── utils.ts
│   ├── providers/          # React Context providers (AuthProvider)
│   ├── shared/             # Reusable UI primitives and components
│   │   ├── components/     # Navbar, empty states, skeletons
│   │   └── ui/             # Buttons, inputs, modals, cards
│   ├── types/              # Global TypeScript declarations
│   └── proxy.ts            # Next.js edge middleware for route protection
├── docs/                   # Technical requirements and architecture specs
├── eslint.config.mjs       # ESLint 9 configuration
├── next.config.ts          # Next.js build configuration
├── package.json            # Project dependencies and npm scripts
└── tsconfig.json           # Strict TypeScript configuration
```

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed on your machine:
* [Node.js](https://nodejs.org/) (version **20.x** or later recommended)
* [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/) / [pnpm](https://pnpm.io/)
* A free [Supabase](https://supabase.com/) project

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Sheryar7/modern_lms.git
   cd modern-lms
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

### Environment Configuration

Create a `.env.local` file in the root directory:

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key

# Development Testing Helpers (Optional)
NEXT_PUBLIC_DEV_MODE=true
NEXT_PUBLIC_TEST_OTP=123456
```

> **Tip:** You can obtain your `SUPABASE_URL` and `SUPABASE_ANON_KEY` directly from your **Supabase Dashboard** under `Project Settings -> API`.

### Running the Application

* **Start the development server with Turbopack:**
  ```bash
  npm run dev
  ```
  Open [http://localhost:3000](http://localhost:3000) in your browser.

* **Validate TypeScript:**
  ```bash
  npx tsc --noEmit
  ```

* **Run ESLint:**
  ```bash
  npm run lint
  ```

* **Create an optimized production build:**
  ```bash
  npm run build
  npm run start
  ```

---

## 🗺️ Application Route Map

| Path | Access Level | Description |
| :--- | :--- | :--- |
| `/` | Public | Hero landing page, feature highlights, and platform statistics |
| `/courses` | Public | Searchable course catalog with category filters |
| `/courses/[courseId]` | Public | Course curriculum outline, syllabus, and enrollment trigger |
| `/about` | Public | Platform mission and engineering architecture overview |
| `/pricing` | Public | Transparent tier plans and platform features |
| `/contact` | Public | System contact and technical inquiry form |
| `/login` | Public | Secure user sign-in with Supabase Auth |
| `/signup` | Public | User onboarding and account creation |
| `/learn/[courseId]` | Enrolled | Course curriculum overview and syllabus navigation |
| `/learn/[courseId]/lesson/[lessonId]` | Enrolled | Full-screen video player with curriculum drawer & progress checkoff |
| `/dashboard` | Protected | Role-aware entry router (redirects to Student or Instructor) |
| `/dashboard/student` | Student | Active courses, progress summary, and recent activity |
| `/dashboard/student/my-courses` | Student | Enrolled courses library |
| `/dashboard/student/progress` | Student | Aggregate progress tracking and milestones |
| `/dashboard/instructor` | Instructor | Control center with KPI cards and course activity |
| `/dashboard/instructor/courses` | Instructor | Course management library (Draft vs. Published) |
| `/dashboard/instructor/courses/create` | Instructor | Course creation form with thumbnail upload |
| `/dashboard/instructor/courses/[courseId]` | Instructor | Curriculum builder (Sections, Lessons, Videos, Reordering) |
| `/dashboard/instructor/students` | Instructor | Enrollment request approvals and student roster |
| `/dashboard/instructor/analytics` | Instructor | Detailed learner analytics and revenue metrics |
| `/dashboard/settings` | Protected | User profile, security credentials, and account settings |

---

## 🛡️ Quality & Verification

Every route and feature in Sherry LMS adheres to strict standards:

* **Strict TypeScript:** No implicit `any` in business logic; all API and Supabase queries conform to interface contracts.
* **Clean Turbopack Compilation:** All 28 static and dynamic routes build cleanly without compilation errors or warnings.
* **Resilient Concurrency:** Eliminates Web Locks race conditions on authentication refresh across concurrent tabs or components.
* **Responsive Across Devices:** Tested on desktop, tablet, and mobile viewports with flexible Tailwind layouts.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/Sheryar7">Sheryar Khan</a>.</sub>
</div>
