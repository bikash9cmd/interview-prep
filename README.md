# Cloud AI Interview Prep

**Live site → [bikash9cmd.github.io/interview-prep](https://bikash9cmd.github.io/interview-prep/)**

A self-study web app for junior **Cloud + AI engineering** interviews, covering the three tools every such role assumes: **Linux**, **Git & GitHub** and **Docker**, from basics to intermediate.

## Features

| Tab | What it does |
|---|---|
| **Study plan** | A 14-week plan (about 60–90 minutes a day) with weekly goals and tick-off tasks |
| **Linux / Git & GitHub / Docker** | Each topic has four parts: **concepts** with command examples, a searchable **command cheat sheet**, **interview questions** with model answers, and **hands-on labs** to run on your own machine |
| **Flashcard drill** | Answer in your head, reveal, then mark *Know it* or *Review*. Review cards come back about seven times as often |
| **Mock interview** | Type the answer you'd give out loud. When the app runs as a Claude artifact, Claude scores it out of 10, points out what's missing and asks a follow-up question |
| **Interview tips** | How to structure answers and handle scenario questions |

**80 interview questions** in total (basic, intermediate and scenario-based), for example *"The API on port 8000 doesn't respond. How do you debug it?"*

Progress (completed tasks and flashcard status) is saved in your browser's `localStorage`. When the app runs as a Claude artifact, it also syncs to your account, so progress follows you across devices. The GitHub Pages version needs no account and sends nothing to a server.

## Built with

- Plain **HTML, CSS and vanilla JavaScript**: no framework, no build step and no dependencies
- Content kept separate from code: each topic is a data file (`data-*.js`) rendered by a single `app.js`
- Progressive enhancement: the core study tools work as a static page; AI grading and account sync switch on only when the Claude artifact runtime is present
- Accessible tab navigation (`role="tab"`, `aria-selected`)
- Hosted on **GitHub Pages**

## Run locally

```bash
git clone https://github.com/bikash9cmd/interview-prep.git
cd interview-prep
open index.html            # or: python3 -m http.server 8000
```

## Structure

```text
.
├── index.html            # App shell
├── app.js                # Tabs, rendering, command search, drill, mock interview, progress sync
├── data-plan.js          # 14-week study plan
├── data-linux-1.js       # Linux concepts and commands
├── data-linux-2.js       # Linux questions and labs
├── data-git-1.js         # Git concepts and commands
├── data-git-2.js         # Git questions and labs
├── data-docker-1.js      # Docker concepts and commands
├── data-docker-2.js      # Docker questions and labs
└── .nojekyll
```

## Adding content

Add a question to the matching `data-<topic>-2.js` file using the same object shape as the existing entries. `app.js` picks it up automatically for the topic page, the drill and the mock interview.
