📌 MeetAction

Turn Meetings into Clear, Actionable Outcomes

🧠 Overview

MeetAction is an AI-powered web application that converts unstructured meeting transcripts into structured, actionable insights such as:

📌 Decisions

✅ Action items (with owner, priority, and deadline)

⚠️ Risks

❓ Open questions

🧾 Meeting summary

🎭 Overall meeting tone

The system is designed to reduce manual effort, improve accountability, and ensure that important outcomes from meetings are never lost.

✨ Key Features

Hybrid AI Architecture
Combines Large Language Models (LLMs) with rule-based extraction for reliability and interpretability.

Scalable Design
Efficiently handles long meeting transcripts using chunking and optimized processing.

Structured Output
Extracts clearly defined decisions, tasks, risks, and questions.

Smart Enhancements

Priority detection for action items

Date normalization (human-readable → standard format)

Speaker inference (fallback to task owner)

Meeting tone detection

Professional Web Interface

Clean, product-style UI using Streamlit

Workspace and About pages

Team information and future scope

🏗️ System Architecture
User
 ↓
Streamlit Web Interface
 ↓
Input Handler
 ↓
Rule-Based Extraction Engine
 ↓
LLM (Used selectively for summarization)
 ↓
Structured Output Display

🛠️ Technologies Used

Python

Streamlit – Web UI

Hugging Face Transformers

Google Flan-T5 – Text-to-text LLM

PyTorch

Regex & Rule-Based NLP

dateparser – Deadline normalization

📂 Project Structure
MeetAction/
│
├── app.py              # Streamlit application (UI + navigation)
├── extractor.py        # Core extraction logic
├── prompts.py          # Prompt configuration
├── requirements.txt    # Project dependencies
├── README.md           # Project documentation

▶️ How to Run the Project
1️⃣ Clone / Download the project

(Unzip if shared as a ZIP file)

2️⃣ Create a virtual environment
python -m venv venv


Activate it:

Windows

venv\Scripts\activate


Mac / Linux

source venv/bin/activate

3️⃣ Install dependencies
pip install -r requirements.txt

4️⃣ Run the application
python -m streamlit run app.py

5️⃣ Open in browser
http://localhost:8501


⚠️ On first run, the AI model will download automatically.
This may take 1–2 minutes.

🧪 Sample Test Input
Rahul: We agreed to launch the beta version next Monday.
Priya will update the dashboard UI by Friday.
Amit: There is a risk of delay due to backend integration.
Neha will test the APIs by tomorrow.
Should we inform the marketing team?

🚀 Future Enhancements

Integration with Zoom, Google Meet, and Microsoft Teams

Email and calendar reminders for action items

User accounts with meeting history

Multilingual transcript support

Real-time extraction during live meetings

👩‍💻 Project Team

Shreeya Sati

Bhavana Suthar

Disha Sakaria

📌 Notes

Virtual environments (venv/) and model cache files are not included and should be created locally.

Only source code and dependency files are required to run the project.

🏁 Conclusion

MeetAction demonstrates how AI can be practically applied to improve productivity by transforming unstructured human conversations into meaningful, structured insights. The project focuses on scalability, reliability, and real-world usability, making it suitable for both academic evaluation and real-world applications.
