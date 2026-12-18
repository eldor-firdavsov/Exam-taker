<div align="center">

# ☀️ ILMLA Exam

**Run timed written exams online. Students join with a 6-digit PIN, and teachers watch every submission live.**

<a href="https://exam-taker-iota.vercel.app/"><img src="https://img.shields.io/badge/Live_demo-2189E8?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo" /></a>

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
<img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white" alt="TanStack Query" />
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />

<img src="docs/exam-entry.png" alt="Exam entry with a 6-digit PIN" width="100%" />

</div>

## ✨ How it works

**Students** (no account needed)
1. Enter the 6-digit PIN from the teacher
2. Type their name, and the timed exam starts
3. Read the exam materials and upload their answer file before time runs out

**Teachers**
- Create exams and upload the exam materials
- Generate exam links and PINs **that expire** automatically
- **Live monitoring dashboard**: see who is working, who has submitted and who has run out of time
- **Extend time** for a single student during the exam
- **Grade submissions** and filter by status (graded, ungraded, in progress, expired)

The interface is in Uzbek.

## 🧱 Tech stack

| Layer | Tools |
|---|---|
| Frontend | React, Vite, React Router, TanStack Query, Tailwind CSS, Lucide icons |
| Backend | Supabase Postgres with Row Level Security, Auth (teachers), Storage (materials and answers) |
| Server logic | Edge Functions `start-exam`, `submit-exam` and `get-submission`, so the exam timer is enforced on the server, not in the browser |

## 🚀 Run it locally

```bash
git clone https://github.com/eldor-firdavsov/Exam-taker.git
cd Exam-taker
npm install
npm run dev
```

Create a `.env` file with `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`, apply the SQL in `supabase/migrations`, and deploy the functions in `supabase/functions`.
