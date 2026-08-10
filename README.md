#  AI Interview Prep Agent Crew

A 5-agent AI system that helps candidates prepare for job interviews by analyzing their resume against a target job description, identifying skill gaps, and running a full mock interview session.

##  Overview

This project uses **CrewAI** to orchestrate 5 specialized agents that work sequentially to turn a resume + job description into a personalized interview prep session:

1. **Resume Analyzer Agent** – Extracts skills, experience, projects, and education from the resume
2. **JD Analyzer Agent** – Extracts required skills, responsibilities, and qualifications from the job description
3. **Gap Analyzer Agent** – Compares resume vs JD to identify skill/experience gaps
4. **Question Generator Agent** – Generates tailored interview questions based on the gap analysis
5. **Mock Interviewer Agent** – Conducts a simulated mock interview using the generated questions

##  Tech Stack

- **CrewAI** – multi-agent orchestration (sequential process)
- **Groq (Llama 3.3 70B)** – LLM backend via LiteLLM
- **Streamlit** – interactive web UI
- **pyngrok** – public tunnel for Colab deployment
- **pypdf** – PDF resume upload & text extraction
- **Google Colab Secrets** – secure API key management

##  Features

-  PDF resume upload support
-  Secure API key handling via Colab Secrets (no hardcoded keys)
-  5 specialized agents working in a sequential pipeline
-  Automated skill-gap analysis between resume and job description
-  Tailored interview question generation
-  Interactive mock interview simulation
-  Deployed as a live web app using Streamlit + ngrok

##  Installation

```bash
pip install crewai crewai-tools litellm pypdf nest_asyncio streamlit pyngrok requests
```

##  Setup

1. Add your `GROQ_API_KEY` to Google Colab Secrets
2. Run all notebook cells sequentially
3. Streamlit app launches automatically via ngrok tunnel

##  How It Works
Resume + Job Description
↓
Resume Analyzer → JD Analyzer → Gap Analyzer → Question Generator → Mock Interviewer
↓
Personalized Interview Prep Report + Mock Interview Session
## Author

**Waleed ahmad** — Data Science  student, building agentic AI systems as part of a hands-on learning journey.
