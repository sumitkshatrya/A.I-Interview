# AI Interview Platform

Full-stack AI interview project with React and Express, API routes for authentication, interviews, career, recruiter and payments, plus an invitation route. The client includes charting and PDF/DOCX-related dependencies.

## Project structure

- `client/` — Client application
- `server/` — Server-side application

## Run locally

Install Node.js and npm. Use the repository's existing lockfiles and configure any required services before starting.


```bash
git clone https://github.com/sumitkshatrya/A.I-Interview.git
cd A.I-Interview
```
### server


```bash
cd server
npm install
npm run dev
```
Run this component in its own terminal from the repository root.

### client


```bash
cd client
npm install
npm run dev
```
Run this component in its own terminal from the repository root.

Available checks: `npm run build`, `npm run lint`, `npm run preview`.

### Configuration

Configure the local backend environment based on the service initialization and configuration modules. Use a development MongoDB database, a unique local signing secret where JWT is used, and sandbox credentials for third-party integrations. Do not copy production credentials into the project or commit local `.env` files.

## Technology

`react` · `react-router-dom` · `vite` · `express` · `mongoose` · `@reduxjs/toolkit` · `tailwindcss` · `jsonwebtoken`

## Verification

Use a test account, verify interview flows and authorization, and use sandbox payment credentials. AI and payment integrations require separately configured services.

The commands above are defined by the repository. Build and runtime results should be checked in the target environment before deployment.

## Maintenance

Keep changes focused, document configuration requirements, and follow the [commit and review conventions](https://github.com/sumitkshatrya/sumitkshatrya/blob/main/CONTRIBUTING.md). Report reproducible bugs through the repository's issue tracker without including credentials or personal data.
