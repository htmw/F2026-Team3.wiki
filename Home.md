# AcadMate

***
<p align="center">
  <img width="300" alt="LOGO" src="https://github.com/user-attachments/assets/ff0e8b1e-05db-4391-a5ad-6f44e65026e1" />
  <br>
  <em>AI-Powered Technology for Learning and Excellence</em>
</p>

***

## Project Description 

AcadMate is an AI-Powered Personalized Academic Advisement System that helps students and academic advisors monitor academic progress, identify students who may need support, explain the factors contributing to academic risk, and provide personalized recommendations.

[Project Description as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/Project-Description.pdf) | [Download Project Description as Word Document](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Github%20wiki%20page/Project-Description.docx)

## Team Members

|  | <img src="https://github.com/user-attachments/assets/7adceb77-7149-42b7-b236-273dd0058a4f" width="150"><br>**Henry Wong**<br>Mentor |  |
|:---:|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/d8f251b0-f0ca-48e7-8716-5c17cb86e892" width="150"> <br>**Tafadzwa Nhesvure**<br>Product Owner/ AI/ML Developer|<img src="https://github.com/user-attachments/assets/21a4ae72-82e3-4966-9599-392da14e8bf3" width="150"><br>**Pranali Dukhande**<br>SrumMaster/ Backend Devloper | <img src="https://github.com/user-attachments/assets/61d7915f-6721-4126-bfce-5602f3a802a2" width="150"><br>**Datta Vardhan Reddy Kontham**<br>Database Manger/Backend Devloper |
| <img src="https://github.com/user-attachments/assets/dc8ce8ba-c31b-4a27-97d5-e42830c0b9be" width="150"><br>**Pragnan Chintu Gulivindala**<br>Tester| <img src="https://github.com/user-attachments/assets/fbda8042-9665-40b6-90c1-bbe1bafeb9a7" width="150"><br>**Liangxian Li**<br>Backend Devloper | <img src="https://github.com/user-attachments/assets/e4ef4835-27f3-4367-aa13-71d124476c76" width="150"><br>**Lyno Chihwehwete**<br>Frontend Devloper/LLM Devloper|
|  | <img src="https://github.com/user-attachments/assets/2932229a-a7a5-44aa-ae25-df4c72078029" width="150"><br>**Saisai Hu**<br>Developer |  |

***

## Project Design

### Architecture at a Glance

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {
  'primaryColor': '#f2f2f2',
  'primaryTextColor': '#000000',
  'primaryBorderColor': '#333333',
  'lineColor': '#444444',
  'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif',
  'fontSize': '16px'
}}}%%
flowchart LR
    A["Student Data<br/>Sources"] --> B["Data Ingestion<br/>&amp; Storage"]
    B --> C["AI Engine<br/>(Risk + Personalization)"]
    C --> D["Risk Dashboard &amp;<br/>Advisement Interface"]
    D --> E["Advisors &amp;<br/>Students"]
    E -. Monitors Progress .-> A

    classDef step fill:#f2f2f2,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef endpoint fill:#bfbfbf,stroke:#000000,stroke-width:2px,color:#000000

    class A,B,C,D step
    class E endpoint
