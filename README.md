# Advanced JavaScript Quiz App

Interactive JavaScript quiz with difficulty levels, countdown timers, lifelines, answer review and a local leaderboard.

![Language](https://img.shields.io/badge/Project-JavaScript-2563eb) ![Scope](https://img.shields.io/badge/Scope-Academic%20project-64748b)

## Features

- Easy, medium and hard levels.
- countdown timers.
- 50/50, hint and skip lifelines.
- score and answer review.
- local leaderboard and question history..

## Architecture

```mermaid
flowchart TD
    Player --> UI[HTML interface] --> JS[Quiz state and timer] --> Score[Scoring and review] --> Storage[Browser localStorage]
```

`index.html` defines screens; `style.css` styles them; `java.js` contains question data, event handlers, timer and localStorage logic.

## Getting started

Clone the repository and open its root in a terminal. Windows commands below assume Python, Node.js or a GCC C++ compiler is available as appropriate.

```powershell
git clone https://github.com/burzy1/advanced-javascript-quiz-app.git
cd advanced-javascript-quiz-app
python -m http.server 8000
```

Open http://localhost:8000 in your browser.

## Verification

**Source snapshot result:** JavaScript syntax check passed. Browser interaction has not been tested.

To reproduce the relevant check (run from the appropriate source directory):

```text
node --check java.js
```

## Limitations and future improvements

Client-side scores are editable by users; no server authentication or shared leaderboard. Question history resets when the available pool is exhausted.

## Author

[Burhan Ahmad](https://github.com/burzy1) — Software Engineering student.

## License

No new license is granted by this documentation. Check the repository for existing licensing terms before redistribution.

<!-- verified-visuals -->

## Application Preview

![Advanced Quiz Application Preview](docs/quiz-preview-v2.png)

Updated application welcome screen captured locally, featuring an improved responsive layout, modern styling and enhanced readability.

<!-- project-insights:begin -->
## Project Insights

![Repository analytics: language distribution and weekly commits](docs/project-insights/dashboard.svg)

Statistics are refreshed weekly using GitHub repository data and default-branch commit history. Language percentages are based on GitHub-reported bytes; activity includes documentation changes and excludes automated analytics refresh commits. These are activity metrics, not code coverage or production-readiness scores.

[View repository activity](https://github.com/burzy1/advanced-javascript-quiz-app/graphs/commit-activity) | [Refresh workflow](https://github.com/burzy1/advanced-javascript-quiz-app/actions/workflows/project-insights.yml)
<!-- project-insights:end -->

<!-- engineering-quality:begin -->
## Engineering Quality

[![Engineering Quality](https://github.com/burzy1/advanced-javascript-quiz-app/actions/workflows/engineering-quality.yml/badge.svg?branch=main)](https://github.com/burzy1/advanced-javascript-quiz-app/actions/workflows/engineering-quality.yml)

JavaScript syntax validation only. Browser interaction, external QR service and end-to-end functionality are not verified. See [quality checks and limitations](docs/QUALITY.md). A green badge indicates the required CI checks passed, not production readiness.
<!-- engineering-quality:end -->
