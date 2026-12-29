# Job Hunt Guide

A simple guide to an AI job-hunt helper called **warm-apply**. It finds jobs that fit you, finds people who can refer you, and prepares your application. **You** review everything and click Submit yourself.

Source project: https://github.com/goodnight000/warm-apply

## What it does, in one picture

```mermaid
flowchart LR
    A[1. Find new jobs] --> B[2. Remove bad matches]
    B --> C[3. Find people who can refer you]
    C --> D[4. Prepare resume, note and form]
    D --> E[5. You review and click Submit]
```

| Step | What happens | Who does it |
|---|---|---|
| 1. Find | Searches LinkedIn, Google Jobs, company job boards, Hacker News | Tool |
| 2. Filter | Removes jobs that need sponsorship you lack, wrong pay, wrong place, agencies, scams | Tool |
| 3. Referrers | Finds people at the company who could refer you, and a recruiter | Tool |
| 4. Prepare | Writes a tailored resume PDF, a referral note and pre-fills the application form | Tool |
| 5. Apply | Copies the note, checks the form, clicks Submit | **You** |

## Before you start

You need:
- A **resume** (a file or text)
- A **Monid account and API key**: sign up at https://monid.ai, create a key at https://app.monid.ai/access/api-keys. New accounts get $1 of free credit.
- **Python 3.9+** and **Node.js** installed
- **Chrome, Chromium or Edge** (used to turn your resume into a PDF)

## Setup (Windows, macOS or Linux)

Run these in a terminal (PowerShell on Windows, Terminal on Mac):

```powershell
git clone https://github.com/goodnight000/warm-apply
npm install -g @monid-ai/cli@latest
monid keys add -k YOUR_KEY -l main
```

Replace `YOUR_KEY` with your Monid key. Never share that key in chat or in a public repo.

Then check it works:

```powershell
monid whoami
```

## Use it

1. **Tell the tool about you.** Create three files in a folder you choose:
   - `profile.md`: your work history and skills, in plain facts
   - `answers.json`: name, email, phone, location, work authorization
   - `config.json`: the job titles, cities and skill list you want
2. **Run a search:**
   ```powershell
   python jobhunt.py run
   ```
3. **Review the results** in your inbox page, then open the job links and send your referral note yourself.

## Safety rules

- The tool **never** clicks Submit or sends an email for you.
- It doesn't use LinkedIn Easy Apply or Indeed Apply, which forbid automation.
- It caps spending: about $1.00 per run and $1.50 per day by default.
- Keep your resume, answers and key **out of any public repo**.

## Tips

- Start with 5 jobs a day. Fewer, better applications work best.
- Check the spend after each run with `python jobhunt.py spend`.
- If a search crashes on Windows with an encoding error, set `PYTHONUTF8=1` before running.

## Files in this guide

| File | Purpose |
|---|---|
| `README.md` | This guide |
| `index.html` | A visual version you can open in a browser |
