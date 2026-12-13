# Tutta’s IT Support Journey

A responsive, Arabic RTL, offline-first 30-day introductory IT Support learning platform built with HTML, CSS and vanilla JavaScript.

## Run locally

1. Extract the ZIP file.
2. Open `index.html` in Chrome, Safari, Firefox or Edge.
3. Complete the welcome screen and daily check-in.

No build step, account, API key, paid service or package installation is required. For a local web server (optional), open a terminal in this folder and run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to Netlify

### Drag and drop
1. Open Netlify and sign in.
2. Choose **Add new site → Deploy manually** (or the manual deploy drop zone).
3. Drag the extracted `tuttas-it-support-journey` folder into the drop zone.
4. Netlify will publish the static site. No build command or publish directory is needed; the root folder is the publish directory.

### Git-based deploy
1. Push the project folder to a GitHub repository.
2. In Netlify choose **Add new site → Import an existing project**.
3. Select the repository.
4. Leave the build command empty and set the publish directory to `.`.
5. Deploy.

## Features

- Welcome onboarding and daily concentration/time/mood/preference check-in.
- Dashboard with progress, completed days, focused hours, streaks, weekly progress and 30-day calendar.
- 30 independent lesson pages with Arabic explanations, English technical vocabulary, objectives, written resources, topic-specific video-search links, practical activities and questions.
- Low Energy, Normal and High Focus modes. Unfinished work remains saved when changing modes. Daily check-in preferences now influence the recommended lesson, practice, review or challenge.
- Quiz answer journal with hints and learner self-assessment. A day cannot be completed using incorrect answers; incorrect/self-flagged answers appear in the revision centre.
- Study/break timer with configurable durations, pause/resume/reset/skip/end controls, elapsed-time accounting, separate study/break totals, daily and rolling 7-day focus summaries, and recovery after refresh.
- “I’m Losing Focus” support flow.
- Six troubleshooting simulations with branching choices, consequences and attempt tracking.
- Notes by day, personal technical vocabulary, career skills checklist, CV summary, interview practice and job application tracker.
- Progress reports with strongest/weakest topics, daily and rolling 7-day study time, weekly course progress, badges, streaks and a learning-completion certificate after all 30 days are completed.
- JSON export/import and confirmed progress reset.
- LocalStorage persistence with safer state restoration and JSON import validation. No account or backend required.

## Important learning and privacy notes

- Your learning data is stored in the browser on this device. Clearing browser data or changing devices can remove it; export a JSON backup regularly.
- The question system intentionally uses learner self-assessment rather than pretending to have AI-powered semantic grading. Mark a written answer as understood or needing review; hints are available. Objective questions are checked automatically. This avoids falsely claiming that an automated grader can reliably judge free-text Arabic/English answers without a model or answer rubric.
- Video links open YouTube search results for the exact topic rather than hard-coding a potentially removed video. These are topic-specific search links, not individually verified video selections. Choose a suitable free video and check its language, quality and duration before watching.
- Some official support pages are broad help centres; use their search function for the named Windows feature if the page changes.
- This is an introductory learning programme, not a professional certification, accredited qualification, guarantee of job readiness or employment.
- The certificate is a personal learning-completion certificate only.
- The app is static. It cannot send push notifications, synchronize across devices, access your computer's hardware, or automatically inspect real Windows logs. Practical hardware/network actions are guided exercises and simulations.

## Project structure

```text
index.html       Application shell and navigation
style.css        Responsive RTL interface and visual design
curriculum.js    Full 30-day lesson curriculum and resources
app.js           Application state, navigation, timer, quizzes and tools
README.md        Setup, deployment and limitations
netlify.toml     Static-site deployment configuration
```
