# Setup — n8n workflow

## Prerequisites
- [n8n](https://n8n.io/) installed (`npm install -g n8n`, then run `n8n`) — opens at http://localhost:5678
- A free **Groq API key**: https://console.groq.com/keys
- An email account for sending (Gmail + [App Password](https://myaccount.google.com/apppasswords) recommended)

## 1. Import the workflow
n8n → **Workflows → ⋮ → Import from File** → select `workflow/job-matcher.workflow.json`.

## 2. Add your Groq key
Open **both** LLM nodes (**Extract CV info** and **Score with Groq**). In each, set the
`Authorization` header value to:
```
Bearer YOUR_GROQ_KEY
```

## 3. Set up email
Open **Send Email** → create an **SMTP** credential. For Gmail:
- Host: `smtp.gmail.com`, Port: `465`, SSL: on
- User: your Gmail, Password: your App Password

Then change **From Email** to your address.

## 4. Test
Click **Execute Workflow** → open the form URL → fill it in (use a real PDF CV) → submit.
Watch the nodes run; the Excel report is emailed to the address entered.

## 5. Go live
Toggle the workflow **Active**. The **On form submission** node shows the **Production URL**
— that's the shareable form link (works as long as your n8n instance is reachable).

To host n8n on an always-on server, see [DEPLOY.md](DEPLOY.md).

## Form fields
| Field | Notes |
|-------|-------|
| Role | Free text, e.g. `Werkstudent Data Scientist`. The match score is weighted toward this. |
| Job type | Maps to Arbeitsagentur `angebotsart`: Job / Internship / Apprenticeship / Self-employment |
| Locations | Comma-separated cities, e.g. `Düsseldorf, Dortmund` |
| Radius | Search radius (km) around each city |
| CV | PDF upload — text is extracted and summarized by the LLM |
| Email | Where the Excel report is sent |

## Notes
- Job count is capped at 8 per run and the scoring node is throttled (1 call / 3s) to stay within Groq's free rate limits. Adjust in the **Search jobs** (`.slice(0, 8)`) and **Score with Groq** (Batching) nodes.
- Jobs come from the German Federal Employment Agency (Arbeitsagentur) API, not StepStone/Xing (those block automated access).
