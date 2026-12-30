# HomEase — Domestic Help Marketplace App

Interactive app demo by **Nabila Iftikhar** — IT Professional | Data Analyst • Database • Web Developer • App Developer.

HomEase is a mobile app connecting households in Pakistan with skilled domestic workers — Final Year Project, BS Information Technology, Lahore Garrison University. It has three modules — **Client**, **Worker** and **HomEase Agent** — with account creation by email or phone, a bid/request system where the worker accepts or declines based on choice and availability, smart matching, direct communication, formal contracts, user reviews and ratings, secure payments, language accessibility, and a focus on fair wages, dignity and transparency for domestic workers.

**Live demo:** https://nabila-iftikhar.github.io/showcase/homease/

## Services in the Demo

Cooking · House Cleaning · Babysitting · Elder Care · Laundry & Ironing · Full-time House Help · Kitchen Helper · Deep Cleaning — each with a sample worker profile, rating, experience and languages.

## App Screens in the Demo

- **Home** — domestic help services with search and category filter (Cooking / Cleaning / Care / Home Help)
- **Worker Profile** — rating, experience, languages, agent-verified badge and work type (Part-time / Full-time / Live-in)
- **Create Bid** — client posts a bid with schedule, address and offered monthly wage
- **Worker Response** — simulation of the worker accepting or declining the bid
- **My Bids & Contracts** — pending, accepted, declined and completed bids
- **Login & Profile** — email/phone account screen and profile menu

## Tech Stack

Flutter · Dart · Firebase · Android Studio · VS Code · HTML5 · CSS3 · JavaScript · Bootstrap 5 (web demo)

## Firebase Data Design

```
users/{id}: role (client/worker/agent), name, phone, email
workers/{id}: skills, rating, area, availability, languages
bids/{id}: clientId, workerId, service, wage, schedule, status
contracts/{id}: bidId, terms, pay
reviews/{id}: rating, comment
payments/{id}: amount, status
```

## Files in this folder

- `index.html` — complete interactive app demo (single file)
- `README.md` — this file

*Demo with sample data created for portfolio purposes.*
