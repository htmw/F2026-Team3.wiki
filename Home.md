# AcadMate

***
<p align="center">
  <img width="250" height="200" alt="LOGO"  src="https://github.com/user-attachments/assets/4bc0a02f-9661-4642-9e86-3e076b3facef" />
<br>
  <em> AI-Powered Technology for Learning and Excellence</em>
</p>

***

## Project Description 

AcadMate is an AI-Powered Personalized Academic Advisement System that helps students and academic advisors monitor academic progress, identify students who may need support, explain the factors contributing to academic risk, and provide personalized recommendations.

## Team Members

|  | <img src="https://github.com/user-attachments/assets/7adceb77-7149-42b7-b236-273dd0058a4f" width="150"><br>**Henry Wong**<br>Mentor |  |
|:---:|:---:|:---:|
| <img src="images/photo3.png" width="150"><br>**Tafadzwa Nhesvure**<br>Product Owner/ AI/ML Developer|<img src="https://github.com/user-attachments/assets/21a4ae72-82e3-4966-9599-392da14e8bf3" width="150"><br>**Pranali Dukhande**<br>SrumMaster/ Backend Devloper | <img src="images/photo5.png" width="150"><br>**Datta Vardhan Reddy Kontham**<br>Database Manger/Backend Devloper |
| <img src="https://github.com/user-attachments/assets/dc8ce8ba-c31b-4a27-97d5-e42830c0b9be" width="150"><br>**Pragnan Chintu Gulivindala**<br>Tester| <img src="https://github.com/user-attachments/assets/fbda8042-9665-40b6-90c1-bbe1bafeb9a7" width="150"><br>**Liangxian Li**<br>Backend Devloper | <img src="images/photo9.png" width="150"><br>**Lyno Chihwehwete**<br>Frontend Devloper/LLM Devloper|
|  | <img src="images/photo11.png" width="150"><br>**Saisai Hu**<br>Developer |  |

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


### Diagrams

#### Architecture Diagram

### Languages and Tools

### Course Deliverables

#### Presentations (Sprint Reviews)

##### Sprint 0

#### Sprint Burndown Charts and Completed Tasks

#### Sprint Planning

#### Retrospectives

#### Team Working Agreement

##### Product Personas



