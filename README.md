# SwapGyaan AI Platform

[![Live Demo](https://img.shields.io/badge/Live_Demo-Hosted_on_Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=white)](https://swapgyaan-ai.web.app)
[![Tech Stack](https://img.shields.io/badge/Stack-React_18_%7C_TypeScript_%7C_Vite-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![Database](https://img.shields.io/badge/Backend-Supabase_%26_PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)
[![AI Engine](https://img.shields.io/badge/AI-Gemini_3_Flash_Preview-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google)

---

## 1. Project Abstract

**SwapGyaan AI Platform** is a full-stack, peer-to-peer educational ecosystem designed to democratize learning and skill sharing. The platform connects learners with mentors (peers or teachers) through an intelligent skills-matching system. 

By integrating **artificial intelligence** with a structured scheduling lifecycle, SwapGyaan automates the entire educational pipeline:
1. **Intelligent Pairing:** Users declare skills they offer and skills they want, which the system uses to dynamically calculate match scores.
2. **Scheduling & Lifecycles:** Mentors establish time slots that learners can book to initiate virtual classrooms (integrated with Jitsi Meet).
3. **Continuous Evaluation:** Mentors assign task specifications, and learners submit their responses (as text code or file uploads). Code answers are automatically pre-screened by a server-side AI evaluation system.
4. **Verifiable Credentialing:** Once a mentor approves a session's task, the platform generates a high-quality PDF Certificate of Completion using client-side canvas rendering, signs it with a unique cryptographic-like identifier, uploads it to secure cloud storage, and exposes a public verification page.

---

## 2. Architecture & System Flow

### 2.1 User Journey Flow
```mermaid
sequenceDiagram
    autonumber
    actor Learner
    actor Mentor
    participant App as SwapGyaan Web App
    participant DB as Supabase DB
    participant AI as Edge Function (AI Evaluation)
    
    Learner->>App: Register & Set wanted skills
    Mentor->>App: Register & Set offered skills
    App->>DB: Save Profiles
    Learner->>App: Search Matches (Computes Match Score)
    App->>DB: Query profiles with overlapping skills
    Learner->>App: Send connection request to Mentor
    Mentor->>App: Accept request
    Mentor->>App: Create available teaching slots
    Learner->>App: Book available slot
    App->>DB: Create Session & Meeting Link (Jitsi)
    Note over Learner, Mentor: Conduct live session on Jitsi Meet
    Mentor->>App: Assign assessment task
    Learner->>App: Submit code / solution file
    App->>AI: Trigger auto-evaluation
    AI-->>App: Return advisory score & code review feedback
    Mentor->>App: Review submission & Approve session
    App->>App: Render PDF Certificate on HTML5 Canvas
    App->>DB: Save certificate metadata & upload PDF
    Learner->>App: Download & share verification link
```

### 2.2 System Data Flow
```mermaid
graph TD
    Client[React Web App] -->|Authentication Requests| Auth[Supabase Auth]
    Client -->|Real-time Subscriptions / SQL queries| DB[(Supabase PostgreSQL)]
    Client -->|Client-side Canvas Render| PDF[jsPDF & HTML Canvas]
    Client -->|Upload Submissions & Certificates| Storage[Supabase Storage Buckets]
    Client -->|Fetch SSE Chat Streams & Code Evals| Edge[Supabase Edge Functions]
    
    Edge -->|Read/Write Records| DB
    Edge -->|Verify/Stream completions| LovableGateway[Lovable AI Gateway]
    LovableGateway -->|Invoke model| Gemini[Gemini 3 Flash Preview]
    
    PDF -->|Upload PDF Output| Storage
```

---

## 3. Tool Usage & Integrations

The platform utilizes a modern stack to coordinate front-end presentation, real-time data streaming, AI assistance, and security:

*   **Vite, React 18, and TypeScript:** Orchestrates compiler pipelines, provides build bundling, and guarantees structural static type safety across components and Supabase database clients.
*   **Supabase (Backend as a Service):**
    *   **PostgreSQL Relational Engine:** Stores relational schemas, maintains primary/foreign key integrity, and handles auto-updating timestamps via triggers.
    *   **Row-Level Security (RLS):** Prevents unauthorized data access. Custom SQL policies ensure users can only view or modify records belonging to their session or profile.
    *   **Real-time PubSub Subscription Channels:** Updates components instantly when teacher availability slots change, requests are answered, or tasks are submitted.
    *   **Secure Storage Buckets:** Stores certificate PDFs (in a public `certificates` bucket) and student assessment uploads (in a private `task-submissions` bucket).
*   **Google Gemini (via Lovable AI Gateway):**
    *   **AI Tutor Chatbot:** Accessible in the dashboard, providing streaming explanations, roadmaps, and code help tailored to the user's profile skills.
    *   **Automated Code Evaluator:** Advisory AI that checks student answers against task requirements, providing immediate grade estimates and feedback.
*   **Document Processing Engine:**
    *   **HTML5 Canvas API:** Layering text elements, custom dividers, dates, and names over `/assets/new-certificate-template.png` for pixel-perfect credential layout.
    *   **jsPDF:** Translates canvas context into highly optimized A4 landscape PDF documents client-side.
    *   **Puppeteer & Sparticuz Chromium (Server-side):** Configured inside Deno Edge Functions as an alternative backend PDF rendering engine.
*   **Jitsi Meet Integration:** Instantly spawns secure video classrooms on `https://meet.jit.si/swapgyaan-{sessionId}` coordinates, removing the need for external scheduling invites.
*   **TanStack React Query (v5):** Manages local caching and query synchronization, minimizing unnecessary network requests.

---

## 4. Alignment of the Project

### 4.1 View Alignment & Design Architecture
*   **Sleek Modern UI:** Utilizes Tailwind CSS alongside `@tailwindcss/typography` to establish a beautiful, responsive dark-mode layout. Micro-interactions and screen transitions are managed with Framer Motion.
*   **Dashboard Routing Alignment:**
    *   Reuses a centralized `Dashboard.tsx` route which determines role characteristics (`Student` vs. `Teacher`) from the user's database profile.
    *   Dynamically switches layout slots to load the relevant dashboard panels: `DashboardHome`, `ProfileView`, `MatchView`, `SessionsView`, `CertificatesView`, and `AITutor`.
*   **Grid System Alignment:** Dashboard statistics cards use responsive grid systems (`grid-cols-1 md:grid-cols-2 lg:grid-cols-4`) to resize smoothly from mobile screen widths up to high-resolution desktops.

### 4.2 Soft-Delete Design Decision
Rather than executing raw `DELETE` SQL commands when a mentor removes an availability slot, the platform updates an `is_active` boolean:
*   **Constraint Preservation:** Avoids breaking foreign keys for active or historical records in the `sessions` table that reference `teacher_slots.id`.
*   **Trash Retention:** Restricts visual availability on matches while allowing cron tasks (`auto-expire-sessions` edge function or `add_soft_delete_migration.sql` scripts) to permanently delete stale slots only after a 7-day safety period.

---

## 5. Technical Specifications

### 5.1 Database Schema (Supabase PostgreSQL)

#### Table: `profiles`
Holds unified profiles for students, teachers, and administrators. Auto-created on Auth signups via triggers.
```sql
CREATE TABLE public.profiles (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL UNIQUE REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL DEFAULT '',
  avatar_url TEXT,
  skills_offered TEXT[] NOT NULL DEFAULT '{}',
  skills_wanted TEXT[] NOT NULL DEFAULT '{}',
  bio TEXT,
  role TEXT DEFAULT 'Student', -- 'Student' or 'Teacher'
  dob DATE,
  education_level TEXT,
  year_of_studying INTEGER,
  experience_years INTEGER,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);
```

#### Table: `connection_requests`
Maintains matching handshakes between students and teachers.
```sql
CREATE TABLE public.connection_requests (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  sender_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  receiver_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  skill TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'accepted', 'rejected')),
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
  UNIQUE(sender_id, receiver_id, skill)
);
```

#### Table: `teacher_slots`
Tracks slots created by mentors.
```sql
CREATE TABLE public.teacher_slots (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  teacher_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  skill TEXT NOT NULL,
  slot_date DATE NOT NULL,
  slot_time TIME NOT NULL,
  is_booked BOOLEAN NOT NULL DEFAULT false,
  booked_by UUID REFERENCES auth.users(id),
  is_active BOOLEAN NOT NULL DEFAULT true, -- Soft-delete indicator
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);
```

#### Table: `sessions`
Coordinates scheduled classrooms, meetings, and assigned student assessments.
```sql
CREATE TABLE public.sessions (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  teacher_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  learner_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  skill TEXT NOT NULL,
  meeting_link TEXT,
  status TEXT NOT NULL DEFAULT 'scheduled' CHECK (status IN ('scheduled', 'completed', 'cancelled')),
  task_title TEXT,
  task_description TEXT,
  task_status TEXT DEFAULT 'none' CHECK (task_status IN ('none', 'assigned', 'submitted', 'approved', 'rejected')),
  submission_data TEXT,
  slot_id UUID REFERENCES public.teacher_slots(id),
  start_time TIMESTAMP WITH TIME ZONE,
  end_time TIMESTAMP WITH TIME ZONE,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);
```

#### Table: `task_submissions`
Tracks files and code submissions submitted by students for validation.
```sql
CREATE TABLE public.task_submissions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID NOT NULL REFERENCES public.sessions(id) ON DELETE CASCADE,
  learner_id UUID NOT NULL,
  file_url TEXT,
  text_answer TEXT,
  status TEXT NOT NULL DEFAULT 'pending',
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);
```

#### Table: `certificates`
Registers verified credentials. Contains unique verification codes searchable by anyone.
```sql
CREATE TABLE public.certificates (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  session_id UUID REFERENCES public.sessions(id),
  skill_name TEXT NOT NULL,
  mentor_name TEXT NOT NULL,
  certificate_id TEXT NOT NULL UNIQUE,
  pdf_url TEXT,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);
```

---

### 5.2 Serverless Edge Functions (`supabase/functions`)

The application contains five operational Edge Functions written in Deno:

1.  **`chat`:** Houses the AI Tutor. Listens for user queries, loads profile context (what skills the user offers/wants), updates system prompts, and pipes a streaming response from the Lovable AI Gateway using `gemini-3-flash-preview` back to the frontend.
2.  **`evaluate-code`:** Receives the student's text submission and the mentor's task requirements. Evaluates the code via AI and returns an advisory score and constructive feedback. Updates the database status to `pending` or `needs_revision`.
3.  **`verify-certificate`:** Simple public GET/POST handler that verifies whether a given `certificate_id` exists in the database. Returns validation state alongside learner, mentor, skill, date, and storage PDF URL details.
4.  **`auto-expire-sessions`:** Cleans up active calendars. Selects scheduled sessions whose `end_time` has lapsed (older than 5 minutes) and flags their status to `completed`.
5.  **`create-certificate`:** A server-side PDF compiler alternative. Launches a headless Chromium instance (using `puppeteer-core` and `@sparticuz/chromium`), generates a raw HTML certificate, converts it into an A4 PDF sheet, and writes it directly to the Supabase storage bucket.

---

### 5.3 Routing Coordinates

*   `/`: Dynamic Landing Page. Includes features overview, user reviews, how-it-works timelines, and call-to-actions.
*   `/auth`: Consolidated Authentication Page. Multi-tab container handling Email Signup (storing custom user name meta data), Login, and Role Selection.
*   `/dashboard`: Dynamic Client Dashboard. Selects the view dynamically depending on the authenticated profile role. Integrates real-time tabs for profiles, matches, sessions, task reviews, certificates, and the AI tutor.
*   `/reset-password`: Security page to change login credentials after requesting an auth email reset.
*   `/verify` & `/verify/:id`: Public portals allowing validation checks of certificate credentials by scanning unique ID codes.

---

## 6. Getting Started

### 6.1 Prerequisites
*   Node.js (version 18 or above)
*   Supabase CLI (optional, if planning local migration executions)
*   A registered Supabase Cloud Project

### 6.2 Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/gyaan-sync-hub.git
    cd gyaan-sync-hub
    ```

2.  **Install project dependencies:**
    ```bash
    npm install
    ```

3.  **Configure Environment:**
    Create a `.env` file in the root workspace and add your keys:
    ```env
    VITE_SUPABASE_URL=https://your-project-id.supabase.co
    VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
    ```

4.  **Launch Local Development Server:**
    ```bash
    npm run dev
    ```
    Open `http://localhost:8080` in your web browser.

### 6.3 Database Migrations
If you are initializing a new database instance, apply the migrations sequentially located inside the `supabase/migrations/` directory or run the Supabase local initialization:
```bash
supabase db push
```

### 6.4 Additional Commands
*   **Compile Production Bundle:** `npm run build` (outputs highly optimized SPA bundles into `dist/`)
*   **Code Linting:** `npm run lint`
*   **Unit & Component Testing:** `npm run test` (Powered by Vitest and JSDOM)
*   **End-to-End Tests:** Running browser assertions using Playwright:
    ```bash
    npx playwright test
    ```
