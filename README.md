# Recent IPO Tracker

Static GitHub Pages website — single self-contained `index.html`, no external dependencies.

## Features

- Recent IPO list with APPLY/Skip, retail subscription, GMP, last day and one-lot amount
- IPO detail: dates, price band, lot, subscription (Retail/QIB/NII/Total), company business, last 3 years revenue + profit, future growth, risk and suggestion
- Last Day Alert (only IPOs whose last day is today, IST)
- My Applications with account holder, payment and share shown separately
- Partner Ledger: partner cards, account holder cards, Money By / Money Given in Accounts
- Add Amount (manual lena-dena) with IPO + account holder, Paid ✓ Round Off
- Settlement: one NET line per partner pair with breakup, Mark Done, history with undo
- Bank settlement entry with profit split by share %

## Local data

Personal data (partners, account holders, applications, manual amounts, settlements)
is saved only in each visitor's own browser via `localStorage`.
Nothing personal is stored in this repo or sent to any server.
Each person sees only their own hisaab; data does not sync between devices.
Use **Export Backup / Import Backup** in Partner Ledger to move data.

## IPO data

IPO snapshot embedded in `index.html`, updated 16 Dec 2026.
GMP and subscription are unofficial and change quickly — verify before applying.
To update, edit the `IPOS` array in `index.html` and push again.

## Publish on GitHub Pages

1. Push `index.html` and this `README.md` to a public GitHub repo.
2. Repo → Settings → Pages → Source: Deploy from a branch → `main` / root.
3. Site goes live at `https://<username>.github.io/<repo>/`.
