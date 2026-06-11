# 💬 AI Interview Chatbot

An interactive interview simulator built with **Streamlit** and **OpenAI GPT-4o**. Users enter their personal and professional details, go through a simulated HR interview, and receive AI-generated feedback with a performance score at the end.

---

## Features

- **Personalized setup** — enter your name, experience, skills, target role, level, and company before starting
- **Simulated HR interview** — GPT-4o acts as an HR executive and conducts a contextual interview based on your profile
- **5-round conversation** — the interview spans 5 exchanges to keep sessions focused
- **Automated feedback** — after the interview, get a score out of 10 and detailed written feedback
- **Restart option** — easily reset and start a fresh interview session

---

## Tech Stack

- [Streamlit](https://streamlit.io/) — UI framework
- [OpenAI GPT-4o](https://platform.openai.com/docs/) — LLM powering the interview and feedback
- [streamlit-js-eval](https://pypi.org/project/streamlit-js-eval/) — for page reload on restart

---

## Getting Started

### Prerequisites

- Python 3.8+
- An [OpenAI API key](https://platform.openai.com/api-keys)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dhara6894/interview-chatbot.git
   cd interview-chatbot
   ```

2. Install the dependencies:
   ```bash
   pip install streamlit openai streamlit-js-eval
   ```

3. Add your OpenAI API key to Streamlit secrets. Create a file at `.streamlit/secrets.toml`:
   ```toml
   OPENAI_API_KEY = "your-openai-api-key-here"
   ```

### Running the App

```bash
streamlit run app.py
```

---

## How It Works

**Step 1 — Setup**

Fill in your personal information (name, experience, skills) and select the job details (level, position, company).

**Step 2 — Interview**

Click **Start Interview** and introduce yourself. The AI interviewer will ask relevant questions based on your profile and target role. You have 5 exchanges to make your case.

**Step 3 — Feedback**

Once the interview is complete, click **Get Feedback** to receive an overall score (1–10) and detailed written feedback on your performance.

---


## Project Structure

```
interview-chatbot/
├── app.py                  # Main Streamlit application
├── .streamlit/
│   └── secrets.toml        # API key (not committed to git)
└── README.md
```

---

## Notes

- Make sure `.streamlit/secrets.toml` is added to your `.gitignore` to avoid exposing your API key.
- Each session is stateless — refreshing the page resets the interview.

---

## License

This project is open source and available under the [MIT License](LICENSE).
