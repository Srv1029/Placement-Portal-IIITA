# Campus Training and Placement Cell Portal — IIIT Allahabad

A full-stack MERN (MongoDB, Express, React, Node.js) web application built for the Training and Placement Cell of IIIT Allahabad. The portal connects three types of users — **Students**, **Recruiters**, and **Admins** — and digitizes the end-to-end campus placement process: job postings, applications, and multi-stage recruitment tracking.

## Features

### Student
- Register with academic and personal details (roll number, CGPA, 10th/12th percentage, department, programme) and upload a resume
- Passwordless login via OTP sent to registered email
- Browse verified job openings and filter by eligibility
- Apply to job openings and upload/download resume (CV)
- Track application status across each recruitment stage (aptitude test, online technical test, group discussion, technical interview, HR interview)

### Recruiter
- Register company and recruiter details
- Passwordless login via OTP
- Create job openings with detailed eligibility criteria (branch/programme-wise), compensation breakdown (CTC, base pay, stocks, stock options), and selection process stages
- View and manage applicants for a posted job opening
- Update a candidate's status at each stage of the recruitment process
- Comment on job openings

### Admin
- Verify newly registered recruiters before they can post jobs
- Verify job openings before they go live to students
- View and manage all registered users, recruiters, and applications
- Full administrative access across the platform

## Tech Stack

**Frontend**
- React 18 with React Router v5
- Redux + Redux Thunk for state management
- React Bootstrap / MDBReact for UI components
- Axios for API requests
- `@react-pdf-viewer` for in-browser resume/CV viewing

**Backend**
- Node.js + Express (ES Modules)
- MongoDB with Mongoose ODM
- JWT for session authentication
- OTP-based passwordless authentication (`otp-generator`)
- EmailJS (`@emailjs/nodejs`) for sending OTP emails
- Multer for handling resume (PDF) and image uploads
- bcryptjs, Morgan, dotenv, colors

## Project Structure

```
Placement-Portal-IIITA/
├── backend/
│   ├── config/          # MongoDB connection setup
│   ├── controllers/     # Route handler logic (user, recruiter, jobOpening, application)
│   ├── middleware/      # Auth (JWT/OTP) and error-handling middleware
│   ├── models/          # Mongoose schemas (User, Recruiter, JobOpening, Application)
│   ├── routes/          # Express route definitions
│   ├── utils/           # Token generation, OTP generation, mail sending
│   └── server.js        # Express app entry point
├── frontend/
│   ├── public/
│   └── src/
│       ├── actions/     # Redux action creators
│       ├── reducers/    # Redux reducers
│       ├── components/  # Reusable UI components
│       ├── screens/     # Page-level components (login, dashboards, job forms, etc.)
│       ├── constants/   # Redux action type constants
│       ├── store.js     # Redux store configuration
│       └── App.js       # Root component with routing
├── uploads/              # Uploaded resumes and images (served statically)
├── package.json          # Root/backend dependencies and scripts
└── frontend/package.json # Frontend dependencies and scripts
```

## Data Models

- **User** — student profile (name, email, college email, roll number, phone, resume, CGPA, 10th/12th %, department, programme, `isAdmin` flag, OTP fields, verification status)
- **Recruiter** — company/recruiter profile (name, email, phone numbers, company name, designation, office address, mode of recruitment, OTP fields, admin verification status)
- **JobOpening** — linked to a `Recruiter`; includes eligibility flags per programme (B.Tech IT/ITBI/ECE, M.Tech IT/ECE/DSA/BI, MBA), compensation breakdown for B.Tech and M.Tech, selection process stages, cutoffs (CGPA, 10th/12th %), form deadline, admin verification status, and comments
- **Application** — links a `User` to a `JobOpening`; tracks numeric status codes for each selection stage (aptitude test, online technical test, group discussion, technical interviews, HR interviews)

## Authentication

The portal uses **OTP-based, passwordless authentication** instead of traditional passwords:
1. A user or recruiter registers with their details.
2. An OTP is generated (`otp-generator`) and emailed via EmailJS.
3. The OTP is used to verify email/phone and to log in on subsequent visits.
4. On successful verification, a JWT is issued (`jsonwebtoken`) and used to protect subsequent API routes via `authMiddleware.js`.

