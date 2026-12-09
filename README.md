
# Oculus

### AI-Powered Cyber Hygiene Monitoring System

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge)

---

## Overview

**Oculus** is a multi-agent AI-powered cyber hygiene monitoring platform designed to proactively improve an organization's security culture.

The platform transforms passive cybersecurity learning into an engaging, hands-on experience by analyzing real-time user behaviors and synthesizing them into a unified, gamified **Cyber Hygiene Score**.

Oculus aims to strengthen organizational security by promoting security awareness, identifying risky behaviors, and encouraging employees to adopt better cybersecurity practices.

---

## Key Features

- **Multi-Agent AI Architecture:** Specialized agents for monitoring and analyzing cybersecurity behaviors.
- **Cyber Hygiene Scoring:** A unified scoring mechanism for evaluating employee security practices.
- **Phishing Simulation:** Interactive simulations to assess employee awareness of phishing threats.
- **Authentication Monitoring:** Analysis of authentication-related security behaviors.
- **Password and 2FA Assessment:** Evaluation of password hygiene and two-factor authentication practices.
- **Web Security Monitoring:** Identification of potentially malicious websites and unsafe browsing activities.
- **AI-Powered Chatbot:** Context-aware cybersecurity guidance and recommendations.
- **Gamification:** Leaderboards, scores, and daily security tasks to encourage employee engagement.
- **Role-Based Dashboards:** Dedicated interfaces for administrators and employees.

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Backend | Python, FastAPI |
| Frontend | React.js, Tailwind CSS |
| Database | PostgreSQL |
| AI/ML Framework | LangChain |
| Web Security | Google Safe Browsing API |
| Architecture | Multi-Agent AI System |
| API Communication | REST APIs |

---

## UI Design and Theme

Oculus features a vibrant purple theme designed to provide a modern, engaging, and user-friendly experience.

| UI Component | Design |
|--------------|--------|
| Background | Purple `#6A0DAD` |
| Header Buttons | Black background with white text |
| CTA Buttons | Neon yellow-green `#AFFF00` with black text |
| Forms | Semi-transparent white backgrounds |

The interface combines contrasting colors with intuitive navigation to improve readability and accessibility.

---

## Getting Started

Follow the instructions below to set up and run Oculus locally.

### Prerequisites

Ensure the following technologies are installed on your system:

- Python
- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Oculus
```

### 2. Install Backend Dependencies

```bash
pip install -r requirements.txt
```

### 3. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 4. Configure the Database

Create a PostgreSQL database and configure the required database credentials according to the project's backend configuration.

Configure any required API keys before starting the application.

### 5. Start the Backend

From the project root directory, run:

```bash
python main.py
```

### 6. Start the Frontend

Open a separate terminal and run:

```bash
cd frontend
npm start
```

The application can now be accessed through the local URL displayed in the terminal.

---

## System Workflow

```mermaid
flowchart TD
    A[Employee Security Activities] --> B[Multi-Agent Monitoring System]
    B --> C[Authentication Monitoring]
    B --> D[Phishing Simulation]
    B --> E[Web Security Monitoring]
    B --> F[Password and 2FA Assessment]
    C --> G[Cyber Hygiene Scoring Engine]
    D --> G
    E --> G
    F --> G
    G --> H[PostgreSQL Database]
    H --> I[Employee Dashboard]
    H --> J[Administrator Dashboard]
    I --> K[Personalized Recommendations]
    I --> L[Gamification and Leaderboard]
```

---

## Project Objectives

- Improve organizational cybersecurity awareness.
- Identify and reduce risky employee behaviors.
- Encourage proactive cybersecurity practices.
- Provide actionable security insights through AI.
- Promote continuous learning through gamification.
- Strengthen the human layer of organizational cybersecurity.

---

## Future Enhancements

- Advanced behavioral anomaly detection.
- Enhanced AI-driven security recommendations.
- Expanded endpoint security monitoring.
- Integration with enterprise security platforms.
- Advanced organizational security analytics.

---

##  Development Team

- Laiba Waseem (22I-1566)
- Muhammad Hassan (22I-1770)
- Zainab Salih (22I-1557)
 
Developed as a Final Year Project at the National University of Computer and Emerging Sciences (FAST-NUCES), Islamabad.

---
## Presentation
- https://www.figma.com/deck/Vmq1sq5820xhHgDzt6w91m/Final-FYP-Presentation?node-id=1-253

## Code
- https://drive.google.com/file/d/1aafSS4Iv8aTnFHxfoj8EBez7cJEUIC0e/view?usp=sharing

  
<p align="center">
  <b>Oculus : Transforming Cyber Awareness into Cyber Action.</b>
</p>
