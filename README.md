# Prepwise

Prepwise is a full stack, AI powered interview preparation app. Add a PDF resume, paste the job description, and optionally describe your background. Prepwise generates a personalized report with a role match score, technical and behavioral practice questions, skill gaps, and a day by day preparation plan. You can revisit saved reports and download a role tailored resume as a PDF.

## What you can do

- Create an account and sign in.
- Upload a PDF resume (up to 3 MB) and provide a target job description.
- Generate and save interview preparation reports for your account.
- Review suggested questions, why they may be asked, and how to approach them.
- See skill gaps and a preparation roadmap.
- Generate and download a tailored resume PDF.

## How it works

The React client sends requests to the Express API. The API authenticates users with a JWT stored in a cookie, reads uploaded PDF text, and calls Google Gemini to generate structured interview guidance and tailored resume content. MongoDB stores user accounts and generated reports. Puppeteer renders tailored resume HTML as a PDF.

```text
Frontend (React + Vite)  →  Backend (Express)  →  Google Gemini
                                  ↕
                               MongoDB
                                  ↓
                            Puppeteer PDF
```

## Project structure

```text
.
├── Backend/
│   ├── server.js                 # Starts the API and connects to MongoDB
│   └── src/
│       ├── config/               # Database connection
│       ├── controller/           # Authentication and interview handlers
│       ├── middleware/           # Cookie authentication and PDF upload
│       ├── model/                # MongoDB user, report, and token models
│       ├── routes/               # Express API routes
│       └── services/             # Gemini generation and PDF rendering
└── Frontend/
    └── src/
        ├── Feature/Auth/         # Sign up, login, and auth state
        └── Feature/Interview/    # Report creation, history, and report view
```

## Requirements

- Node.js and npm
- A MongoDB instance (local or hosted)
- A Google Gemini API key with access to the model configured in the backend

## Run locally

1. Clone the repository and open a terminal in the project directory.
2. Configure the backend environment variables as described below.
3. Install and start the backend:

   ```bash
   cd Backend
   npm install
   npm run dev
   ```

   The API listens on `http://localhost:3000`.

4. In another terminal, install and start the frontend:

   ```bash
   cd Frontend
   npm install
   npm run dev
   ```

   Open the Vite URL printed in the terminal (normally `http://localhost:5173`). The backend CORS configuration currently allows this local origin.

## Backend environment

Create `Backend/.env` (this file should not be committed) with:

```dotenv
MONGO_URI=mongodb://127.0.0.1:27017/prepwise
JWT_SECRET=replace-with-a-long-random-secret
GOOGLE_GENAI_API_KEY=your-google-genai-api-key
```

`MONGO_URI` is a MongoDB connection string. `JWT_SECRET` signs the one day login token. `GOOGLE_GENAI_API_KEY` is used for interview report and resume generation. The backend loads this file at startup.

## API overview

Authentication uses an HTTP cookie and the frontend sends credentials with API calls.

| Method | Endpoint | Purpose | Access |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Create an account | Public |
| `POST` | `/api/auth/login` | Sign in | Public |
| `GET` | `/api/auth/logout` | Sign out and blacklist the current token | Public |
| `GET` | `/api/auth/get-me` | Get the signed-in user | Authenticated |
| `POST` | `/api/interview/` | Generate a report (`resume` PDF, `jobDescription`, optional `selfDescription`) | Authenticated |
| `GET` | `/api/interview/` | List the signed-in user's reports | Authenticated |
| `GET` | `/api/interview/report/:interviewId` | Fetch a report | Authenticated |
| `POST` | `/api/interview/resume/pdf/:interviewReportId` | Generate a tailored resume PDF | Authenticated |

## Useful commands

Run these from the corresponding `Backend` or `Frontend` directory:

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server (backend or frontend) |
| `npm run build` | Build the frontend for production |
| `npm run preview` | Preview the production frontend build |
| `npm run lint` | Run the frontend ESLint checks |

## Notes

- Reports and account data are stored in MongoDB. Uploaded resumes are processed from memory; extracted resume text is stored with its report so a tailored resume can be generated later.
- The API accepts PDF uploads up to 3 MB.
- The frontend API URL, backend port, and allowed frontend origin are currently configured in source code for local development (`localhost:3000` and `localhost:5173`). Update those values for a different deployment environment.
- AI generated scores and suggestions are preparation aids. Review generated resume content for accuracy before using it in an application.
