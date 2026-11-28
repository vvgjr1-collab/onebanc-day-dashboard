# OneBanc day dashboard

A OneBanc home screen that changes through the day: a daily spending allowance, timely nudges, and a savings league with colleagues.

**Designed and built by Varun Gomatam** ([@vvgjr1-collab](https://github.com/vvgjr1-collab)).

**Live prototype:** https://vvgjr1-collab.github.io/onebanc-day-dashboard/

Design concept made for a OneBanc internship assignment. It is not an official OneBanc product. Riya, her colleagues and every amount are made up.

## Try it

Open the link on a laptop or a phone. Pick a time of day, then use the screen like an app.

| Time | Link | What to try |
|---|---|---|
| 9:00 AM | [`#morning`](https://vvgjr1-collab.github.io/onebanc-day-dashboard/#morning) | Top up the metro card, pay for chai |
| 2:00 PM | [`#afternoon`](https://vvgjr1-collab.github.io/onebanc-day-dashboard/#afternoon) | Split the team lunch, set an evening cap |
| 5:00 PM | [`#evening`](https://vvgjr1-collab.github.io/onebanc-day-dashboard/#evening) | Drag the keep/save slider, close the day, check the league |
| 10:30 PM | [`#night`](https://vvgjr1-collab.github.io/onebanc-day-dashboard/#night) | Save the last ₹60, turn on quiet hours |

Goals, Profile and League are in the tab bar at any time. The QR button at the top shows your own UPI QR code. Keys 1–4 switch the time of day on a laptop.

## The idea

Most people open a banking app only to pay. This home screen is built around one number that is different every time you look: **safe to spend today**. It comes from the balance, bills due before payday, a small cushion and the days left until salary, which OneBanc already knows because it runs payroll.

- **9 AM, plan:** the allowance is full; the screen shows what to sort before leaving home.
- **2 PM, react:** a split lunch counts only your share; settling it takes one tap.
- **5 PM, close:** choose what to keep for tonight and save the rest to a goal.
- **10:30 PM, wind down:** the app turns dark, recaps the day and saves what is left at midnight.

Saving earns XP in a weekly league with colleagues, ranked by the share of allowance saved, never by rupee amount, and visible only to people you invite.

## Design

- Plus Jakarta Sans for everything; Geist Mono only for IDs, account numbers and clock times.
- Flat white surfaces with hairline borders. No gradients, no drop shadows.
- One accent per time of day; OneBanc green only for actions.
- The night state uses the same components with dark tokens.

All tokens live at the top of [`styles.css`](styles.css).

## Run locally

```
node serve.mjs
```

Then open http://127.0.0.1:5317/. No build step and no dependencies.

## Credit and copyright

© 2026 Varun Gomatam. All rights reserved.

The concept, design, copy, screens and code in this repository are my original work, made for a OneBanc internship application. You may view them and the live prototype to evaluate the work. Copying, reusing, modifying or redistributing any part of it requires my written permission. See [LICENSE](LICENSE).

"OneBanc" and its logo belong to their owner and appear only to present the concept.
