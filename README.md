# Survey Management Web Application

A full-stack web application for creating, managing, and completing surveys. Administrators can design surveys with open and closed questions, while users can browse and submit responses anonymously.

## Tech Stack

- **Frontend:** React, React Router, React Bootstrap
- **Backend:** Node.js, Express
- **Database:** SQLite
- **Auth:** Passport.js (session-based)

## Features

- **Admin panel** — create surveys with open-ended and multiple-choice questions, view all responses per survey
- **Public access** — browse available surveys, submit responses with a username
- **Authentication** — session-based login for admin users
- **REST API** — full CRUD operations for surveys, questions, and answers

## Screenshot

<img src="screen.png" width="700"/>

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/surveys` | List all surveys |
| GET | `/api/questions/?surveyID=` | Get questions for a survey |
| GET | `/api/answers/?surveyID=` | Get answers for a survey |
| GET | `/api/username/?surveyID=` | Get users who completed a survey |
| GET | `/api/multipleanswers/?questionID=` | Get options for a closed question |
| GET | `/api/compiled` | Get total completed surveys count |
| POST | `/api/surveys` | Create a new survey |
| POST | `/api/questions` | Add a question to a survey |
| POST | `/api/answers` | Submit an answer |
| POST | `/api/multipleanswers` | Add a closed-question option |
| POST | `/api/comp` | Record a survey completion |
| PUT | `/api/surveys/:id` | Update survey compilation count |
| POST | `/api/sessions` | Login |
| GET | `/api/sessions/current` | Get current user session |
| DELETE | `/api/sessions/current` | Logout |

## Database Schema

| Table | Columns |
|-------|---------|
| `admins` | id, username, password |
| `surveys` | id, title, adminID, compilazioni |
| `questions` | id, text, surveyID, min, max, maxrisposte, ordine |
| `answers` | id, username, text, questionID, surveyID |
| `multipleAnswers` | answerText, questionID |
| `compiled` | id, username, surveyID |

## Main Components

| Component | File | Role |
|-----------|------|------|
| `Main` | MyMain.js | App layout and routing logic |
| `MyNavbar` | MyNavbar.js | Navigation bar with login |
| `MySidebar` | MySidebar.js | Survey list sidebar |
| `CompileForm` | SurveyForms.js | Survey compilation form (public) |
| `VisualizeForm` | SurveyForms.js | Response viewer (admin) |
| `AddSurvey` | SurveyForms.js | Survey creation form (admin) |
| `LoginForm` | MyForms.js | Admin login form |

## Project Structure

```
Web-application-exam/
├── client/          # React frontend
├── server/          # Express backend + SQLite
├── screen.png       # Application screenshot
└── README.md
```
