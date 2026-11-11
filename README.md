# Mukhveer Kaur – Portfolio

**Live site:** https://kaurmukhveer.github.io/mukhveer-kaur-portfolio/

Source code for my portfolio website. I'm a Computer Science graduate (University of Ottawa, 2026) looking for entry-level roles in software development, QA / test automation and technical systems.

## What's on the site

- 9 projects with filters: Backend, Testing & QA, AI & data, Frontend
- Experience, skills, education and contact details

## Featured projects

| Project | What it shows | Code |
|---|---|---|
| Test-Failure Triage Assistant | Python CLI that matches a failing test log to known issues using embeddings, then asks an LLM for a diagnosis that may cite only the matched notes. Project includes 20 offline pytest tests run in GitHub Actions. | [test-failure-triage-rag](https://github.com/kaurmukhveer/test-failure-triage-rag) |
| RabbitMQ Order-Events System | Producer/consumer with at-least-once delivery, idempotent database writes and a JWT-secured REST API. Project includes 29 automated tests and an integration test against a live RabbitMQ container. | [rabbitmq-order-events](https://github.com/kaurmukhveer/rabbitmq-order-events) |
| Mental Wellbeing Web Application | Honours project (two-person team). I built the backend authentication, session and API layer. | [mental-wellbeing-chatbot-portfolio](https://github.com/kaurmukhveer/mental-wellbeing-chatbot-portfolio) |
| Front-end projects | React projects from my user-interface design course (SEG3125). | [mukhveer-portfolio.vercel.app](https://mukhveer-portfolio.vercel.app/) |

## How this site is built

- A single `index.html` file: HTML, CSS and a small amount of plain JavaScript, with no framework and no build step
- Project filters use `aria-pressed` on the filter buttons and update a status line showing how many projects match
- Links that open a new tab say so for screen-reader users
- Hosted on GitHub Pages and published automatically from the `main` branch

## Contact

[LinkedIn](https://www.linkedin.com/in/mukhveerkaur) · [GitHub](https://github.com/kaurmukhveer)
