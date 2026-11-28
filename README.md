# Afterlife Auto

AI assistant for buying used cars. Paste a listing, capture photos/video in person, get a 1-10 deal score,
repair costs, parts values, what to look out for, and questions to ask the owner.

## Run it (needs only Python 3, no installs)

1. Get an API key at https://console.anthropic.com (set a low spending limit there).
2. Copy `.env.example` to `.env` and paste your key after `ANTHROPIC_API_KEY=`.
3. Run `python3 server.py` and open http://localhost:8000
   - For your phone on the same Wi-Fi: `python3 server.py --lan`, then open the address it prints.
4. The badge at the top says **AI LIVE** when the key works, or **DEMO MODE** (offline estimates) when it doesn't.

## Files
- `index.html`  the whole app (mobile-friendly)
- `server.py`   backend: keeps the key private, sends listing + photos to Claude, returns structured results
- `SILAS CODE.html`  standalone VIN checker: decodes a VIN with the free NHTSA service and flags when the seller's year/make doesn't match
- `.env.example` template for your key. Copy it to `.env` (ignored by git, so the key never gets uploaded)

## Notes
- Default model is `claude-haiku-5-5` (about 0.2 cents per analysis). Set `ANTHROPIC_MODEL=claude-sonnet-5-5` for deeper analysis.
- `HOURLY_LIMIT` (default 60) caps analyses per hour to protect your bill.
- If the AI call fails during a demo, the app falls back to the offline estimator and says so.
- Market values are AI estimates, not live market data.
