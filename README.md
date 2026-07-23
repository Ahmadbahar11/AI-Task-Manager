# AI Task Manager

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![AI Powered](https://img.shields.io/badge/AI-Powered-8A2BE2?style=flat-square)
![Project Type](https://img.shields.io/badge/Project-Client%20Work-2ea44f?style=flat-square)

A task management app built for a client whose team wanted less time spent on routine task admin. Users add, edit, complete, and delete tasks as usual, but an AI API takes care of the tedious parts — suggesting a priority level and writing a short description from just a task title.

## Overview

Most of the time spent "managing tasks" isn't the work itself, it's the busywork: deciding priority, writing a one-line description, keeping the list tidy. This app lets a user type a short task title and have the AI fill in the rest — priority and description — so the list stays useful without extra typing.

## Key Features

- **Full task lifecycle** — add, edit, mark complete, and delete tasks
- **AI priority suggestions** — the AI API estimates urgency/importance from the task title and any notes
- **AI-generated descriptions** — short, usable descriptions generated automatically from minimal input
- **Status filtering** — view all, active, or completed tasks
- **Responsive layout** — works well on both desktop and mobile

## How It Works

```mermaid
flowchart LR
    A[User enters task title] --> B[Task Form]
    B -->|request| C[AI API]
    C -->|priority + description| B
    B --> D[Task List]
```

## Tech Stack

| Layer            | Technology                              |
|-------------------|------------------------------------------|
| Frontend          | React.js, JavaScript (ES6+), HTML5, CSS3 |
| API Communication | Axios                                     |
| AI Integration    | Third-party AI API                        |

## Impact

- Cut manual task-entry effort by an estimated **25%** by auto-filling priority and description from a short title
- Kept the task list consistently detailed without relying on users to write full descriptions themselves

## About This Project

This was built as a client project. The codebase shown here is a portfolio reference — implementation details are described above rather than the full source, since the delivered product belongs to the client.

## Author

**Ahmad Bahar**
Software Engineer | Full Stack Developer
[Portfolio](https://ahmadd-portfolio.netlify.app) · [LinkedIn](https://linkedin.com/in/ahmad-bahar-b3962324a) · [GitHub](https://github.com/Ahmadbahar11)
