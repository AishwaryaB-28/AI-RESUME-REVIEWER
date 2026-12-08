# AI-RESUME-REVIEWER

An interactive web application built with Streamlit and powered by Groq AI (`openai/gpt-oss-120b`) that analyzes resumes (PDF or TXT) and provides structured, actionable HR feedback tailored to your target job role.

Tech Stack

* Frontend: [Streamlit](https://streamlit.io)
* LLM Inference: [Groq API](https://groq.com) via the `openai` Python SDK
* PDF Parsing: `PyPDF2`
* Environment Management: `python-dotenv` / `uv`

Features

* Multi-Format Upload: Supports both PDF (`.pdf`) and Plain Text (`.txt`) resume files.
* Role-Specific Tailoring: Optionally enter a target job role to get customized recommendations aligned with that position.
* Structured AI Feedback: Evaluates your resume across four key areas:
  1. Content clarity and impact
  2. Skills presentation
  3. Experience descriptions
  4. Specific improvements for your target role
* Fast Inference: Uses Groq's OpenAI-compatible API endpoint for near-instant feedback.
