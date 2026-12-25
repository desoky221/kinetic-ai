# Kinetic AI: a Running Coach

**Live:** https://kineticai.run

An app for runners. It builds training plans, tracks workouts and asks how ready the runner is each day. Injury-safety rules check a suggestion before the runner sees it. The pictures show a demo runner.

![Landing page](images/landing.png)

<p>
  <img src="images/home.png" width="32%" alt="Home: goal, today's run and readiness">
  <img src="images/training.png" width="32%" alt="Training plan">
  <img src="images/coach.png" width="32%" alt="Coach chat">
</p>

## My role: security
A teammate leads the project and wrote most of it. My part is security review and fixes:

- **Scans and audits:** OWASP ZAP, code scanners, and a review of what somebody can read in the built app. Findings were written down and followed up
- **Access tests:** user B can't read, change or delete user A's data, and a request can't set fields that belong to the server
- **Sign-in:** a password reset ends all sessions, and reset and refresh tokens are stored as hashes
- **Privacy:** the location is removed from uploaded photos (December 2026), and error answers no longer repeat what the user sent
- **Release:** no debug logs in the released app, no public API description, GitHub Actions pinned to exact versions, a weekly check of dependencies
- I also built the first-run tour of the app
- In review: a further set of fixes for sign-in, privacy and correct counting

## Tech stack
Python · FastAPI · React · Expo (React Native) · AWS · pytest · OWASP ZAP · Semgrep · Bandit

> **The source code is private** (client or team project). This page shows what was built and my part in it. I am happy to walk through the design and the decisions in an interview.
