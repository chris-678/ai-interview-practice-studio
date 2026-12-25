# AI Interview Practice Studio

A free interview practice tool by [Skillzversity](https://skillzversity.com). Practise real interview questions by voice or typing before the interview, get honest grading, and retry with coaching until the answer lands.

Live tool: https://skillzversity.com/tools/interview-practice/

## What it does

- 31 role tracks with 558 practice questions, found through a search-first picker
- Answer by voice or typing
- Honest grading on a published 100-point rubric
- Coached retries that show exactly what to improve
- Gap-to-lesson links that connect weak areas to Skillzversity courses
- Free and unlimited for Skillzversity students

Practice happens before the interview only. This is preparation, never a live interview copilot.

## How it is built

- WordPress plugin (PHP 8, strict types) with a vanilla JavaScript front end
- Question bank, rubric grading and gap analysis modules under `includes/`
- Guest sessions with daily limits and short-lived result storage; results claimable after sign-in

## Repository layout

- `sv-interview-practice.php` — plugin bootstrap, routes and page rendering
- `includes/` — AI grading, question bank, gap analysis and partner modules
- `assets/` — front-end CSS and JavaScript

Part of the Skillzversity Career Tools suite, alongside the AI Resume Builder and the AI Job Match Tracker.
