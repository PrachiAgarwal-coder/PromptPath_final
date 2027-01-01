# 🧭 PromptPath

**Tell PromptPath what you want to learn, and an LLM builds your roadmap, teaches each step, quizzes you, and adds a review step when you fall short.**

[Live app](https://promptpath.vercel.app) · [Project report](docs/PromptPath_Project_Report.pdf) · [DevOps report](docs/PromptPath_DevOps_Report.pdf)

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth_+_Firestore-FFCA28?logo=firebase&logoColor=black)
![LLM](https://img.shields.io/badge/LLM-Llama_3.3_70B_on_Groq-F55036)
![Docker](https://img.shields.io/badge/Docker-nginx-2496ED?logo=docker&logoColor=white)

![A PromptPath roadmap with eight milestones and the study tools for the selected one](docs/screenshots/roadmap.png)

## Why it exists

People who teach themselves with AI tools tend to hit two problems. They don't know what to learn next, and they don't know how to ask for it. PromptPath handles the first with a structured roadmap and the second with a prompt optimizer that explains its edits.

## What it does

| Feature | How it works |
| --- | --- |
| **Personal roadmap** | Six onboarding answers (topic, level, hours per day, goal, style, deadline) become an eight-milestone plan, stored per topic in Firestore. |
| **Study material** | Generates notes, an exercise and five tips for a milestone. You can save them as a PDF through the browser's print dialog. |
| **AI tutor** | A chat that knows your topic and current milestone, and sends the conversation so far with each question. |
| **Deep Dive** | Select any phrase in the notes to get a short explanation in the context of your topic. |
| **Flashcards** | Six question-and-answer cards per milestone, with a 3D flip. |
| **Quizzes** | Five multiple-choice questions with an explanation after every answer. |
| **Review steps** | A quiz score below 60% adds a review milestone to your roadmap. |
| **Prompt optimizer** | Rewrites a weak prompt and explains what changed and why. |
| **Dashboard** | Progress by topic, a daily streak, eight badges and quizzes due for review. |
| **Account deletion** | Removes your roadmaps and your sign-in account after two confirmations. |

| Quiz with instant feedback | Prompt optimizer |
| --- | --- |
| ![Quiz question with the correct answer highlighted and explained](docs/screenshots/quiz.png) | ![A short prompt rewritten into a specific one, with the reasons](docs/screenshots/prompt-optimizer.png) |

![Dashboard showing streak, progress and badges](docs/screenshots/dashboard.png)

<sub>Screenshots show the real interface with sample content. Video embeds are hidden in the roadmap image.</sub>

## How it works

```mermaid
flowchart LR
    U([Learner]) --> A[React + TypeScript app]
    A -->|sign in| B[Firebase Auth]
    A <-->|roadmaps, scores, review dates| C[(Firestore)]
    A -->|prompt + learner context| D[Groq API<br/>Llama 3.3 70B]
    D -->|JSON or text| A
```

There is no custom backend. The browser talks to Firebase and Groq directly.

**The learning loop**

```mermaid
flowchart LR
    O[6 questions] --> R[8-milestone roadmap]
    R --> S[Study, chat, flashcards]
    S --> Q{Quiz}
    Q -->|60% or more| N[Milestone complete]
    Q -->|below 60%| G[Review milestone added]
    G --> S
    N --> R
```

**How the LLM is used**

- All seven AI features go through one function, [`callAI`](src/lib/ai.ts), each with its own system prompt.
- Roadmaps, study notes, flashcards, quizzes and optimized prompts are requested as JSON in a fixed shape, then parsed and rendered as interface elements. Chat and Deep Dive return plain text.
- Personalisation comes from **prompt context**: the learner's answers, topic, milestone and chat history are placed in the prompt. Answers come from the model's own knowledge. There is no document retrieval (RAG) yet.

## Run it locally

You need Node.js 20.19+ or 22.12+ and a [Groq API key](https://console.groq.com/keys).

```bash
git clone https://github.com/PrachiAgarwal-coder/PromptPath_final.git
cd PromptPath_final
npm install
echo "VITE_GROQ_API_KEY=your_key_here" > .env
npm run dev
```

Open http://localhost:5173.

To use your own Firebase project, turn on Email/Password sign-in and Firestore, then replace the config in [`src/lib/firebase.ts`](src/lib/firebase.ts). Set Firestore rules so that each user can reach only their own data:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

> Vite puts every `VITE_` variable into the browser bundle. Use a limited development key, and put a server-side proxy in front of Groq before sharing a deployment.

**With Docker**

```bash
docker build --build-arg VITE_GROQ_API_KEY=your_key_here -t promptpath .
docker run -p 8080:80 promptpath
```

Open http://localhost:8080.

## Build and deployment

- **CI:** a [GitHub Actions workflow](.github/workflows/ci.yml) is set up to type-check and build on pushes and pull requests to `main`.
- **Hosting:** Vercel deploys `main`.
- **Container:** a two-stage [Dockerfile](Dockerfile) builds the app and serves it with nginx, with routing set up for a single-page app.

## Project structure

```
src/
  lib/ai.ts            Groq client used by every AI feature
  lib/firebase.ts      Firebase Auth and Firestore setup
  pages/               One file per screen: onboarding, roadmap, quiz, tutor and more
docs/                  Project report, DevOps report, screenshots
.github/workflows/     CI build
Dockerfile, nginx.conf Container build and serving
```

## Author, team and process

**Designed and built by [Prachi Agarwal](https://github.com/PrachiAgarwal-coder).**

PromptPath was submitted as a four-person project for an Agile Software Engineering and DevOps course, planned as six one-week Scrum sprints. Prachi was the Product Owner, responsible for the product vision, 17 functional requirements, backlog and acceptance criteria. Mohammed Suhan Zama was Scrum Master, and Likith M and Manat M were the other team members.

The reports cover the process in full:

- 📘 **[Project report](docs/PromptPath_Project_Report.pdf)** (27 pages): requirements, backlog, sprint plan, system design, UML diagrams and retrospective.
- 📗 **[DevOps report](docs/PromptPath_DevOps_Report.pdf)** (30 pages): user stories, architecture, pipeline design, test plan and traceability matrix.

The reports are coursework documents and describe some work that is not in this repository. Where they differ from the code, this README follows the code.

## Limitations and next steps

**Described in the reports, not in this repository**

- Retrieval-augmented generation
- Offline support and an installable PWA
- Automated tests, and lint or Docker publishing in CI
- Google and GitHub sign-in

**Works today, but simply**

- Reviews use a fixed three-day interval, and milestones you have completed do not come back for review. A full spaced-repetition schedule such as SM-2 is the next step.
- A knowledge gap is detected from the quiz score, not from which answers were wrong.
- Resource links open YouTube and Google searches. The embedded video panels use a YouTube search option that YouTube has retired, so they need replacing.
- Malformed JSON from the model shows an error and is not retried.
- Refreshing the page sends you back to sign-in, and the layout is designed for desktop.

**Known bug**

- The saved quiz score counts a correct final answer twice, so a 2 out of 5 can be saved as a pass.
