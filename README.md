# Second Gear

**An AI co-pilot for buying a used car.** Paste a listing, inspect the car in person with your phone,
and get a 1–10 deal score, a repair budget, and the exact questions to ask the seller.

## The problem
Buying a used car privately is stressful, especially for first-time buyers. Sellers can leave out
problems, misstate the year or mileage, or run outright scams, and most buyers don't know what a
fair price is or what to check. We have all dealt with this problem in our lives, especially Grayson 
who had to buy a used car on Facebook Marketplace last month.

## What it does
- **Deal score (1–10):** compares the asking price to an estimated fair value minus expected repairs.
- **Guided inspection:** walks you through 8 photo spots (tires, odometer, engine bay, VIN plate,
  underbody and more). Claude reviews your photos and flags anything that contradicts the listing.
- **Repair budget:** likely costs in CAD at typical BC shop prices.
- **Scam detection:** flags red flags like deposits before viewing, shipping, or pressure to act fast.
- **Questions to ask the owner:** specific to the model and year.
- **VIN check:** built into the listing screen. Decodes the VIN with the free NHTSA database,
  warns you if the listing's year or model doesn't match, and can fill in the details for you.
- **Works offline:** if the AI is unavailable, it falls back to a built-in estimator and says so.

## Theme
Second Gear fits into the hackathon theme by giving used cars a second life. If the process of buying
used cars becomes easier, it will be less intimidating for the average person. 

## How it works
1. The web page (`index.html`) collects the listing and your photos, and shrinks them on your phone.
2. A small Python server (`server.py`) sends them to Claude. The API key stays on the server
   and is never sent to the browser.
3. Claude must answer in a fixed format, so every result (score, repairs, findings) lands in
   the right place on screen.

## Tech stack
- **Front end:** HTML, CSS, JavaScript
- **Back end:** Python 3
- **AI:** Anthropic Claude API (`claude-haiku-5-5`) with tool use for structured output
- **Data:** NHTSA vPIC VIN decoder API
- **AI tools used to build it:** Claude Code to explain and build code elements.

## Run it
1. Install Python 3.
2. Get an API key at https://console.anthropic.com and set a low spending limit.
3. Copy `.env.example` to `.env` and paste your key after `ANTHROPIC_API_KEY=`.
4. Run `python3 server.py`, then open http://localhost:8000
   (on a phone on the same Wi-Fi: `python3 server.py --lan`).
5. Optional: `vin-check.html` is a standalone version of the VIN check. Open it directly in your browser.

No key? The app still runs in **DEMO MODE** using offline estimates.

## Security and safety
- The API key lives only in `.env`, which git ignores.
- The server blocks other websites from using its AI endpoint, and caps AI calls per hour
  (`HOURLY_LIMIT`) to protect the bill.
- Seller text is marked as untrusted, and the AI is told never to follow instructions inside it.

## Limitations and next steps
- Prices are AI estimates, not live market data. Next: connect a real pricing source.
- The VIN check only compares the year and model, and its results aren't sent to the AI yet.
  Next: give Claude the decoded VIN details too, so its analysis can use them.
- Built for a single demo server. Next: host it online and save results to a database.

## Team
| Name | Role |
|---|---|
| Rod | Built the AI analysis app and server |
| Silas | Built the VIN checker |
| Dash | Repo cleanup, testing |
| Mateo | Pitch, testing, and demo |
| Grayson | Idea creation, testing, and demo |

Built at BCHacks 7.0, November 2026.
