# Sprint 3 presentation and submission guide

Target recording: 12–14 minutes. Use Microsoft Teams screen sharing and recording, then share the resulting SharePoint video with the class Teams group. Check the instructor can open the link. Assign sections to available members based on what they actually reviewed and contributed. Do not claim absent members participated.

## Before recording

- Use the Atlas-backed setup in README. Start backend and frontend and open http://localhost:5173. Keep both terminals running.
- Confirm http://localhost:3000/health returns status ok and db connected.
- Close .env files, password manager, unrelated browser tabs, and notifications before sharing the screen. Show .env.example when explaining configuration; never show actual credentials.
- Keep the project downloaded locally. Confirm the current public IP is allowed in Atlas and the network permits database connections.
- Use admin/admin and user/user only for the application demo. These are not the Atlas database credentials.
- Rehearse the same browser path once before starting the recording.

## Recording sequence

### 0:00–1:00 — Purpose and team

Explain: “Our application is a community-center data platform. It manages clients, services, events, and event attendance. Sprint 3 connects the frontend and backend to a remotely hosted MongoDB Atlas database.” Introduce the participating presenters and accurately describe their work.

### 1:00–3:00 — Architecture and code

Show frontend/src/api/api.js, backend/app.js, backend/routes, and backend/models/models.js. Explain Vue displays forms and lists, Axios sends HTTP requests, Express authenticates and validates them, and Mongoose reads or writes Atlas documents. Responses return as JSON and update Vue state. The browser calls Express; it does not connect directly to MongoDB.

Trace one service creation: frontend serviceform.vue → createService in api.js → POST /services → authentication/editor authorization → services model → Atlas → success response → service list. Open these files beforehand and explain only code the presenter has reviewed.

### 3:00–4:30 — Startup and configuration

Show the README and environment examples. Explain MONGO_URL is kept privately in backend/.env; VITE_ROOT_API tells Vue where Express runs; CORS_ORIGIN permits the localhost frontend origin; JWT_SECRET signs application sessions. Explain Atlas IP access and the need to permit each computer/network running the backend. Show the health response and running terminals. State that the database is remote while frontend and API run locally. Explain db:init creates missing demo data without resetting existing records. Do not run the local demo launcher for this Atlas presentation.

### 4:30–8:00 — Admin workflows

Log in as admin/admin. Show the three lists and pagination. Create one new uniquely named demo service and reopen it after refreshing; update its description. Show Sprint Three Demo in the client list, Sprint 3 Demo Event in the event list, and the linked Sprint 3 Connection Test service. Show the registered demo attendee in event details and the event in client details. Show the dashboard attendance and ZIP charts. If demonstrating another registration, use a clearly synthetic record; do not delete seeded records during the recording.

### 8:00–10:00 — Viewer role

Log out and log in as user/user. Show that lists and dashboards remain readable, creation links are absent, and service update/delete buttons are disabled. Type /clientform, /eventform, or /serviceform in the address bar to demonstrate redirection. Explain frontend restrictions are for usability and the backend independently checks the editor role; point to auth/authMiddleWare.js and the automated viewer-denial test.

### 10:00–12:00 — Integration testing and findings

Explain live testing verified the real browser → API → Atlas path, persistence across refresh, service edits, client/event creation, registration, both accounts, route guards, and rendered charts. Explain all 17 automated tests and production build passed; tests use an isolated local database to avoid changing the Atlas grading database. Discuss the solved startup stall caused by cloud-only dependencies and the localhost versus 127.0.0.1 origin mismatch. Show SPRINT3_VERIFICATION.md and the saved test output or rerun tests if rehearsed. Distinguish completed browser checks from automated coverage.

### 12:00–13:00 — Close

Recap the demonstrated behavior and identify actual remaining limits. Mention AI assistance accurately: assistance was used for implementation/review, setup troubleshooting, and test/documentation preparation; presenters reviewed and verified the parts they explain. Do not claim a public application deployment or completed team reviews that did not happen.

## Submission checklist

- [ ] Confirm the final private backend environment connects successfully and both application logins work.
- [ ] Limit the application database user's role to the necessary cis3339 database access and retest.
- [ ] Verify setup from another permitted computer/network if available; document how the grader obtains IP access.
- [ ] Copy the final source/documentation into the existing Sprint 2 Git checkout, review the diff, commit, and push. Do not initialize a separate unrelated repository for submission.
- [ ] Confirm backend/.env and frontend/.env are excluded from Git and no secrets appear in the diff. Exclude node_modules, .local-db, dist, and temporary files.
- [ ] Confirm the existing GitHub repository contains the updated README and Sprint 3 verification notes.
- [ ] Record the 10–15 minute presentation, verify playback, and grant the class Teams group access to the SharePoint video.
- [ ] Submit the existing GitHub repository link, both actual .env files privately, and the accessible SharePoint video link through Canvas by December 5, 2026 at 11:59 p.m. Confirm Canvas's displayed deadline/timezone before submission.
- [ ] Complete the separate individual peer review when it opens after Sprint 3.

The repository preparation, recording, permission checks, and submission boxes above remain unchecked until actually performed.
