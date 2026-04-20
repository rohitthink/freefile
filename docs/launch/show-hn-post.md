# Show HN Launch Post

Draft for posting at 7–9 AM Pacific (7:30–9:30 PM IST) on launch day.

Per playbook §5.3: highest-quality developer traffic source; realistic outcome
is 50–300 HN points, 30–150 stars. Respond to every comment within 30 minutes
for the first 4 hours.

---

## Title

```
Show HN: FreeFile – Open-source ITR filing for Indian freelancers
```

## Body

```
I'm a freelancer and every year I'd pay ₹1,500–3,000 to ClearTax or a CA
just to file an ITR-4. The software isn't complex — it's just gated behind
a per-filing fee. So I built FreeFile.

FreeFile is a local-first, open-source app (AGPL-3.0) that handles the full
tax workflow: import bank statements from HDFC/SBI/ICICI/Axis/Kotak (PDF,
CSV, XLSX), auto-categorize 20+ income/expense types, compute old vs new
regime comparison, and automate filing on the official incometax.gov.in
portal. All data stays on your device — no cloud, no account required.

Tech: FastAPI + Next.js + SQLite (local). Native desktop via Tauri. Android
and iOS via Capacitor.

The use case is India-specific (ITR-3 and ITR-4/44ADA), but the architecture
— local-first, PDF parsing, browser automation for government portals — might
interest people who've tackled similar integrations elsewhere.

Repo: https://github.com/rohitthink/freefile

Would love feedback on: bank parsers (5 banks so far), the 44ADA presumptive
income calculation, and whether the local-first constraint makes sense for
other countries' tax filing tools.
```

## First comment (post immediately after submission)

HN rewards technical depth in the first comment. Post this from the same
account within 30 seconds of the submission going live.

```
The hardest part was parsing bank statements — each bank's PDF format is
completely different and changes with app updates. I used pdfplumber with
per-bank regex patterns and a CSV/XLSX fallback. HDFC's PDFs have
column-shifted tables that broke every off-the-shelf parser I tried.

The e-filing automation uses Playwright against incometax.gov.in. The portal
has heavy session state and CAPTCHA on login — I handled this by letting you
log in manually in the portal window, and only automating the post-login
form-filling. Your credentials never touch FreeFile at all.

Source is in backend/parsers/ if anyone wants to look at the parsing logic or
add a new bank.
```

## Pre-launch checklist

- [ ] Repo live at https://github.com/rohitthink/freefile with clean README
- [ ] CI green (most recent workflow passing)
- [ ] At least one v1.0.0 release tagged
- [ ] Hero screenshot visible at top of README
- [ ] Verify you are signed into news.ycombinator.com
- [ ] Open a fresh tab ready on https://news.ycombinator.com/submit

## Rules (from playbook §5.3)

- Do NOT ask friends to upvote — HN flagging algorithm is aggressive
- Respond to every comment within 30 minutes for the first 4 hours
- Post title starts with `Show HN:` exactly
- Submit link goes to the GitHub repo (not a landing page)
