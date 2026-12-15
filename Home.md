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



| | | |
|:---:|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/d8f251b0-f0ca-48e7-8716-5c17cb86e892" width="150"> <br>**Tafadzwa Nhesvure**<br>Product Owner/ AI/ML Developer|<img src="https://github.com/user-attachments/assets/21a4ae72-82e3-4966-9599-392da14e8bf3" width="150"><br>**Pranali Dukhande**<br>ScrumMaster/ Backend Developer | <img src="https://github.com/user-attachments/assets/d36ea11c-cedc-4a81-b85e-5b035924669f" width="150"><br>**Datta Vardhan Reddy Kontham**<br>Database Manager/Backend Developer |
| <img src="https://github.com/user-attachments/assets/dc8ce8ba-c31b-4a27-97d5-e42830c0b9be" width="150"><br>**Pragnan Chintu Gulivindala**<br>Tester| <img src="https://github.com/user-attachments/assets/fbda8042-9665-40b6-90c1-bbe1bafeb9a7" width="150"><br>**Liangxian Li**<br>Backend Developer | <img src="https://github.com/user-attachments/assets/e4ef4835-27f3-4367-aa13-71d124476c76" width="150"><br>**Lyno Chihwehwete**<br>Frontend Developer/LLM Developer|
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

```mermaid
flowchart LR
    student(["🎓 Student"])
    advisor(["🧑‍🏫 Faculty advisor"])
    admin(["🛠️ Administrator"])

    subgraph acadmate["Acadmate"]
        spa["Web app (SPA)<br/>React + Vite"]
        api["Acadmate API<br/>FastAPI · /api/v1"]
        db[("PostgreSQL")]
        spa -- "JSON over HTTPS<br/>session cookie" --> api
        api -- "SQLAlchemy" --> db
    end

    student --> spa
    advisor --> spa
    admin --> spa

    api -- "AI answers<br/>(only if key set)" --> claude["Anthropic API<br/>Claude Opus 5.5"]
    api -- "invites, resets,<br/>notices" --> smtp["School SMTP server"]
    api -- "OAuth connect" --> oauth["Google / Microsoft<br/>calendar OAuth"]
    cal["Google / Outlook<br/>calendar apps"] -- "subscribe to .ics feed" --> api
    sis["Student information system<br/>(CSV export)"] -- "courses, enrollments,<br/>grades CSV" --> api
    bi["Reporting tools"] -- "Bearer API key<br/>reports:read" --> api
```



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

## 1. Full schema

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

## Application Manuals

### User Manual

1. [View User Manual as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/AcadMate%20User%20Manual.pdf)
2. [Download User Manual as Word Document](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/AcadMate%20User%20Manual.docx)

### Deployment Manual

1. [View Deployment Manual as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/AcadMate%20Deployment%20Manual.pdf)
2. [Download Deployment Manual as Word Document](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/AcadMate%20Deployment%20Manual.docx)

### API Documentation

1. [View API Documentation as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/AcadMate%20API%20Reference.pdf)
2. [Download API Documentation as Word Document](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/AcadMate%20API%20Reference.docx)

### AcadMate Technical Paper

1. [View Technical Paper as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/AcadMate_Technical_Paper.pdf)
2. [Download Technical Paper as Word Document](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/AcadMate_Technical_Paper.docx)


## Course Deliverables

## Presentations (Sprint Reviews)

### Sprint 0

a) [Watch Deliverable 1 Presentation Video](https://youtu.be/yuWPDbfnWIQ) | [Click here to download mp4 File](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Presentaions/AI%20Academic%20Advisement%20Sprint0.mp4) <br/>
b) [View Deliverable 1 Presentation Slides as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Presentaions/AI_Academic_Advisement_Sprint0.pdf) | [Download Deliverable 1 Presentation Slides as PowerPoint](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Presentaions/AI_Academic_Advisement_Sprint0.pptx)

### Sprint 1

