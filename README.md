# QuizUp · AI Self-Assessment Portal

QuizUp turns a topic or a passage into a practice quiz. Choose the education level, language, question format, and length, then answer the generated questions in the browser. Signed-in users can save attempts and review their answers, explanations, and scores from a dashboard.

![QuizUp’s Create New Quiz screen with Text and Topic tabs and controls for a sample passage about the water cycle and settings for a three-question quiz](docs/images/quiz-builder.png)

*A sample passage in the quiz builder. Generated questions appear beside the form after submission.*

[Preview](#preview) · [Run locally](#run-locally) · [How it works](#how-it-works) · [Current scope](#current-scope)

## Preview

| QuizUp home | Create an account |
| --- | --- |
| ![QuizUp landing page with its main navigation and an assessment illustration](docs/images/portal-home.jpg) | ![QuizUp sign-up screen with fields for a new account and education level](docs/images/sign-up.png) |

## What you can do

- **Create a practice quiz.** Paste a reading passage or name a topic. Set the education level, select English or Urdu, and choose how many questions to generate. Multiple choice and true/false are the clearest flows to try first.
- **Answer and review.** Select an answer for each question, then submit the attempt. The app awards 10 points for each answer that exactly matches the generated answer key. Saved attempts show your responses, the expected answers, and explanations.
- **Export the quiz.** Open a PDF of the generated questions from the quiz view.
- **Track attempts.** The learner dashboard shows saved quizzes and aggregate counts and scores. The admin dashboard has a separate analytics view for accounts with the admin role.

## Run locally

You’ll need Node.js with npm, Python, MongoDB, and an OpenAI API key for quiz generation. The Flask dependencies installed successfully with Python 3.12.

```sh
git clone https://github.com/alihamzajamil/AI-Integerated-Self-Assesment-Portal.git
cd AI-Integerated-Self-Assesment-Portal

npm ci
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Create a `.env` file at the repository root. The URI below assumes MongoDB is listening locally. Use separate random values for the two JWT secrets and add your API key.

```dotenv
MONGO_URL=mongodb://127.0.0.1:27017/quizup
JWT_SECRET=replace-with-a-random-access-token-secret
JWT_REFRESH_SECRET=replace-with-a-different-random-secret
OPENAI_API_KEY=replace-with-your-openai-api-key
```

| Setting | Used by | Purpose |
| --- | --- | --- |
| `MONGO_URL` | Next.js | MongoDB connection for accounts and quiz attempts |
| `JWT_SECRET` | Next.js | Signs and checks access tokens |
| `JWT_REFRESH_SECRET` | Next.js | Signs refresh tokens |
| `OPENAI_API_KEY` | Flask | Authenticates quiz generation requests |

With MongoDB running and the Python environment active, start both services.

```sh
npm run dev
```

Open `http://localhost:3000`. Next.js runs on port 3000 and Flask on port 8000. Check the Flask process with `curl http://127.0.0.1:8000/api/status`. For a UI-only preview, run `npm run next-dev` and open `/create` or `/sign-up`.

### Try a quiz

1. Create an account at `/sign-up` and sign in.
2. Open **Create Quiz**, choose **Topic**, and enter “The water cycle.”
3. Select **MCQS**, choose an education level and language, and request a short quiz.
4. Answer the questions and submit. Open the attempt from the quiz dashboard to review the score, answer key, and explanations.

The Flask service currently requests `gpt-3.5-turbo-1106`. Generation requires access to that model. To use another model with JSON output support, update the model setting in [the Flask handler](api/index.py).

## How it works

```mermaid
flowchart LR
    UI["Next.js quiz builder"] -->|"Topic or text and quiz settings"| Flask["Flask · POST /api/create-quiz"]
    Flask -->|"Question generation request"| OpenAI["OpenAI"]
    OpenAI -->|"Questions, answers, and explanations"| Flask
    Flask -->|"Quiz JSON"| UI
    UI -->|"Completed attempt"| Routes["Next.js API routes"]
    Routes <-->|"Accounts and attempts"| Database[(MongoDB)]
    Routes -->|"Saved attempts and analytics"| Dashboard["Learner and admin dashboards"]
```

Next.js 14 serves the React and TypeScript interface and the account and quiz-history routes. In development, the rewrite sends requests without a matching Next.js route, including `/api/create-quiz`, to Flask. The browser renders the returned questions and computes the practice score. Mongoose stores attempts against the learner’s account.

| Path | Responsibility |
| --- | --- |
| [`src/app/`](src/app) | Public pages, authentication screens, dashboards, and route handlers |
| [`src/components/quiz/create/`](src/components/quiz/create) | Quiz input forms, question cards, scoring, and PDF export |
| [`src/models/`](src/models) | Mongoose schemas for users and attempts |
| [`src/store/`](src/store) | Zustand state for user and quiz data |
| [`api/index.py`](api/index.py) | Flask generation handler and health endpoint |

## Current scope

- **Question formats.** Text and Topic are the active tabs. The URL tab is disabled. The quiz-taking screen renders selectable options and has no free-text answer field, so short-answer and fill-in-the-blank quizzes have incomplete answering flows.
- **Practice scoring.** Scoring runs in the browser and relies on the model’s answer key. Review generated questions and explanations before reusing them in teaching.
- **Deployment.** The local development setup runs Next.js and Flask together. A production host needs to route generation requests to the Flask app and supply its own MongoDB and secret configuration.
