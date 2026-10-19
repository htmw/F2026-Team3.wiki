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

<img width="300" alt="Architecture " src="https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/Acadmate_Architecture.png" />
  <br>
## ER Diagram
<img width="300" alt="er" src="https://github.com/htmw/F2026-Team3/blob/main/Doumentation/Github%20wiki%20page/Acadmate_ER_Diagram.png" />
  <br>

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