a) [Watch Deliverable 2 Presentation Video](https://www.youtube.com/watch?v=BbwzGKvW8Xc) | [Click here to download mp4 File](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Presentaions/AI%20Academic%20Advisement%20Sprint1.mp4) <br/>
b) [View Deliverable 2 Presentation Slides as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Presentaions/AcadMate_Sprint1_Presentation.pdf) | [Download Deliverable 2 Presentation Slides as PowerPoint](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Presentaions/AcadMate_Sprint1_Presentation.pptx) <br/>
[View Sprint 1 Demo Video](https://www.youtube.com/watch?v=_Iuxf40Hbtk) | [Download Sprint 1 Demo Video]()

### Sprint 2

a) [Watch Deliverable 3 Presentation Video](https://www.youtube.com/watch?v=xpotyJwqRiQ)  <br/>
b) [View Deliverable 3 Presentation Slides as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Presentaions/AcadMate_Sprint_2_Presentation.pdf) | [Download Deliverable 2 Presentation Slides as PowerPoint](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Presentaions/AcadMate_Sprint_2_Presentation.pptx)<br/>
   [View Sprint 2 Demo Video](https://www.youtube.com/watch?v=Be1fnvx97ns) | [Download Sprint 2 Demo Video]()

### Sprint 3

a) [Watch Deliverable 4 Presentation Video](https://www.youtube.com/watch?v=qpW5CtEylJ4) | [Download sprint 3 Presentation Video](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Presentaions/AI%20Academic%20Advisement%20Sprint%203.mp4) <br/>
b) [View Deliverable 4 Presentation Slides as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Presentaions/AcadMate%20%C2%B7%20Sprint%203%20Presentation.pdf) | [Download Deliverable 3 Presentation Slides as PowerPoint](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Presentaions/AcadMate%20%C2%B7%20Sprint%203%20Presentation.pptx)<br/>
   [View Sprint 3 Demo Video](https://www.youtube.com/watch?v=8t8vltOei2U) | [Download Sprint 3 Demo Video](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Presentaions/Sprint%203%20Demo.mp4)

## Sprint Planning

* [Watch Sprint 2 Planning Video](https://www.youtube.com/watch?v=YZCaPvA02cc) | [Click here to download mp4 File](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Sprint%20Planning/sprint%203%20planning.mp4)  <br/>
* [Watch Sprint 3 Planning Video](https://www.youtube.com/watch?v=Wy8U2pqgI1Q) | [Click here to download mp4 File](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Sprint%20Planning/sprint%203%20planning.mp4) <br/>

## Sprint Burndown Charts and Completed Tasks

* [Sprint 0 Completed Tasks](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/jira/Sprint0%20task%20completion.png)<br/>
* [Sprint 1 Burndown Chart](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Burndown%20chart/sprint%201%20burndown.png) <br/>
* [Sprint 2 Burndown Chart](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Burndown%20chart/Sprint%202%20Burndown.png)<br/>
* [Sprint 3 Burndown Chart](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Burndown%20chart/sprint%203%20burndown.png)

## Retrospectives
* [Sprint 0 Retrospectives](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Retrospectives/sprint%200%20retrospective.png) <br/>
* [Watch Sprint 1 Retrospective](https://www.youtube.com/watch?v=quwdIvxWyl4) | [Download mp4 File](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Retrospectives/video1275820931.mp4) <br/>
* [Watch Sprint 2 Retrospective](https://www.youtube.com/watch?v=J027pw-TVeY) | [Download mp4 File](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Retrospectives/Sprint2%20retrospective.mp4) <br/>
* [Watch Sprint 3 Retrospective](https://www.youtube.com/watch?v=vtsMfqHf2z4) | [Download mp4 File](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Presentaions/Sprint%203%20Retrospective.mp4)


# Product User Stories and Acceptance Criteria

* [View Sprint 1 User Stories as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/Acadmate_User_Stories_13.pdf) | [Download Sprint 1 User Stories as Excel Workbook](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Github%20wiki%20page/Acadmate_User_Stories_13.xlsx) <br/>
* [View Sprint 2 User Stories as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/AcadMate_Sprint2_User_Stories.pdf) | [Download Sprint 2 User Stories as Excel Workbook](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Github%20wiki%20page/AcadMate_Sprint2_User_Stories.xlsx)<br/>
* [View Sprint 3 User Stories as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/AcadMate_Sprint3_User_Stories.pdf) | [Download Sprint 3 User Stories as Excel Workbook](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Github%20wiki%20page/AcadMate_Sprint3_User_Stories.xlsx)

# Application Test Cases

* [View Sprint 1 Test Cases as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/Acadmate_Test_Cases_15.pdf) | [Download Sprint 1 Test Cases as Excel Workbook](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Github%20wiki%20page/Acadmate_Test_Cases_15.xlsx) <br/>
* [View Sprint 2 Test Cases as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/AcadMate_Sprint2_Test_Cases.pdf) | [Download Sprint 2 Test Cases as Excel Workbook](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/AcadMate_Sprint2_Test_Cases.xlsx) <br/>
* [View Sprint 3 Test Cases as PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/AcadMate_Sprint3_Test_Cases.pdf) | [Download Sprint 3 Test Cases as Excel Workbook](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Github%20wiki%20page/AcadMate_Sprint3_Test_Cases.xlsx)

## Team Working Agreement
[Team Working Agreement PDF](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Team%20Agremment/Team-Working-Agreement.pdf) | [Download Team Working Agreement](https://github.com/htmw/F2026-Team3/raw/main/Doumentation/Team%20Agremment/Team-Working-Agreement.docx)

# Project Artifacts

1. [Context Diagram](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/Acadmate_Context_Diagram.png) <br/>
2. [State Diagram](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/Acadmate_State_Diagram.png) <br/>
3. [Sequence Diagram](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/Acadmate_Sequence_Diagram.png) <br/>
4. [Class Diagram](https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/Acadmate_Class_Diagram.png) <br/>

## Product Personas


| Persona | Bio | Quote | Goals | Frustrations |
|---|---|---|---|---|
| <img src="https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Personas/thumb-student.png" width="90"/><br/>**Lucas Vance**<br/>Student, Age 20 | **Education:** Sophomore, Computer Science<br/>**Hometown:** Springfield, IL<br/>**Family:** Single, lives with roommates<br/>**Occupation:** Full-time student, part-time barista | *"I want to stay on track and reach my goals."* | • Track grades, attendance and progress<br/>• Understand why support is recommended<br/>• Receive personalized actions and resources<br/>• Ask academic questions through the AI advisor | • Fragmented academic information<br/>• Late awareness of declining performance<br/>• Generic rather than personalized support |
| <img src="https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Personas/thumb-advisor.png" width="90"/><br/>**Elena Sterling**<br/>Academic Advisor, Age 38 | **Education:** M.Ed., Higher Education Counseling<br/>**Hometown:** Denver, CO<br/>**Family:** Married, two children<br/>**Occupation:** Academic Advisor, Student Success Office | *"I want to support my students before they fall behind."* | • Monitor assigned students<br/>• Prioritize students needing intervention<br/>• Review risk explanations and recommendations<br/>• Record interventions and follow-up | • Large advising caseloads<br/>• Manual review of multiple data sources<br/>• Limited time for proactive outreach |
| <img src="https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Personas/thumb-administrator.png"  width="90"/><br/>**Leo Mercer**<br/>Administrator, Age 45 | **Education:** MBA, Information Systems<br/>**Hometown:** Chicago, IL<br/>**Family:** Married<br/>**Occupation:** Director of Academic Systems | *"I want a safe, reliable system that improves student outcomes."* | • Manage users, roles and resources<br/>• Maintain approved advising content<br/>• Monitor system usage and outcomes<br/>• Support governance and auditability | • Data privacy and access control<br/>• Consistency of advising information<br/>• Responsible use of AI |

