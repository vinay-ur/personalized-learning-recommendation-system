# Personalized Learning Recommendation System

EduAdapt AI is an AI-powered personalized learning platform that continuously adapts course recommendations and quiz difficulty levels to match student performance trends. It features interactive 3D procedural animations, comprehensive user and course catalogs, and deep analytical chart dashboards.

---

## Technical Stack & Architecture

- **Backend**: Python (FastAPI, Scikit-learn, Surprise ML, SQLAlchemy ORM, SQLite / PostgreSQL, JWT authentication).
- **Frontend**: React + Vite (Tailwind CSS, Framer Motion, Three.js + React Three Fiber, Recharts, Zustand state stores).
- **Deployment**: Docker, Docker Compose.

---

## Core Algorithms

### 1. Hybrid Recommendation Engine
- **Collaborative Filtering**: The backend trains a Singular Value Decomposition (**SVD**) model (using the Surprise library) on historical student ratings $R \in [1, 5]$. Ratings are normalized to $[0, 1]$.
- **Content-Based Filtering**: Combines title, subject, topic, and keywords into a textual document. Generates **TF-IDF** vectors and computes the **Cosine Similarity** against the student's study profile vector (built using weighted completed materials).
- **Blended Hybrid Formula**:
  $$S_{\text{final}} = 0.6 \cdot S_{\text{collab}} + 0.4 \cdot S_{\text{content}}$$
- *Style Boost*: If the resource format matches the student's selected `learning_style` (Visual, Video, Reading, Practical), a $+0.1$ boost is applied.
- *Cold Start*: If a new student has zero interactions, recommendations are served by mapping preferred learning styles and department fields directly to metadata vectors.

### 2. Adaptive Quiz Difficulty Engine
- Evaluates the student's **last 5 quiz attempts** in the given subject.
  - **Accuracy > 85%** $\rightarrow$ Next Quiz Suggested: **Hard**
  - **Accuracy 60% - 85%** $\rightarrow$ Next Quiz Suggested: **Medium**
  - **Accuracy < 60%** $\rightarrow$ Next Quiz Suggested: **Easy**
- **Speed Adjustment**: If a student achieves high accuracy but spends more than 75 seconds per question on average, the engine suggestions downgrade to give the student pace consolidation before advancing.

---

## Folder Layout

```text
personalized_learning_recommendation_system/
│
├── backend/
│   ├── app/
│   │   ├── api/             # Auth, Users, Courses, Resources, Quiz, Recs, Analytics
│   │   ├── core/            # Config, Security (JWT + bcrypt)
│   │   ├── db/              # SQLAlchemy session initialization
│   │   ├── models/          # Declarative models
│   │   ├── schemas/         # Pydantic schemas
│   │   ├── recommender/     # SVD + TF-IDF hybrid engine
│   │   ├── analytics/       # Performance & engagement aggregates
│   │   ├── services/        # Quiz difficulty logic
│   │   └── main.py          # FastAPI gateway entry point
│   ├── requirements.txt
│   ├── Dockerfile
│   └── seed.py              # Automated 100-user database seeding
│
├── frontend/
│   ├── src/
│   │   ├── components/      # Navbar, Sidebar, R3F 3D Canvas, ProtectedRoute
│   │   ├── store/           # Zustand Auth store
│   │   ├── services/        # Axios API client with token rotation
│   │   ├── pages/           # Landing, Dashboards, Quizzes, Analytics, Bookmarks
│   │   ├── App.jsx          # Route declarations
│   │   ├── main.jsx         # React mounting
│   │   └── index.css        # Global CSS & Glassmorphism definitions
│   ├── index.html
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── vite.config.js
│   ├── package.json
│   └── Dockerfile
│
├── docker-compose.yml
├── .env
└── README.md
```

---

## Getting Started (Local Run)

EduAdapt AI is designed to run out-of-the-box using **SQLite** automatically if no PostgreSQL server is present, making local launching seamless.

### Prerequisites
- Node.js (version 18+)
- Python (version 3.10+)

### 1. Launch Backend
1. Open a terminal in the `backend/` directory:
   ```bash
   pip install -r requirements.txt
   ```
2. Run database seeding to insert 100 students, 1 admin, 50 courses, 300 resources, and 500 quiz records:
   ```bash
   python app/seed.py
   ```
3. Run the uvicorn API server:
   ```bash
   uvicorn app.main:app --reload
   ```
   *The Swagger API docs will be active at: `http://localhost:8000/docs`.*

### 2. Launch Frontend
1. Open a new terminal in the `frontend/` directory:
   ```bash
   npm install
   ```
2. Launch the Vite development server:
   ```bash
   npm run dev
   ```
3. Open `http://localhost:5173` in your browser.

---

## Seeding & Test Accounts

Seeding generates a rich, ready-to-test dataset. You can log in using:

### Test Student
- **Email**: `student@learning.com`
- **Password**: `StudentPassword123`

### Test Admin
- **Email**: `admin@learning.com`
- **Password**: `AdminPassword123`

---

## Docker Deployment (Production Ready)

To build and run all services (Postgres database, FastAPI backend, and Nginx-served React frontend) in network-isolated containers:

```bash
docker-compose up --build
```
Once active, visit the Nginx proxy endpoint at: `http://localhost:3000`.
