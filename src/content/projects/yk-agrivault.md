---
title: YK AgriVault
summary: "An online shop for a poultry seller in Ibadan: customers pick live, cleaned or cut chicken and eggs, choose a delivery window and pay, and the owner gets a daily dispatch sheet."
status: live
stack: [Python, FastAPI, Jinja, SQLite, PostgreSQL, Docker, Paystack]
year: 2026
order: 1
accent: orange
demo: https://yk-agrivault.vercel.app/
---

## What it does

A customer picks a bird (live, killed and cleaned, or cut) or a crate of eggs, chooses a delivery window and pays on delivery, by bank transfer or by card through Paystack. They get an order code and can track the order with it. There are no customer accounts. Questions go through WhatsApp.

The owner runs the shop from an admin area. One screen shows every open order with a single button for its next step. Another updates the day's prices and stock limits. A printable dispatch sheet lists what to prepare and what each rider collects. There are also party deals (a fixed bundle priced as a percentage off the day's prices), discount codes, delivery zones with fees and seasonal banners for Christmas and Eid.

I built it through my studio, Rigel Tech Hub, for one shop in one city, not for scale. The source is in a private repository, so there is no code link here. I can walk through it on a call.

## How it works

FastAPI serves server-rendered Jinja pages, and ordering works without JavaScript. It runs two ways: in Docker behind Caddy on a small VPS with SQLite, or on Vercel with Postgres. The live site is the Vercel one.

Orders move through one stage line: awaiting payment, confirmed, preparing, out for delivery, delivered. A card payment confirms itself when Paystack's webhook arrives. The server checks the webhook signature and that the amount matches the order. For bank transfers the customer taps "I've paid" and gives the sender's name, the owner gets a Telegram alert, checks the bank app and taps "Money received".

## Decisions

- **A customer saying "I've paid" never marks an order paid.** Only a verified Paystack event or the owner can. A dishonest customer can still hold stock by claiming a transfer, so the owner can send the order back with "Not received".
- **Unpaid orders give their stock back.** An unpaid transfer or card order is cancelled after 30 minutes. Before cancelling a card order the server asks Paystack what happened, so a missed webhook can't cancel a real payment. If Paystack can't be reached, the order is left alone.
- **No overselling.** Daily limits are checked under a lock. On Postgres that is an advisory lock, so it holds across Vercel instances.
- **Order pages show little to strangers.** Anyone with an order code sees the first name, the last three digits of the phone and the delivery area. The full details show only in the browser that placed the order or to the owner.
- **No accounts, on purpose.** Guest checkout plus WhatsApp suits how this shop's customers already buy. The cost is that there is no order history or reviews.

## What is tested and what is not done

229 automated tests pass. 96 of them are attacks written as repeatable tests: admin routes refusing anonymous visitors, forged cookies, CSRF, SQL and template injection, forged and replayed Paystack webhooks, hostile file uploads and attempts to set prices from the browser. The repo has a security report (`docs/PENTEST.md`) listing what was found and fixed, and an audit (`docs/AUDIT.md`) covering payment flow, accessibility and Nigerian consumer-protection and data-protection requirements. I am not a lawyer, and the terms and privacy pages are drafts the owner has to confirm.

Not done or not verified:

- The Paystack integration is tested against stand-ins for Paystack, not against its live API.
- The admin is one shared password with no second factor.
- Rate limits stop casual abuse. They would not stop a determined attacker using many addresses.
- Dependencies are not pinned to exact versions.
- Vercel's free tier is for non-commercial use, so a paying shop should move to a plan that allows it.