```
| Component | Technology | Purpose |
|---|---|---|
| **Frontend** | React / Next.js | Builds the Student, Advisor, and Administrator dashboards and handles client-side rendering and navigation |
| **Backend** | Python / FastAPI | Serves REST APIs, handles authentication, and runs the core business logic connecting the frontend to data and AI services |
| **Database** | PostgreSQL | Stores academic records, user accounts, and intervention history in a relational structure |
| **Machine Learning** | scikit-learn | Trains and runs the risk-prediction models that classify students by academic-support risk |
| **Explainability** | SHAP | Breaks down model predictions into feature-level contributions so risk scores can be explained to advisors and students |
| **Conversational AI** | LLM + RAG | Powers the AI advisor's Q&A by retrieving relevant academic context and grounding generated answers in it |
| **Collaboration** | GitHub | Hosts the codebase, manages issues/branches/pull requests, and stores project documentation via the wiki |
| **DevOps** | Docker + CI/CD | Containerizes the application for consistent environments and automates testing/deployment pipelines |

***

### Core Algorithms

| Algorithm | Role | How It Works |
|---|---|---|
| **Risk Prediction Model** (scikit-learn) | Estimates an academic-support risk score for each student | Trains on historical grades, attendance, assignment completion, and LMS-engagement data to classify students into risk levels (e.g., low/medium/high), flagging those likely to need support |
| **Explainable AI — SHAP** | Explains *why* a student received a given risk score | Computes each input feature's (e.g., attendance drop, missed assignments) contribution to the model's prediction, turning a black-box score into a ranked list of contributing factors |
| **Early Warning System** | Detects declining performance before it becomes critical | Continuously monitors incoming academic signals and triggers an alert once a student's risk score or a key metric crosses a defined threshold |
| **Recommendation Engine** | Maps identified needs to concrete next steps | Matches a student's risk factors and profile against a rules/ML-based catalog of interventions (tutoring, advising sessions, study resources) to suggest personalized actions |
| **Degree Audit / Learning Path Planning** | Tracks progress toward degree requirements and plans next steps | Compares completed and in-progress coursework against program requirements to identify gaps and recommend an optimized course sequence |
| **Conversational AI (LLM + RAG)** | Powers the AI advisor's Q&A | Retrieves relevant academic data and approved advising content, then grounds the LLM's response in that retrieved context so answers are accurate and student-specific rather than generic |
| **Intervention Tracking** | Monitors whether recommended actions are followed and effective | Logs each advisor/student action taken, tracks outcomes over time, and feeds results back into the system to refine future recommendations |

***

### Languages and Tools
**Languages**

| | Language | Used For |
|---|---|---|
| ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) | Python | Backend APIs, ML models, data processing |
| ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) | JavaScript | Frontend scripting |
| ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) | TypeScript | Type-safe frontend development |
| ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white) | SQL | Database queries and schema design |

**Frontend**

|  | Tool | Used For |
|---|---|---|
| ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) | React | Building reusable UI components |
| ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) | Next.js | Frontend framework, routing, and rendering |
| ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white) | Tailwind CSS | Styling the dashboards |

**Backend**

| | Tool | Used For |
|---|---|---|
| ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi) | FastAPI | REST API framework, authentication, business logic |
| ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white) | Pydantic | Data validation for API requests/responses |

**Database**

| | Tool | Used For |
|---|---|---|
| ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) | PostgreSQL | Storing academic records, users, and interventions |

**Machine Learning & AI**

| | Tool | Used For |
|---|---|---|
| ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) | scikit-learn | Training the academic-risk prediction models |
| ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) | Pandas | Data cleaning and feature engineering |
| ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) | NumPy | Numerical computation for ML pipelines |
| ![SHAP](https://img.shields.io/badge/SHAP-8A2BE2?style=for-the-badge) | SHAP | Explaining model predictions (XAI) |
| ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white) | LangChain | Orchestrating the LLM + RAG conversational advisor |
| ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white) | OpenAI / LLM API | Powers the conversational AI advisor |

**Collaboration & DevOps**

| | Tool | Used For |
|---|---|---|
| ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) | Git | Version control |
| ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) | GitHub | Code hosting, issues, pull requests, wiki |
| ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) | Docker | Containerizing the application for consistent environments |
| ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) | GitHub Actions | CI/CD — automated testing and deployment |
| ![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white) | Jira | Sprint planning, backlog, and task tracking |
| ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white) | VS Code | Primary code editor |

**AI Coding & Writing Assistants**

| | Tool | Used For |
|---|---|---|
| ![Claude](https://img.shields.io/badge/Claude_AI-CC785C?style=for-the-badge&logo=claude&logoColor=white) | Claude AI | Drafting docs, code assistance, diagrams, and wiki content |
| ![ChatGPT](https://img.shields.io/badge/ChatGPT-74AA9C?style=for-the-badge&logo=openai&logoColor=white) | ChatGPT | Brainstorming, research support, and code assistance |

***

# Diagrams
## Architecture Diagram

%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Arial", "fontSize": "14px", "lineColor": "#5b6573"}}}%%
flowchart TB
    subgraph USERS["👥 Users"]
        direction LR
        U1(["🎓 Student"])
        U2(["🧑‍🏫 Advisor"])
        U3(["🛠️ Admin"])
    end

    subgraph FE["🖥️ Frontend · React 19 + Vite 8 + Tailwind 4"]
        direction TB
        F1["App.jsx routes<br/>RequireRole · AuthContext"]
        F2["AppShell + Sidebar<br/>config/nav.js"]
        subgraph PAGES["Pages"]
            direction LR
            P1["Student<br/>Dashboard · Courses · Degree plan<br/>AI advisor · Schedule · Assignments<br/>Messages · Book meeting · Settings"]
            P2["Admin<br/>Overview · Users · Advisors · Catalog<br/>AI settings · Integrations · Audit log · Settings"]
            P3["Advisor<br/>placeholders"]
        end
        F3["lib/api.js · useApi.js<br/>cookie credentials · error envelope"]
        F1 --> F2 --> PAGES --> F3
    end

    subgraph BE["⚙️ Backend · FastAPI /api/v1"]
        direction TB
        B1["main.py<br/>CORS · error handlers · lifespan"]
        B2["routers/<br/>auth · users · students · courses · student_ai<br/>assignments · calendar_feed · conversations<br/>staff · meetings · admin · admin_ai<br/>admin_catalog · admin_integrations"]
        B3["services/<br/>dashboard · degree_audit · plan · calendar<br/>assignments · messages · meetings<br/>admin_* · catalog · integrations · imports"]
        B4["services/ai/<br/>guard → context → Claude / rules → plans.validate"]
        B5["shared<br/>audit · messages.notify · mailer<br/>catalog · academics · settings"]
        B6["core/<br/>config · deps (auth) · errors · security · time"]
        B7["schemas/<br/>Pydantic ApiModel"]
        B8["models.py · database.py<br/>SQLAlchemy 2 · 39 tables"]
        B1 --> B2
        B2 --> B3
        B2 -.-> B7
        B3 --> B4
        B3 --> B5
        B2 -.-> B6
        B3 --> B8
    end

    subgraph DATA["🗄️ Data"]
        D1[("PostgreSQL · Docker :5433<br/>acadmate · acadmate_test")]
    end

    subgraph JOBS["⏱️ Scripts"]
        J1["send_reminders.py"]
        J2["prune.py"]
        J3["reset_db.py · seed_data.py"]
    end

    subgraph EXT["🌐 External services"]
        direction LR
        X1["Anthropic API<br/>Claude Opus 5.5"]
        X2["SMTP mail"]
        X3["Google / Microsoft OAuth"]
        X4["Calendar apps (.ics)"]
        X5["SIS CSV · reporting tools"]
    end

    U1 & U2 & U3 -- "HTTPS" --> F1
    F3 -- "JSON · session cookie<br/>Vite proxy /api → :8000" --> B1
    B8 --> D1
    J1 & J2 --> B3
    J3 --> B8
    B4 -- "only with API key" --> X1
    B5 -- "after commit" --> X2
    B3 -- "OAuth connect" --> X3
    B2 -- "serves .ics feed" --> X4
    B2 -- "CSV import · API keys" --> X5

    classDef users fill:#fde68a,stroke:#b45309,color:#1f2937
    classDef fe fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef be fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef ai fill:#ede9fe,stroke:#6d28d9,color:#3b0764
    classDef data fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef ext fill:#f3f4f6,stroke:#4b5563,color:#111827
    classDef jobs fill:#fef3c7,stroke:#a16207,color:#422006

    class U1,U2,U3 users
    class F1,F2,F3,P1,P2,P3 fe
    class B1,B2,B3,B5,B6,B7,B8 be
    class B4 ai
    class D1 data
    class X1,X2,X3,X4,X5 ext
    class J1,J2,J3 jobs

    style USERS fill:#fffbeb,stroke:#b45309
    style FE fill:#eff6ff,stroke:#1d4ed8
    style PAGES fill:#f8fafc,stroke:#93c5fd
    style BE fill:#f0fdf4,stroke:#15803d
    style DATA fill:#fef2f2,stroke:#b91c1c
    style JOBS fill:#fffbeb,stroke:#a16207
    style EXT fill:#f9fafb,stroke:#4b5563


  <br/>
## ER Diagram

| Notation | Meaning |
|---|---|
| `PK` / `FK` / `UK` | Primary key / foreign key / unique column |
| `parent \|\|--o{ child` | One parent row has zero or more child rows (FK is required) |
| `parent \|o--o{ child` | Same, but the FK is optional (nullable) |
| `parent \|\|--o\| child` | One-to-one: the child's FK is unique or its primary key |
| Relationship label | The foreign-key column on the child table |
| Quoted text after a column | Allowed enum values |

## 1. Full schema (keys only)

All tables with their primary, foreign and unique keys. The domain diagrams below show every column.

```mermaid
erDiagram
    users ||--o{ advisor_availability : "staff_user_id"
    users ||--o| advisors : "user_id"
    users |o--o{ api_keys : "created_by"
    users |o--o{ audit_events : "actor_id"
    users ||--o{ auth_tokens : "user_id"
    users |o--o{ catalog_drafts : "created_by"
    users |o--o{ conversations : "created_by"
    courses ||--o{ course_offerings : "course_id"
    terms ||--o{ course_offerings : "term_id"
    courses ||--o{ course_prerequisites : "course_id"
    courses ||--o{ course_prerequisites : "prerequisite_id"
    courses ||--o{ course_sections : "course_id"
    terms ||--o{ course_sections : "term_id"
    users |o--o{ course_sections : "instructor_user_id"
    users |o--o{ import_jobs : "actor_id"
    integrations ||--o{ integration_events : "integration_id"
    programs ||--o{ program_requirements : "program_id"
    users ||--o{ sessions : "user_id"
    users ||--o| students : "user_id"
    programs ||--o{ students : "program_id"
    terms |o--o{ students : "start_term_id"
    users |o--o{ system_settings : "updated_by"
    users ||--o| user_preferences : "user_id"
    students ||--o| advisor_student_assignments : "student_id"
    advisors ||--o{ advisor_student_assignments : "advisor_id"
    students ||--o{ ai_threads : "student_id"
    students ||--o{ approval_requests : "student_id"
    advisors |o--o{ approval_requests : "advisor_id"
    terms |o--o{ approval_requests : "term_id"
    users |o--o{ approval_requests : "decided_by"
    students ||--o| calendar_feeds : "student_id"
    conversations ||--o{ conversation_participants : "conversation_id"
    users ||--o{ conversation_participants : "user_id"
    students ||--o{ enrollments : "student_id"
    courses ||--o{ enrollments : "course_id"
    course_sections |o--o{ enrollments : "section_id"
    students ||--o{ events : "student_id"
    students ||--o{ meetings : "student_id"
    advisors |o--o{ meetings : "advisor_id"
    users ||--o{ meetings : "staff_user_id"
    conversations ||--o{ messages : "conversation_id"
    users |o--o{ messages : "sender_id"
    students ||--o{ plan_items : "student_id"
    courses ||--o{ plan_items : "course_id"
    terms ||--o{ plan_items : "term_id"
    students ||--o{ study_sessions : "student_id"
    ai_threads ||--o{ ai_messages : "thread_id"
    enrollments ||--o{ grade_items : "enrollment_id"
    ai_messages |o--o{ ai_flags : "message_id"
    students |o--o{ ai_flags : "student_id"
    users |o--o{ ai_flags : "resolved_by"
    course_sections |o--o{ assignments : "section_id"
    programs |o--o{ assignments : "program_id"
    grade_items |o--o{ assignments : "grade_item_id"
    assignments ||--o{ assignment_submissions : "assignment_id"
    students ||--o{ assignment_submissions : "student_id"

    users {
        int user_id PK
        string email UK
        string google_sub UK
    }
    students {
        int student_id PK
        int user_id FK, UK
        string email UK
        string student_number UK
        int program_id FK
        int start_term_id FK
    }
    advisors {
        int advisor_id PK
        int user_id FK, UK
    }
    advisor_student_assignments {
        int student_id PK, FK
        int advisor_id FK
    }
    sessions {
        int id PK
        int user_id FK
        string token_hash UK
    }
    auth_tokens {
        int id PK
        int user_id FK
        string token_hash UK
    }
    login_attempts {
        int id PK
    }
    user_preferences {
        int user_id PK, FK
    }
    programs {
        int program_id PK
    }
    program_requirements {
        int requirement_id PK
        int program_id FK
    }
    courses {
        int course_id PK
        string course_code UK
    }
    course_prerequisites {
        int course_id PK, FK
        int prerequisite_id PK, FK
    }
    course_offerings {
        int course_id PK, FK
        int term_id PK, FK
    }
    catalog_drafts {
        int id PK
        int created_by FK
    }
    terms {
        int id PK
        string name UK
    }
    course_sections {
        int id PK
        int course_id FK
        int term_id FK
        int instructor_user_id FK
    }
    enrollments {
        int enrollment_id PK
        int student_id FK
        int course_id FK
        int section_id FK
    }
    grade_items {
        int id PK
        int enrollment_id FK
    }
    study_sessions {
        int id PK
        int student_id FK
    }
    plan_items {
        int id PK
        int student_id FK
        int course_id FK
        int term_id FK
    }
    approval_requests {
        int id PK
        int student_id FK
        int advisor_id FK
        int term_id FK
        int decided_by FK
    }
    assignments {
        int id PK
        int section_id FK
        int program_id FK
        int grade_item_id FK
    }
    assignment_submissions {
        int id PK
        int assignment_id FK
        int student_id FK
    }
    conversations {
        int id PK
        int created_by FK
    }
    conversation_participants {
        int conversation_id PK, FK
        int user_id PK, FK
    }
    messages {
        int id PK
        int conversation_id FK
        int sender_id FK
    }
    meetings {
        int id PK
        int student_id FK
        int advisor_id FK
        int staff_user_id FK
    }
    advisor_availability {
        int id PK
        int staff_user_id FK
    }
    events {
        int id PK
        int student_id FK
    }
    calendar_feeds {
        int student_id PK, FK
        string token_hash UK
    }
    ai_threads {
        int id PK
        int student_id FK
    }
    ai_messages {
        int id PK
        int thread_id FK
    }
    ai_flags {
        int id PK
        int message_id FK
        int student_id FK
        int resolved_by FK
    }
    system_settings {
        string key PK
        int updated_by FK
    }
    audit_events {
        bigint id PK
        int actor_id FK
    }
    integrations {
        string id PK
    }
    integration_events {
        int id PK
        string integration_id FK
    }
    import_jobs {
        int id PK
        int actor_id FK
    }
    api_keys {
        int id PK
        string key_hash UK
        int created_by FK
    }
```

## 2. Identity & access

Who can sign in, their role profiles, sessions and preferences. Tables from other domains appear as plain boxes when they are referenced.

```mermaid
erDiagram
    users ||--o| advisors : "user_id"
    users ||--o{ auth_tokens : "user_id"
    users ||--o{ sessions : "user_id"
    users ||--o| students : "user_id"
    programs ||--o{ students : "program_id"
    terms |o--o{ students : "start_term_id"
    users ||--o| user_preferences : "user_id"
    students ||--o| advisor_student_assignments : "student_id"
    advisors ||--o{ advisor_student_assignments : "advisor_id"

    users {
        int user_id PK
        string name
        string first_name
        string last_name
        string preferred_name
        string email UK
        string password_hash
        enum role "student | advisor | admin"
        bool is_active
        string totp_secret
        bool mfa_enabled
        string google_sub UK
        string title
        bool is_support
        bool bookable
        string helps_with
        datetime created_at
        datetime last_login_at
    }
    students {
        int student_id PK
        int user_id FK, UK
        string name
        string email UK
        string student_number UK
        int program_id FK
        string expected_graduation
        int start_term_id FK
        string goal
        decimal study_goal_hours
    }
    advisors {
        int advisor_id PK
        int user_id FK, UK
        int capacity
        string department
    }
    advisor_student_assignments {
        int student_id PK, FK
        int advisor_id FK
        datetime updated_at
    }
    sessions {
        int id PK
        int user_id FK
        string token_hash UK
        datetime created_at
        datetime expires_at
        datetime revoked_at
        bool remember
        string ip
        string user_agent
    }
    auth_tokens {
        int id PK
        int user_id FK
        string token_hash UK
        enum purpose "reset | invite"
        datetime expires_at
        datetime used_at
        datetime created_at
    }
    login_attempts {
        int id PK
        string email
        string ip
        enum kind "login | reset"
        bool success
        datetime at
    }
    user_preferences {
        int user_id PK, FK
        json data
        datetime updated_at
    }
```

## 3. Academic catalog & records

Programs, the published catalog, terms, sections, enrollments and grades. Tables from other domains appear as plain boxes when they are referenced.

```mermaid
erDiagram
    users |o--o{ catalog_drafts : "created_by"
    courses ||--o{ course_offerings : "course_id"
    terms ||--o{ course_offerings : "term_id"
    courses ||--o{ course_prerequisites : "course_id"
    courses ||--o{ course_prerequisites : "prerequisite_id"
    courses ||--o{ course_sections : "course_id"
    terms ||--o{ course_sections : "term_id"
    users |o--o{ course_sections : "instructor_user_id"
    programs ||--o{ program_requirements : "program_id"
    students ||--o{ enrollments : "student_id"
    courses ||--o{ enrollments : "course_id"
    course_sections |o--o{ enrollments : "section_id"
    students ||--o{ study_sessions : "student_id"
    enrollments ||--o{ grade_items : "enrollment_id"

    programs {
        int program_id PK
        string program_name
        decimal total_required_credits
        string catalog_year
    }
    program_requirements {
        int requirement_id PK
        int program_id FK
        string group_name
        decimal required_credits
        int required_courses
        int credits_per_course
        int sort
        array eligible_courses_ids
        bool requires_approval
    }
    courses {
        int course_id PK
        string course_code UK
        string course_name
        decimal credits
        enum type "Foundation | Core | Elective | Capstone"
        text description
        bool is_active
    }
    course_prerequisites {
        int course_id PK, FK
        int prerequisite_id PK, FK
    }
    course_offerings {
        int course_id PK, FK
        int term_id PK, FK
    }
    catalog_drafts {
        int id PK
        enum entity "course | requirements | term"
        string entity_key
        json data
        int created_by FK
        datetime updated_at
    }
    terms {
        int id PK
        string name UK
        enum season "Spring | Summer | Fall"
        int year
        date start_date
        date end_date
        date registration_opens
        date last_add
        date last_drop
    }
    course_sections {
        int id PK
        int course_id FK
        int term_id FK
        string instructor_name
        int instructor_user_id FK
        string meeting_days
        time start_time
        time end_time
        string room
        string site_url
        string office_hours
        string office_day
        time office_start
        time office_end
        int capacity
    }
    enrollments {
        int enrollment_id PK
        int student_id FK
        int course_id FK
        string term
        enum status "in_progress | completed | failed | withdrawn"
        string grade
        decimal grade_points
        int section_id FK
        int progress_pct
        int absences
        int sessions_held
    }
    grade_items {
        int id PK
        int enrollment_id FK
        string label
        decimal weight
        decimal score
        date due_date
        string status_text
        int sort
    }
    study_sessions {
        int id PK
        int student_id FK
        date day
        decimal hours
    }
```

## 4. Planning & coursework

Degree-plan items, advisor approvals, assignments and submissions. Tables from other domains appear as plain boxes when they are referenced.

```mermaid
erDiagram
    students ||--o{ approval_requests : "student_id"
    advisors |o--o{ approval_requests : "advisor_id"
    terms |o--o{ approval_requests : "term_id"
    users |o--o{ approval_requests : "decided_by"
    students ||--o{ plan_items : "student_id"
    courses ||--o{ plan_items : "course_id"
    terms ||--o{ plan_items : "term_id"
    course_sections |o--o{ assignments : "section_id"
    programs |o--o{ assignments : "program_id"
    grade_items |o--o{ assignments : "grade_item_id"
    assignments ||--o{ assignment_submissions : "assignment_id"
    students ||--o{ assignment_submissions : "student_id"

    plan_items {
        int id PK
        int student_id FK
        int course_id FK
        int term_id FK
        enum status
        string note
        enum source "student | ai | advisor"
        datetime created_at
    }
    approval_requests {
        int id PK
        int student_id FK
        int advisor_id FK
        enum type "plan | form | overload | swap | other"
        string title
        int term_id FK
        json payload
        json precheck
        enum status "pending | approved | changes_requested | withdrawn"
        text comment
        datetime decided_at
        int decided_by FK
        datetime created_at
    }
    assignments {
        int id PK
        int section_id FK
        int program_id FK
        string title
        string short_title
        enum type "Individual | Team | Form"
        datetime due_at
        string weight_text
        text description
        json default_steps
        string submission_url
        int grade_item_id FK
    }
    assignment_submissions {
        int id PK
        int assignment_id FK
        int student_id FK
        enum status "todo | in_progress | submitted | graded"
        json steps_done
        datetime submitted_at
        decimal score
        string score_text
        json form_fields
        text feedback
    }
```

## 5. Communication & scheduling

Conversations, meetings, booking windows, personal events and calendar feeds. Tables from other domains appear as plain boxes when they are referenced.

```mermaid
erDiagram
    users ||--o{ advisor_availability : "staff_user_id"
    users |o--o{ conversations : "created_by"
    students ||--o| calendar_feeds : "student_id"
    conversations ||--o{ conversation_participants : "conversation_id"
    users ||--o{ conversation_participants : "user_id"
    students ||--o{ events : "student_id"
    students ||--o{ meetings : "student_id"
    advisors |o--o{ meetings : "advisor_id"
    users ||--o{ meetings : "staff_user_id"
    conversations ||--o{ messages : "conversation_id"
    users |o--o{ messages : "sender_id"

    conversations {
        int id PK
        enum kind "direct | group | system"
        string title
        int created_by FK
        datetime created_at
        datetime last_message_at
    }
    conversation_participants {
        int conversation_id PK, FK
        int user_id PK, FK
        datetime last_read_at
        datetime joined_at
    }
    messages {
        int id PK
        int conversation_id FK
        int sender_id FK
        text text
        datetime created_at
    }
    meetings {
        int id PK
        int student_id FK
        int advisor_id FK
        int staff_user_id FK
        datetime starts_at
        datetime ends_at
        enum format "in_person | online"
        string location
        string video_url
        string topic
        string note
        bool attach_plan
        enum status
        datetime proposed_starts_at
        text advisor_notes
        datetime reminded_at
        datetime created_at
        datetime updated_at
    }
    advisor_availability {
        int id PK
        int staff_user_id FK
        int weekday
        time start_time
        time end_time
        enum kind "booking | office_hours"
        string location
    }
    events {
        int id PK
        int student_id FK
        string title
        enum type "Study | Team | Office hours | Advising | Class"
        date date
        time start_time
        time end_time
        string location
        string note
        int reminder_minutes
        enum source "student | ai"
        datetime created_at
    }
    calendar_feeds {
        int student_id PK, FK
        string token_hash UK
        int version
        datetime created_at
    }
```

## 6. AI advisor & platform

AI threads and flags, settings, audit log, integrations, imports and API keys. Tables from other domains appear as plain boxes when they are referenced.

```mermaid
erDiagram
    users |o--o{ api_keys : "created_by"
    users |o--o{ audit_events : "actor_id"
    users |o--o{ import_jobs : "actor_id"
    integrations ||--o{ integration_events : "integration_id"
    users |o--o{ system_settings : "updated_by"
    students ||--o{ ai_threads : "student_id"
    ai_threads ||--o{ ai_messages : "thread_id"
    ai_messages |o--o{ ai_flags : "message_id"
    students |o--o{ ai_flags : "student_id"
    users |o--o{ ai_flags : "resolved_by"

    ai_threads {
        int id PK
        int student_id FK
        string title
        datetime created_at
        datetime updated_at
    }
    ai_messages {
        int id PK
        int thread_id FK
        enum role "user | assistant"
        enum kind "answer | handoff | limit"
        text text
        json payload
        string engine
        int rating
        datetime created_at
        int input_tokens
        int output_tokens
    }
    ai_flags {
        int id PK
        int message_id FK
        int student_id FK
        text question
        text answer
        text issue
        enum source "student | advisor | auto"
        enum status "Open | Resolved | Dismissed"
        int resolved_by FK
        datetime resolved_at
        datetime created_at
    }
    system_settings {
        string key PK
        json value
        datetime updated_at
        int updated_by FK
    }
    audit_events {
        bigint id PK
        datetime at
        int actor_id FK
        string actor_label
        enum actor_role "Admin | Advisor | Student | System"
        string action
        string summary
        string target_type
        string target_id
        json changes
        string ip
        enum result "success | failed"
        string error
    }
    integrations {
        string id PK
        bool enabled
        json config
        datetime last_sync_at
        text last_error
        datetime updated_at
    }
    integration_events {
        int id PK
        string integration_id FK
        string text
        datetime created_at
    }
    import_jobs {
        int id PK
        enum type "courses | enrollments | grades"
        string filename
        text body
        int created
        int updated
        json skipped
        int actor_id FK
        datetime created_at
    }
    api_keys {
        int id PK
        string name
        string key_hash UK
        string last4
        string scope
        int created_by FK
        datetime created_at
        datetime last_used_at
        datetime revoked_at
    }
```

## 7. Table reference

| Domain | Table | Purpose | Spec |
|---|---|---|---|
| Identity & access | `users` | Every account (student, advisor, admin) with role, status and login fields | 02, 31 |
| Identity & access | `students` | Student profile: program, student number, expected graduation | 10 |
| Identity & access | `advisors` | Advisor profile: department and advisee capacity | 32 |
| Identity & access | `advisor_student_assignments` | Each student's one assigned advisor | 31, 32 |
| Identity & access | `sessions` | Cookie sessions (only the SHA-256 of the token is stored) | 02 |
| Identity & access | `auth_tokens` | Password-reset and invite links (hashed) | 02 |
| Identity & access | `login_attempts` | Sign-in attempts for rate limiting | 02 |
| Identity & access | `user_preferences` | Per-user preference JSON (privacy, notifications, bookings) | 17 |
| Academic catalog & records | `programs` | Degree programs and total required credits | 33 |
| Academic catalog & records | `program_requirements` | Requirement groups of a program with eligible courses | 12, 33 |
| Academic catalog & records | `courses` | Course catalog | 33 |
| Academic catalog & records | `course_prerequisites` | Course → prerequisite course pairs | 33 |
| Academic catalog & records | `course_offerings` | Which course is offered in which term (the only source of 'offered') | 33 |
| Academic catalog & records | `catalog_drafts` | Unpublished catalog edits, applied together on publish | 33 |
| Academic catalog & records | `terms` | Academic terms with registration and add/drop dates | 33 |
| Academic catalog & records | `course_sections` | Scheduled sections: days, times, room, instructor, office hours | 11, 14 |
| Academic catalog & records | `enrollments` | A student's course record with status and grade | 11 |
| Academic catalog & records | `grade_items` | Graded components of an enrollment (weight, score) | 11 |
| Academic catalog & records | `study_sessions` | Logged study hours per day | 10 |
| Planning & coursework | `plan_items` | Courses planned for future terms | 12 |
| Planning & coursework | `approval_requests` | Plan and form requests sent to the advisor | 12, 15 |
| Planning & coursework | `assignments` | Section coursework and program advising items (forms) | 15 |
| Planning & coursework | `assignment_submissions` | A student's progress and submission for an assignment | 15 |
| Communication & scheduling | `conversations` | Direct, group and system conversations | 16 |
| Communication & scheduling | `conversation_participants` | Members of a conversation with last-read time | 16 |
| Communication & scheduling | `messages` | Messages in a conversation | 16 |
| Communication & scheduling | `meetings` | Booked meetings between a student and a staff member | 18 |
| Communication & scheduling | `advisor_availability` | Staff booking windows and office hours | 18 |
| Communication & scheduling | `events` | Students' personal calendar events | 14 |
| Communication & scheduling | `calendar_feeds` | Private .ics feed token per student (hashed, versioned) | 14 |
| AI advisor & platform | `ai_threads` | AI advisor conversation threads | 13 |
| AI advisor & platform | `ai_messages` | Questions and answers in a thread, with engine and rating | 13 |
| AI advisor & platform | `ai_flags` | Reported or auto-flagged AI answers for admin review | 13, 34 |
| AI advisor & platform | `system_settings` | Institution, security, retention, branding and AI settings (JSON by key) | 34, 37 |
| AI advisor & platform | `audit_events` | Audit log of every change and sign-in | 36 |
| AI advisor & platform | `integrations` | CSV, mail and calendar integrations and their status | 35 |
| AI advisor & platform | `integration_events` | Recent activity per integration | 35 |
| AI advisor & platform | `import_jobs` | CSV imports (courses, enrollments, grades) and their results | 35 |
| AI advisor & platform | `api_keys` | Reporting API keys (sha256 + last 4 only) | 35 |




## Course Deliverables

## Presentations (Sprint Reviews)

### Sprint 0

a) [Watch Deliverable 1 Presentation Video](https://youtu.be/yuWPDbfnWIQ) | [Click here to download mp4 File](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Presentaions/AI%20Academic%20Advisement%20Sprint0.mp4) <br/>
b) [View Deliverable 1 Presentation Slides as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Presentaions/AI_Academic_Advisement_Sprint0.pdf) | [Download Deliverable 1 Presentation Slides as PowerPoint](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Presentaions/AI_Academic_Advisement_Sprint0.pptx)

### Sprint 1

a) [Watch Deliverable 2 Presentation Video](https://) | [Click here to download mp4 File](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Presentaions/) <br/>
b) [View Deliverable 2 Presentation Slides as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Presentaions/AcadMate_Sprint1_Presentation.pdf) | [Download Deliverable 2 Presentation Slides as PowerPoint](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Presentaions/AcadMate_Sprint1_Presentation.pptx)

## Sprint Burndown Charts and Completed Tasks

[Sprint 0 Completed Tasks](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/jira/Sprint0%20task%20completion.png)<br/>
[Sprint 1 Burndown Chart](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/jira/Sprint0%20task%20completion.png)

## Retrospectives
[Sprint 0 Retrospectives](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Retrospectives/sprint%200%20retrospective.png) <br/>
[Watch Sprint 1 Retrospective](https://) | [Download mp4 File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Retrospectives/KneeVision%20-%20Sprint%201%20Retrospective.mp4)

## Sprint Planning
[Watch Sprint 1 Planning Video](https://) | [Download mp4 File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Planning/KneeVision%20-%20Sprint%201%20Planning.mp4)<br/>
[Watch Sprint 2 Planning Video](https://) | [Download mp4/zip File](https://github.com/htmw/STARLABS/blob/main/Documents/Videos/Planning/KneeVision%20-%20Sprint%202%20Planning.mp4)

# Product User Stories and Acceptance Criteria

[View Sprint 1 User Stories as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/Acadmate_User_Stories_13.pdf) | [Download as Excel Workbook](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Github%20wiki%20page/Acadmate_User_Stories_13.xlsx)

# Application Test Cases

[View Test Cases as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/Acadmate_Test_Cases_15.pdf) | [Download as Excel Workbook](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Github%20wiki%20page/Acadmate_Test_Cases_15.xlsx)

## Team Working Agreement
[Team Working Agreement PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Team%20Agremment/Team-Working-Agreement.pdf) | [Download Team Working Agreement](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Team%20Agremment/Team-Working-Agreement.docx)

## Product Personas


| Persona | Bio | Quote | Goals | Frustrations |
|---|---|---|---|---|
| <img src="https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Personas/thumb-student.png" width="90"/><br/>**Lucas Vance**<br/>Student, Age 20 | **Education:** Sophomore, Computer Science<br/>**Hometown:** Springfield, IL<br/>**Family:** Single, lives with roommates<br/>**Occupation:** Full-time student, part-time barista | *"I want to stay on track and reach my goals."* | • Track grades, attendance and progress<br/>• Understand why support is recommended<br/>• Receive personalized actions and resources<br/>• Ask academic questions through the AI advisor | • Fragmented academic information<br/>• Late awareness of declining performance<br/>• Generic rather than personalized support |
| <img src="https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Personas/thumb-advisor.png" width="90"/><br/>**Elena Sterling**<br/>Academic Advisor, Age 38 | **Education:** M.Ed., Higher Education Counseling<br/>**Hometown:** Denver, CO<br/>**Family:** Married, two children<br/>**Occupation:** Academic Advisor, Student Success Office | *"I want to support my students before they fall behind."* | • Monitor assigned students<br/>• Prioritize students needing intervention<br/>• Review risk explanations and recommendations<br/>• Record interventions and follow-up | • Large advising caseloads<br/>• Manual review of multiple data sources<br/>• Limited time for proactive outreach |
| <img src="https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Personas/thumb-administrator.png"  width="90"/><br/>**Leo Mercer**<br/>Administrator, Age 45 | **Education:** MBA, Information Systems<br/>**Hometown:** Chicago, IL<br/>**Family:** Married<br/>**Occupation:** Director of Academic Systems | *"I want a safe, reliable system that improves student outcomes."* | • Manage users, roles and resources<br/>• Maintain approved advising content<br/>• Monitor system usage and outcomes<br/>• Support governance and auditability | • Data privacy and access control<br/>• Consistency of advising information<br/>• Responsible use of AI |

