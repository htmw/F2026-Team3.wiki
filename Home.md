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
  'primaryColor': '#f5f5f5',
  'primaryTextColor': '#000000',
  'primaryBorderColor': '#333333',
  'lineColor': '#444444',
  'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif',
  'fontSize': '15px'
}}}%%
flowchart TB
    subgraph SRC["STUDENT DATA SOURCES"]
        direction TB
        LMS["LMS<br/>(Canvas / Blackboard)"]
        SIS["SIS<br/>(Banner / PeopleSoft)"]
        GB["Gradebook"]
        SV["Surveys"]
    end

    ING["DATA INGESTION<br/>&amp; PIPELINE"]
    STORE[("CORE DATA STORAGE<br/>• Student Profiles<br/>• Academic History<br/>• Interaction Logs")]

    subgraph PAE["PREDICTIVE ANALYTICS ENGINE (AI)"]
        direction TB
        ML["Machine Learning Models"]
        RI["Risk Identification"]
        EWS["Early Warning System"]
    end

    EXP["EXPLANATION<br/>MODULE (AI)"]

    subgraph PE["PERSONALIZATION ENGINE (AI)"]
        direction TB
        RA["Recommendation Algorithms"]
        DAS["Degree Audit System"]
        LPP["Learning Path Planning"]
    end

    DASH["ACADEMIC RISK<br/>DASHBOARD"]
    ADV["ACADEMIC<br/>ADVISORS"]
    AI_UI["ADVISEMENT<br/>INTERFACE"]
    STU["STUDENTS"]

    LMS -- Feeds Data --> ING
    SIS -- Feeds Data --> ING
    GB -- Feeds Data --> ING
    SV -- Feeds Data --> ING

    ING -- Processes --> STORE
    STORE -- Predicts Risk --> PAE
    STORE -- Processes --> PE

    PAE -- Predicts Risk --> DASH
    PAE -- Generates Explanations --> EXP
    EXP -- Generates Explanations --> DASH
    EXP -- Explanation of Risk Factors --> AI_UI
    PE -- Provides Recommendations --> AI_UI

    DASH -- Output --> ADV
    AI_UI -- Interacts --> STU
    ADV -- Interacts --> STU
    STU -. Monitors Progress .-> ING

    classDef source fill:#ffffff,stroke:#555555,stroke-width:1.5px,color:#000000
    classDef pipeline fill:#e6e6e6,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef engine fill:#f2f2f2,stroke:#333333,stroke-width:1.5px,color:#000000
    classDef output fill:#d9d9d9,stroke:#000000,stroke-width:2px,color:#000000
    classDef person fill:#bfbfbf,stroke:#000000,stroke-width:2px,color:#000000

    class LMS,SIS,GB,SV source
    class ING,STORE pipeline
    class ML,RI,EWS,RA,DAS,LPP,EXP engine
    class DASH,AI_UI output
    class ADV,STU person

    style SRC fill:#fafafa,stroke:#555555,stroke-width:1.5px
    style PAE fill:#fafafa,stroke:#555555,stroke-width:1.5px
    style PE fill:#fafafa,stroke:#555555,stroke-width:1.5px
```

### Core Algorithms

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



