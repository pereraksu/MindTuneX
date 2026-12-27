
<div align="center">

<img src="./MindTunex_Banner.jpeg" alt="MindTuneX Project Banner" width="100%" />

<br/>

![Project](https://img.shields.io/badge/Project-Final_Year_Project-0369A1?style=for-the-badge)
![AI](https://img.shields.io/badge/Artificial_Intelligence-NLP-0891B2?style=for-the-badge)
![Development](https://img.shields.io/badge/Development-Full_Stack-172554?style=for-the-badge)

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Understanding emotions through artificial intelligence and thoughtful software engineering.**

[Overview](#project-overview) •
[Features](#key-features) •
[AI & ML](#ai--machine-learning) •
[Architecture](#system-architecture) •
[Installation](#installation--setup)

</div>

---

## Project Overview

**MindTuneX** is an AI-powered emotional wellness and mood intelligence platform developed using the MERN stack and Natural Language Processing (NLP).

The platform combines intelligent journal analysis, emotion classification, interactive mood analytics, personalized wellness recommendations, and administrative risk monitoring within a unified full-stack application.

MindTuneX was developed as a final-year Computer Science project, exploring the integration of artificial intelligence and modern software engineering to support emotional awareness and mental wellness.

### Project Objectives

- Identify emotional states through AI-powered journal analysis.
- Provide meaningful insights into emotional patterns.
- Deliver personalized wellness recommendations.
- Support emotional risk identification and administrative monitoring.
- Integrate machine learning services with a modern full-stack web application.

---

## Key Features

<table>
<tr>
<td width="50%" valign="top">

### User Features

- Secure authentication and authorization
- Daily AI-powered journal system
- NLP-based emotion detection
- Interactive mood analytics dashboard
- Mood history tracking
- Weekly emotional insights
- Personalized emotional support
- AI-generated recommendations
- Music and audio therapy suggestions
- Downloadable PDF wellness reports
- AI chatbot support
- Dark and light theme
- Responsive user interface

</td>
<td width="50%" valign="top">

### Admin Features

- Administrative dashboard
- Platform user management
- High-risk emotion detection
- Risk alert monitoring
- System analytics and reports
- User wellness monitoring
- Executive PDF report export
- Role-based access control

</td>
</tr>
</table>

---

## AI & Machine Learning

MindTuneX integrates a DistilBERT-based Natural Language Processing service to analyze journal entries and classify emotional states.

### Supported Emotions

| | | | |
| :---: | :---: | :---: | :---: |
| Joy | Calm | Stress | Anxiety |
| Sadness | Anger | Fatigue | Love |
| Fear | Disgust | Surprise | Neutral |

### AI Technologies

- DistilBERT
- Hugging Face Transformers
- PyTorch
- Natural Language Processing
- Multi-class emotion classification
- Sentiment analysis
- Explainable AI concepts
- FastAPI-based model integration

### Emotion Analysis Workflow

```mermaid
flowchart TD
    A[User Journal Entry] --> B[Backend API]
    B --> C[FastAPI AI Service]
    C --> D[Text Processing]
    D --> E[DistilBERT Model]
    E --> F[Emotion Classification]
    F --> G[Emotional Insights]
    G --> H[Wellness Recommendations]
    G --> I[Mood Analytics]
    G --> J[Risk Monitoring]
```

---

## System Architecture

The platform follows a modular architecture that separates the frontend, backend, database, and artificial intelligence service.

```mermaid
flowchart TD
    U[User / Administrator] --> F[React Frontend]
    F <-->|REST API| B[Node.js and Express Backend]
    B <-->|Data Storage| D[(MongoDB)]
    B <-->|AI Inference| A[FastAPI AI Service]
    A --> M[DistilBERT Emotion Model]

    style F fill:#0D2137,stroke:#38BDF8,color:#FFFFFF
    style B fill:#0D2137,stroke:#38BDF8,color:#FFFFFF
    style A fill:#0D2137,stroke:#38BDF8,color:#FFFFFF
    style D fill:#0D2137,stroke:#38BDF8,color:#FFFFFF
    style M fill:#0D2137,stroke:#38BDF8,color:#FFFFFF
```

| Component | Responsibility |
| --- | --- |
| Frontend | User interface, dashboards and visualization |
| Backend | Authentication, business logic and REST APIs |
| Database | User records, journal entries and wellness data |
| AI Service | NLP inference and emotion classification |

---

## Technology Stack

<table>
<tr>
<td width="50%" valign="top">

### Frontend

<img src="https://skillicons.dev/icons?i=react,js,html,css,tailwind&theme=dark" />

- React.js
- Tailwind CSS
- React Router DOM
- Recharts
- jsPDF
- html-to-image

### Backend

<img src="https://skillicons.dev/icons?i=nodejs,express,mongodb&theme=dark" />

- Node.js
- Express.js
- MongoDB
- REST APIs
- JWT Authentication

</td>
<td width="50%" valign="top">

### Artificial Intelligence

<img src="https://skillicons.dev/icons?i=python,pytorch,fastapi&theme=dark" />

- Python
- PyTorch
- DistilBERT
- Hugging Face Transformers
- FastAPI

### Development Tools

<img src="https://skillicons.dev/icons?i=git,github,vscode,postman&theme=dark" />

- Git
- GitHub
- Visual Studio Code
- Postman

</td>
</tr>
</table>

---

## Core Functionalities

### Intelligent Journal Analysis

Users can submit daily journal entries, which are analyzed using natural language processing to identify emotional states and generate meaningful emotional insights.

### Mood Analytics

Interactive dashboards visualize emotional trends, mood distributions, historical patterns, and weekly wellness insights.

### Personalized Wellness Support

Based on detected emotions, the platform provides:

- Personalized wellness recommendations
- Emotional support suggestions
- Music and audio recommendations
- Supportive guidance

### Emotional Risk Monitoring

The platform identifies potentially high-risk emotional entries and supports administrative review through risk monitoring and alerts.

### PDF Reporting

MindTuneX supports downloadable reports for:

- User mood analysis
- Emotional wellness analytics
- Administrative system reports

---

## UI/UX Design

The application focuses on an accessible, responsive, and visually engaging user experience.

- Modern glassmorphism-inspired interface
- Dark and light theme support
- Responsive layouts
- Interactive data visualizations
- Smooth interface animations
- Emotion-based color system
- User-friendly dashboard navigation

---

## Project Structure

```text
MindTuneX/
│
├── client/          # React frontend application
├── server/          # Node.js and Express backend
├── ai-service/      # Python NLP and AI service
│
├── .gitignore
├── mindtunex-banner.webp
└── README.md
```

---

## Installation & Setup

### Prerequisites

Ensure the following tools are installed:

- Node.js and npm
- Python and pip
- Git
- MongoDB or MongoDB Atlas

### 1. Clone the Repository

```bash
git clone https://github.com/pereraksu/MindTuneX.git
cd MindTuneX
```

### 2. Install Frontend Dependencies

```bash
cd client
npm install
cd ..
```

### 3. Install Backend Dependencies

```bash
cd server
npm install
cd ..
```

### 4. Install AI Service Dependencies

```bash
cd ai-service
pip install -r requirements.txt
cd ..
```

---

## Environment Configuration

Create a `.env` file inside the `server` directory.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
AI_SERVICE_URL=http://localhost:8000
```

Replace the placeholder values with your own environment configuration.

**Important:** Never commit actual credentials, API keys, database connection strings, or authentication secrets to a public repository.

---

## Running the Application

Open three separate terminals from the project root directory.

### Terminal 1 — Frontend

```bash
cd client
npm run dev
```

### Terminal 2 — Backend

```bash
cd server
npm run server
```

### Terminal 3 — AI Service

```bash
cd ai-service
python -m uvicorn app.main:app --reload --port 8000
```

---

## Security & Privacy

MindTuneX incorporates authentication and access control mechanisms, including:

- JWT-based authentication
- Protected application routes
- Administrative authorization
- Role-based access control
- Environment-based configuration

### Responsible AI

MindTuneX is an academic emotional wellness support platform.

AI-generated emotional insights and wellness recommendations are intended to support emotional awareness and are not a substitute for professional mental health advice, clinical diagnosis, or emergency support.

---

## Future Enhancements

- Real-time emotion monitoring
- Voice-based emotion analysis
- Therapist integration
- Advanced AI conversational companion
- Multilingual support
- Mobile application
- Improved model evaluation and explainability

---

## Developer

<div align="center">

### Sasini Uththara Perera

**BSc (Hons) Computer Science**

University of Plymouth, United Kingdom

NSBM Green University, Sri Lanka

Software Engineering • Full-Stack Development • Artificial Intelligence

<a href="https://linkedin.com/in/sasini-uththara-b06508277">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<a href="https://github.com/pereraksu">
<img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>
<a href="mailto:sasiniuththara341@gmail.com">
<img src="https://img.shields.io/badge/Email-Contact-0891B2?style=for-the-badge&logo=gmail&logoColor=white" />
</a>

<br/>

*Building with purpose. Learning with curiosity.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:081222,100:0369A1&height=100&section=footer" width="100%" alt="" />

</div>
