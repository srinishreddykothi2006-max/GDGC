# JobHub — Job Portal (React + Vite + Tailwind)

## What it implements
- Add / Update / Delete job postings (Recruiter)
- View job details
- Roles: Recruiter / Job Seeker
- Job seeker can apply (applications saved locally)
- Search / Filter / Sort functionality
- Uses dummy jobs API: https://jsonfakery.com/jobs

## Setup
1. `npm install`
2. `npm run dev`
3. Open `http://localhost:5173`

## Notes to reviewer
- Sign in at the header (enter name and choose role).
- Recruiter can post jobs via Dashboard (top-right "Dashboard").
- Job seekers can view job details and apply — applications are stored in `localStorage`.
- Local recruiter-created jobs are persisted in `localStorage`.

## Files & structure
See repository root for file tree. Important logic is in `src/context` and `src/components`.

## How I matched the assignment
- CRUD: implemented (add/update/delete) in `JobsContext` and `Dashboard`.
- View details: `JobDetails` + `/jobs/:id`.
- Roles: `AuthContext` controls UI.
- Apply: `ApplyModal` stores in `localStorage`.
- Search/Filter/Sort: `Home.jsx` with `Sidebar`.

