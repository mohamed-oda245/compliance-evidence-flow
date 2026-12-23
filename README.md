# Compliance evidence flow

A demo of one compliance chore, end to end: request the evidence for a control, chase it, date it, file it, and show the trail.

**Live:** https://mohamed-oda245.github.io/compliance-evidence-flow/

**The walkthrough:** a 113-second recording, no sound, captions on screen. It plays on the page and downloads as an mp4 (0.9 MB) from the `demo-v1` release.

## What the page shows

One control, the Q4 access review, walked through seven steps from request to filed record. Beside it: what is owed as of the request time, how many chases went out, and the median time to evidence. The evidence log counts its own entries as you go, so the page shows its work rather than a summary of it.

## What is invented

Kestrel Cloud Ltd, its controls, its people (Dana Whitfield, Priya Raman) and every date. The page says so on its face: "Sample data only. Kestrel Cloud Ltd is an invented company, with invented controls and invented people."

## What it does not do

- It sends nothing. No email and no message leaves the page, and there is no mailbox behind it.
- It stores nothing and has no backend. Reload and the log is empty again.
- It is not connected to any compliance tool, GRC platform or ticketing system.
- It is not a product and not delivered work for anyone. It is a demonstration of the shape the flow takes.

## Running it

Open `index.html` in a browser. One file, no build step, no dependencies.

There are no automated tests. The page is one HTML file, and the only check is opening it and walking the seven steps.
