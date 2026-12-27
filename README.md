# Survey web app

Authors set answer limits and review submissions. Respondents choose a username and fill in a survey without creating an account.

![Survey interface](screen.png)

## Run locally

Start the [Express server](server/server.js) and [React client](client/src/API.js) in separate terminals from the repository root.

```sh
cd server
npm ci
npm start
```

```sh
cd client
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000). The client forwards API requests to port 3001. Check the server separately at [the survey list](http://localhost:3001/api/surveys).

The server writes to the bundled [SQLite database](server/mydb.db). Use fictional responses in a local copy. Some response endpoints are accessible without signing in.

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/surveys` | List all surveys |
| GET | `/api/questions?id=` | Get questions for a survey |
| GET | `/api/answers?Sid=` | Get answers for a survey |
| GET | `/api/username?id=` | Get users who completed a survey |
| GET | `/api/multipleanswers?id=` | Get options for a closed question |
| GET | `/api/compiled?id=` | Get total completed surveys count |
| POST | `/api/surveys` | Create a new survey |
| POST | `/api/questions` | Add a question to a survey |
| POST | `/api/answers` | Submit an answer |
| POST | `/api/multipleanswers` | Add a closed-question option |
| POST | `/api/comp` | Record a survey completion |
| PUT | `/api/surveys/` | Update survey compilation count |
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