Access control is layered through middleware: `protect` (any logged-in user), `admin` (admin-only), `recruiterProtect` (recruiter-only), and `recruiterAndAdmin` (recruiter or admin).

## API Overview

All routes are prefixed with `/api`.

| Resource | Route | Description |
|---|---|---|
| Users | `POST /api/users` | Register a student |
| | `POST /api/users/login` | Login with OTP |
| | `POST /api/users/generateOTPForLogin` | Request a login OTP |
| | `POST /api/users/verify` | Verify OTP |
| | `GET/PUT /api/users/profile` | Get/update own profile |
| | `GET/PUT/DELETE /api/users/:id` | Admin: manage a specific user |
| Recruiters | `POST /api/recruiters` | Register a recruiter |
| | `POST /api/recruiters/login` | Login with OTP |
| | `GET/PUT /api/recruiters/profile` | Get/update own profile |
| | `PUT /api/recruiters/:id` | Admin: verify recruiter |
| Job Openings | `GET/POST /api/jobOpenings` | List / create job openings |
| | `GET /api/jobOpenings/myJobOpenings` | Recruiter: list own postings |
| | `GET/PUT/DELETE /api/jobOpenings/:id` | View/update/delete a posting |
| | `PUT /api/jobOpenings/:id/verify` | Admin: verify a job opening |
| | `POST /api/jobOpenings/:id/comments` | Add a comment |
| Applications | `GET/POST /api/applications` | List (admin) / submit an application |
| | `GET /api/applications/myapplications` | Student: list own applications |
| | `GET/PUT /api/applications/:id` | View/update application status |
| | `GET /api/applications/jobOpening/:id` | Recruiter/Admin: applicants for a job |
| Uploads | `POST /api/upload` | Upload an image |
| | `POST /api/upload/resume` | Upload a resume (PDF) |

## Getting Started

### Prerequisites
- Node.js (v16+ recommended)
- npm
- A MongoDB instance (local or Atlas)
- An EmailJS account (for sending OTP emails)

### Installation

```bash
# Clone the repository
git clone https://github.com/Srv1029/Placement-Portal-IIITA.git
cd Placement-Portal-IIITA

# Install backend dependencies
npm install

# Install frontend dependencies
npm install --prefix frontend
```

### Environment Variables

Create a `.env` file in the project root with the following variables:

```
NODE_ENV=development
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

EMAIL_SERVICE_ID=your_emailjs_service_id
EMAIL_TEMPLATE_ID=your_emailjs_template_id
EMAIL_PUBLIC_KEY=your_emailjs_public_key
EMAIL_PRIVATE_KEY=your_emailjs_private_key
```

> Note: no `.env.example` file is currently checked into the repo, so this list is compiled from the variables actually referenced in `backend/`.

### Running the App

```bash
# Run backend and frontend concurrently (development)
npm run dev

# Run backend only
npm run server

# Run frontend only
npm run client
```

- Backend runs on `http://localhost:5000` by default.
- Frontend (React dev server) runs on `http://localhost:3000` and proxies API requests to the backend.

### Production Build

```bash
npm run render-postbuild   # installs all deps and builds the frontend
npm start                  # serves the built frontend from Express
```

> The root `package.json` also defines `data:import` / `data:destroy` scripts pointing to `backend/seeder`, but no seeder file currently exists in the repo — add one if you need to seed sample data.

## Data Flow Diagrams

## Student Data Flow Diagram
![Student DFD](https://github.com/Nautyy/Placement-Portal/assets/97411353/6609b96b-785d-47a9-b054-7f091b0bb7ce)

## Recruiter Data Flow Diagram
![Recruiter](https://github.com/Nautyy/Placement-Portal/assets/97411353/13d2ec67-fb52-4c13-8afb-b5fb9348bca2)

## Admin Data Flow Diagram
![Admin-data](https://github.com/Nautyy/Placement-Portal/assets/97411353/aa1ca6b7-afc3-4dca-aec1-2148ebff0855)

## License

ISC
