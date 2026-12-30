[README.md](https://github.com/user-attachments/files/36996710/README.md)
# BuzzCraft Outreach

Case study PS-3: from prospect to personalised draft.

BuzzCraft is a made-up social media campaign platform. A sales rep types a brand name, and the app drafts a pitch from that brand’s recent news. A person reviews every draft. Nothing is sent.

## How it works

1. Gather signals about the brand (launches, job posts, news).
2. Drop anything older than 90 days.
3. Stop if these signals already have a draft awaiting review or approved.
4. AI picks the hook, suggests a campaign and writes the message.
5. The rep edits, approves or rejects it on the dashboard.

Freshness and repeat checks are fixed rules. The AI (Google Gemini) judges sensitivity and writes the draft.

## Try it

| Type | What happens |
|---|---|
| Sipwell | Draft awaiting review |
| Threadly | Needs research: nothing recent |
| GlowNest | Held: product recall |
| Nova | Asks which of two brands you mean |
| Sipwell again | Nothing new |

## Assumptions and limits

- All brands, people and signals are invented test data in `brands.json`.
- The app does not search the web yet.
- Run history is temporary and can reset when the app restarts.
- The AI can add details the signals don’t support, so check each draft.

## Next steps

Live research with source links, permanent history, and sending after approval.

## Built with

Python, Streamlit and Gemini. The code was written with Claude, an AI assistant.

## Run it yourself

1. `pip install -r requirements.txt`
2. Put `GEMINI_API_KEY = "your-key"` in `.streamlit/secrets.toml`. You can also set `MODEL`.
3. `streamlit run app.py`

Never upload your key to GitHub.
