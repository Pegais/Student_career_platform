📌 Overview

SmartStore is a full-stack MERN application designed for education and career teams to manage students, batches, learning progress, projects, resume generation, and internal evaluation workflows.

The platform contains two user roles with separate dashboards:

Students – update personal info, projects, skills, and resume details.

Mentors / Career Team – manage batches, verify student data, evaluate projects, generate resumes, and track overall progress.

This system replaces Excel sheets and manual verification workflows with a single automated dashboard, improving accuracy, speed, and data consistency.

🚀 Core Features
✨ Student Dashboard

Students can:

Update personal, professional, and project details.

Add GitHub link, LinkedIn, achievements, and skills.

View the verification status of their submitted data.

Automatically generate a resume schema used by the system.

✨ Mentor / Career Team Dashboard

Mentors & career team members can:

View all batches and the students associated with each batch.

Verify or edit student-submitted data.

Approve/Reject individual project submissions.

Generate resumes in company’s predefined PDF format.

Download resumes stored in AWS S3.

✨ Automated GitHub Profile Fetching (Node Worker Thread)

A separate Node Worker Thread asynchronously:

Detects GitHub username from student profile.

Calls GitHub API using Puppeteer or REST API.

Scrapes:

Public repos

Languages

Contributions

Recent commits

Stores the extracted GitHub data into MongoDB.

This is triggered:

On student login

OR whenever the student updates their GitHub link

⚡ Runs in background → does NOT slow down login flow.

✨ Resume Generation (Puppeteer + AWS S3)

When a resume is generated:

A Puppeteer worker converts the HTML layout into a PDF file.

File is uploaded to Amazon S3.

Download links are shown to mentors & career team.

Stored PDFs follow naming convention → {username}_resume.pdf.

AWS S3 ensures:

Secure storage

Easy access

No load on backend server

🧱 Tech Stack
Frontend

React.js

React Router

Context API / Redux (optional)

Tailwind / CSS

Backend

Node.js

Express.js

Worker Threads

Puppeteer (for PDF & GitHub scraping)

AWS SDK (S3 Upload)

Database

MongoDB (Atlas or Local)

Mongoose ORM

Authentication

JWT Auth

Role-Based Access Control (RBAC)

student

mentor

career

Cloud

Amazon S3 for file storage

Optional EC2 deployment

🔐 Authentication & Authorization Flow
1️⃣ Login

Student logs in → email + password

JWT generated with role info

Node Worker triggers GitHub scraping asynchronously

2️⃣ Access Control

API routes protected with middleware:

verifyToken

checkRole("mentor")

checkRole("career")

checkRole("student")

No cross-role dashboard access.

🧵 Worker Thread Architecture
login → fetch student → detect GitHub → send username to worker →  
worker fetches GitHub data → stores in DB → login continues normally


Benefits:

No blocking main server thread

Faster response time

GitHub fetch happens silently in background

📄 Resume Generation Flow

Mentor clicks Generate Resume

Backend fetches student verified data

Puppeteer loads resume HTML template

Converts it to PDF

Uploads to S3 bucket

Saves S3 URL in MongoDB

URL displayed on Mentor Dashboard

🗂️ Folder Structure
backend/
├── models/
│   ├── student.model.js
│   ├── batch.model.js
│   └── resume.model.js
├── routes/
│   ├── student.routes.js
│   ├── batch.routes.js
│   └── resume.routes.js
├── controllers/
├── utils/
│   ├── githubWorker.js
│   ├── puppeteerGenerator.js
│   └── extractGithubUsername.js
└── server.js

frontend/
├── src/
│   ├── components/
│   ├── dashboard/
│   ├── pages/
│   ├── context/
│   └── utils/

🧪 API Examples
Login Student

POST /student/login

{
  "email": "student@example.com",
  "password": "123456"
}

Add Student Details

POST /student/update

Generate Resume

POST /resume/generate/:studentId

📦 Environment Variables

Create .env:

MONGO_URI=
JWT_SECRET_KEY=
S3AccessKey=
S3SecretKey=
S3Bucket=
gitToken=
