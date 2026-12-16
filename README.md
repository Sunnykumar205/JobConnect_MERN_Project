# JobConnect – Frontend

React.js user interface for JobConnect, a job portal connecting companies and job seekers.

## Tech Stack
React.js, React Router, Context API, Axios, CSS

## Features
**Job seeker:** sign up and log in, search jobs, view details, apply, track application status, update profile.

**Recruiter:** register a company with logo, post jobs, view applicants, accept or reject them.

## Folder Structure
```
frontend/
├── public/
├── src/
│   ├── components/   # reusable components and pages
│   ├── App.jsx       # routes
│   └── main.jsx      # entry point
└── package.json
```

## Setup
The backend must be running first.

```bash
cd frontend
npm install
```

Create a `.env` file in `frontend/`:
```env
VITE_API_URL=http://localhost:8000/api/v1
```

Start the development server:
```bash
npm run dev
```
Open `http://localhost:5173`.

## Build for Production
```bash
npm run build
```

# JobConnect – Backend

REST API for JobConnect, a job portal where recruiters post openings and job seekers apply.

## Tech Stack
Node.js, Express.js, MongoDB (Mongoose), Cloudinary, Multer, JWT, bcrypt

## Features
- Registration and login with two roles: job seeker (`student`) and `recruiter`
- Company registration with logo upload
- Job posting, listing and search
- Job applications with status: pending, accepted, rejected

## Folder Structure
```
backend/
├── controllers/   # business logic
├── middlewares/   # authentication and file upload
├── models/        # Mongoose schemas
├── routes/        # API routes
├── utils/         # database and Cloudinary config
└── index.js       # server entry point
```

## Setup
```bash
cd backend
npm install
```

Create a `.env` file in `backend/`:
```env
PORT=8000
MONGO_URI=your_mongodb_connection_string
SECRET_KEY=your_jwt_secret
CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
CLIENT_URL=http://localhost:5173
```

Start the server:
```bash
npm run dev
```

## API Endpoints
Base URL: `http://localhost:8000/api/v1`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/user/register` | Create an account |
| POST | `/user/login` | Log in |
| GET | `/user/logout` | Log out |
| PUT | `/user/profile` | Update profile |
| POST | `/company` | Register a company |
| GET | `/company` | List your companies |
| PUT | `/company/:id` | Update a company |
| POST | `/job` | Post a job |
| GET | `/job` | List and search jobs |
| GET | `/job/:id` | Job details |
| POST | `/application/apply/:jobId` | Apply for a job |
| GET | `/application/mine` | Your applications |
| GET | `/application/job/:jobId` | Applicants for a job |
| PATCH | `/application/:id/status` | Accept or reject |

Never commit your `.env` file. Add it to `.gitignore`.
