# CardTrack

A small personal app for tracking UAE credit cards and monthly expenses in AED. It runs in Safari and installs to the iPhone Home Screen.

## Install on iPhone
1. Open the GitHub Pages link in **Safari**.
2. Tap **Share** → **Add to Home Screen**.
3. Open CardTrack from the Home Screen.

All data is stored only on the phone. Use **More → Export backup** now and then.

## Features added Dec 2026
- **Backup & restore**: More → Export backup (share sheet / Files). Restoring shows what's in the file and asks before replacing. Overview reminds you if there's been no backup for 14 days.
- **Due soon** on Overview: next 3 unpaid card and bill payments, coloured red (≤3 days), amber (≤7) or green.
- **Quick add** (+ on Overview / Expenses): amount, your usual categories, last-used card already picked.
- **Charts**: donut by category plus this month vs last month bars on Expenses.
- **Card usage warnings**: cards over 70% of their limit are highlighted with the amount to pay to get under 30%.
- **Debt payoff plan** (estimate): which card to pay extra on first and a debt-free month. Add interest rates (% per month) on each card for a more accurate plan.
- **Reminders**: iPhone web apps can't show notifications while closed without a server, so CardTrack uses Calendar alerts (More → Add all due dates to Calendar) plus an in-app banner for anything due within 3 days.
- **App lock**: 4-digit PIN, plus Face ID through a passkey saved on the phone. It keeps people out of the app; it does not encrypt the data.
