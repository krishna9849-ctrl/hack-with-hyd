# Deal Memory

**An AI sales assistant that remembers every deal, so you don't have to.**

Deal Memory reads call transcripts, email threads, and meeting notes, keeps one running record of each B2B deal, and briefs a sales rep before the next conversation.

This repository contains the concept landing page for the idea, including a small working demo.

## The problem

A rep might be juggling many deals at once. Details get lost between calls: who raised which objection, which competitor came up, what was promised, and what is still open. Deal Memory keeps that record so nothing depends on anyone's memory.

## How it works

The assistant has three modes.

| Mode | You give it | You get back |
| --- | --- | --- |
| **Ingest** | A transcript, email thread, or meeting notes | An updated structured deal record (JSON) |
| **Brief** | An upcoming meeting, plus the deal record and any insights from past closed-won deals | A one-page pre-call brief |
| **Q&A** | A question about the deal | An answer taken only from the stored record, with the source interaction |

### Rules the assistant follows

- **No guessing.** Only facts from the supplied transcripts, deal record, or historical context are used. Anything missing is shown as "Not mentioned yet."
- **Everything is attributed.** Objections, sentiment, and concerns are tied to a named person and their buying role: Champion, Economic Buyer, Technical Evaluator, or Blocker.
- **Short and scannable.** Bulleted, tactical output for busy reps.

### Deal record format

Ingest mode produces a record with these fields:

```json
{
  "deal_status_summary": "2-sentence overview of where the deal stands.",
  "stakeholders": [
    { "name": "", "role": "Champion | Economic Buyer | Technical Evaluator | Blocker | Unknown",
      "sentiment": "Positive | Neutral | Skeptical | Negative", "concerns": [""] }
  ],
  "objections": [
    { "category": "Pricing | Security | Implementation | Product Gap | Timing | Authority",
      "issue": "", "status": "Open | Resolved" }
  ],
  "competitors": [{ "name": "", "advantage_or_threat": "" }],
  "pricing_commercials": { "quoted_price": "", "discount_requests": "", "terms": "" },
  "commitments_and_next_steps": [{ "task": "", "owner": "Rep | Prospect", "deadline": "" }]
}
```

## The landing page

`index.html` is a single, self-contained file with no build step. It has:

- **A walkthrough demo.** Three made-up interactions (a discovery call, a pricing call, and a security email). Click through them to see the deal record and the pre-call brief update.
- **A paste-your-own-notes tool.** Paste real notes and Claude builds the deal record. Add more interactions and the record updates.
- **A short list of what the assistant promises.**

All example people, companies, and numbers in the demo are invented.

### Run it locally

Open `index.html` in a browser. The walkthrough demo works anywhere.

### Known limitation

The paste-your-own-notes tool depends on Claude's page runtime, so it only works when the page is opened inside claude.ai. On any other host, such as GitHub Pages, it shows a short message instead and the rest of the page still works.

To make that tool work on your own hosting, you would need a small backend that calls the Anthropic API with your own key. Never put an API key in the page itself.

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and the root folder, then save.
4. After a minute or two, the site is available at the address GitHub shows on that page.

## Project structure

```
.
├── index.html   # the landing page (HTML, CSS, and JavaScript in one file)
└── README.md
```

## Privacy

The paste-your-own-notes tool sends the text you paste to Claude so it can build the record. Don't paste anything you aren't allowed to share. The record is held only in the open page and is not saved anywhere.

## Ideas for next steps

These are ideas, not built features:

- Save deal records between visits
- Connect to a CRM or call-recording tool
- Feed in insights from past closed-won deals for the Brief mode
- Add a working Brief and Q&A mode to the paste tool

## License

Add a license of your choice before sharing this publicly.
