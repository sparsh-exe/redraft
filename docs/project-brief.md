# ReDraft — Week 1 Project Brief

**App Name:** ReDraft

**Project Area:** Career and Personal Productivity

**One-Line Pitch:** ReDraft helps college students rework their resume for a specific job, with AI suggestions they control and feedback from a real mentor.

**Target User:** Pre-final and final-year college students applying for internships and placements. Most of us have little work experience, struggle to describe our projects well, and rarely get one-on-one feedback before applying.

**Core Features:**
- **Upload and versions:** upload a PDF or Word resume; ReDraft splits it into editable sections and keeps every version.
- **Gap report and skill plan:** paste a job description to see which skills the resume shows, which are missing, and a short plan to learn them.
- **Suggestions you accept or reject:** the AI rewrites weak lines one by one, and accepted changes build an updated resume you can download as a PDF. It never invents numbers; it leaves blanks for you to fill.
- **Mentor review:** a teacher or mentor reviews a student's resume, adds comments, and approves or overrules AI suggestions.

**AI Feature:** The Gemini API handles parsing, gap analysis and rewrite suggestions. I chose it for its reliable structured JSON output and a free tier that covers development.

**Tech Stack:** Next.js + Tailwind CSS, Express.js, PostgreSQL, JWT login with student/mentor/admin roles, Vercel + Render.
