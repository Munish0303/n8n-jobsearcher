# 🎯 Werkstudent Job Matcher

An **n8n workflow** that finds German job listings, rates each one against your CV using an LLM, and emails you a ranked Excel report — all from a single hosted web form.

Built for finding **Werkstudent / Data / AI** roles around NRW, but it works for any role, job type, and location.

> **No-code automation.** Import one JSON file into n8n, add a free API key, and you have a working AI-powered job-matching app with a public form.

---

## ✨ Features

- 📝 **Hosted web form** (n8n Form Trigger) — role, job type, locations, radius, CV upload, email
- 🔎 **Real job listings** from the official **Arbeitsagentur** API (free, supports location + radius + job type)
- 📄 **PDF CV parsing** — the uploaded CV is read and summarized by the LLM
- 🤖 **AI match scoring 1–10** — each job rated against the CV, **weighted toward the desired role**
- 🌐 **German → English** — job titles auto-translated for readability
- 📊 **Excel report** generated and **emailed** to the user, best matches first
- 🆓 **100% free stack** — Arbeitsagentur API + Groq LLM free tier

---

## 🔧 How it works

```
User form (role, job type, locations, radius, CV PDF, email)
        │
        ▼
 Extract from File ──►  pull text out of the uploaded PDF
        │
        ▼
 Extract CV info  ───►  Groq LLM summarizes the candidate profile
        │
        ▼
 Search jobs      ───►  Arbeitsagentur API (per city, deduplicated)
        │
        ▼
 Score with Groq  ───►  rate each job 1–10 vs CV (role-weighted) + translate title
        │
        ▼
 Convert to Excel ───►  build the .xlsx report
        │
        ▼
 Send Email       ───►  emailed to the user, ranked best-first
```

**Data source:** [Arbeitsagentur Jobsuche API](https://jobsuche.api.bund.dev/) — official German Federal Employment Agency job board.
**LLM:** [Groq](https://groq.com/) `llama-3.3-70b-versatile` — free, fast, multilingual.

---

## 📁 Repository structure

```
.
├── workflow/
│   └── job-matcher.workflow.json   # the n8n workflow — import this
├── deploy/                         # self-host n8n (Docker + Caddy, auto-HTTPS)
│   ├── docker-compose.yml
│   ├── Caddyfile
│   └── .env.example
├── docs/
│   ├── SETUP.md                    # import & run the workflow
│   └── DEPLOY.md                   # host n8n on a free server
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🚀 Quick start

1. **Install n8n** and open it:
   ```bash
   npm install -g n8n
   n8n
   ```
   → http://localhost:5678
2. **Import** `workflow/job-matcher.workflow.json` (Workflows → ⋮ → Import from File).
3. **Add your Groq key** (free at https://console.groq.com/keys) to both LLM nodes — the
   `Authorization` header value: `Bearer YOUR_GROQ_KEY`.
4. **Add an email credential** (SMTP — e.g. Gmail + [App Password](https://myaccount.google.com/apppasswords)) on the **Send Email** node, and set *From Email*.
5. **Execute** the workflow, open the form URL, submit with a PDF CV. Activate it for a permanent public form link.

📖 Full instructions: **[docs/SETUP.md](docs/SETUP.md)** · Self-hosting guide: **[docs/DEPLOY.md](docs/DEPLOY.md)**

---

## 🔐 Configuration

No secrets are committed. You provide your own:
- **Groq API key** — free at https://console.groq.com/keys
- **Email (SMTP)** — e.g. a Gmail address + App Password

In the workflow these live in the node fields / n8n credentials. The committed JSON ships with
a `REPLACE_WITH_YOUR_GROQ_API_KEY` placeholder.

---

## 📝 Notes

- Results come from the **Arbeitsagentur** API, not StepStone/Xing (those block automated access).
- The workflow caps jobs at **8 per run** and throttles LLM calls (1 / 3s) to stay within Groq's
  free rate limits — adjust in the **Search jobs** (`.slice(0, 8)`) and **Score with Groq** (Batching) nodes.

## 📄 License

MIT — see [LICENSE](LICENSE).
