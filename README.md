## 🏗️ System Architecture

The application follows a standard **Client-Server Architecture**:
- **Client (Frontend):** A Single Page Application (SPA) that handles routing, state management, and UI rendering. Communicates with the backend via RESTful API calls.
- **Server (Backend):** Handles business logic, authentication (JWT), and data validation. Acts as the middleware between the client and the database.
- **Database:** Stores user profiles, scheduled sessions, shared resources, and project group data in a structured, relational/non-relational format.

## 🔌 API Endpoints Overview

Here is a brief overview of the core API routes:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Register a new student account |
| `POST` | `/api/auth/login` | Authenticate user and return JWT |
| `GET` | `/api/sessions` | Fetch available doubt-clearing slots |
| `POST` | `/api/sessions/book` | Book a peer-to-peer tutoring session |
| `GET` | `/api/resources` | Get shared timetables and assignments |
| `POST` | `/api/projects/create` | Create a new project idea and group |

## 🔮 Future Enhancements

- **🤖 AI-Powered Study Matching:** Use machine learning to automatically match students with complementary skills for project groups.
- **💬 Real-time Chat & Video:** Integrate WebSockets (Socket.io) and WebRTC for in-app messaging and video calls during doubt-clearing sessions.
- **📅 Calendar Sync:** Allow users to sync their exam timetables and doubt sessions directly with Google Calendar or Outlook.
- **🏆 Gamification:** Introduce a points and badge system to reward students who actively help peers and share high-quality resources.

## 🧪 Running Tests

To run the test suite for the backend and frontend:

```bash
# Run Backend Tests (Jest/Supertest)
cd backend
npm run test

# Run Frontend Tests (Jest/React Testing Library)
cd frontend
npm run test


---

### Part 2: More Project Descriptions (For Different Use Cases)

If you need to present this project in different formats, here are three more variations:

**1. The "Elevator Pitch" (For verbal presentations or interviews)**
> "Students often struggle to find peers to study with, share last-minute exam schedules, or form project teams. I am building a centralized web platform that solves this by allowing students to schedule peer-to-peer doubt-clearing sessions, share academic resources like timetables, and seamlessly form project groups. It’s essentially a collaborative hub designed to make student life easier and more connected."

**2. The Academic Abstract (For college submissions or thesis)**
> **Abstract:** This project proposes the design and implementation of a web-based collaborative platform tailored for the academic ecosystem. The primary objective is to bridge the communication gap among students by providing a unified interface for peer-to-peer interaction. Key functionalities include a scheduling module for doubt resolution, a centralized repository for academic resources (exam timetables, assignments), and a project management module for idea brainstorming and team formation. The platform aims to foster a collaborative learning environment, ultimately improving academic performance and peer support.

**3. Pitch Deck Slide Text (For a quick visual presentation)**
> **The Problem:** Students lack a centralized, organized platform to find study partners, share time-sensitive academic info, and form project teams.
> **The Solution:** A unified web app for academic collaboration.
> **Core Features:**
> • 📅 Smart Doubt-Clearing Scheduler
> • 📚 Centralized Resource Hub (Timetables/Assignments)
> • 💡 Project Idea & Team Formation Board
> **Impact:** Reduces study isolation, improves resource accessibility, and streamlines project group creation.

---

### Part 3: Project Planning & Development Guide
*Use this to help structure your database and code while building the app.*

#### 🗄️ Suggested Database Schema (MongoDB/Mongoose Example)

**1. User Model**
```javascript
{
  name: String,
  email: String (unique),
  password: String,
  skills: [String], // e.g., ["React", "Python", "Math"]
  role: String (enum: ['student', 'admin']),
  createdAt: Date
}
