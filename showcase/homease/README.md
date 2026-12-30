# HomEase — Domestic Help Marketplace App

Interactive app demo by **Nabila Iftikhar** — IT Professional | Data Analyst • Database • Web Developer • App Developer.

HomEase is a mobile app connecting households in Pakistan with skilled domestic workers (maids, cooks, babysitters, cleaners and household help) — Final Year Project, BS Information Technology, Lahore Garrison University. It formalises an informal sector with fair wages, dignity, transparency, smart matching, verified workers and secure payments.

**Live demo:** https://nabila-iftikhar.github.io/showcase/homease/

## Roles / Modules

- **Client** — registers by email/phone, saves budget & searches, searches workers, creates job bids, contracts, pays, reviews.
- **Worker** — registers, maintains profile (skills, experience, hourly/monthly rates, availability, languages), receives bid notifications, accepts/declines by choice, uploads ID for verification.
- **HomEase Agent** — verifies worker identity, reviews job posts for platform standards, supports matching, mediates disputes.

## Documented Requirements Implemented in Demo

- **REQ-1** Enter and save budgets · **REQ-2** Search provider by budget/desire · **REQ-3** Workers register/update/maintain profiles · **REQ-4** Create profile, make payments, save searches
- **Use Case 1 Account Management** — register, role assignment (Client/Worker/Agent), update profile, recover password, delete account
- **Use Case 2 Service Search & Bidding** — filters: skill/category, location, availability, ratings, budget; bid with description, duration and payment; worker accepts/declines; notifications on change/cancel
- **Use Case 3 Job Contracting** — formal contract generated on acceptance: scope, payment terms, duration; both parties agree or job does not begin
- **Use Case 4 Communication** — secure real-time in-app chat (client, worker, agent), stored history
- **Use Case 5 Review & Rating** — both parties rate after completion (performance, reliability, professionalism), shown on profiles
- **Use Case 6 Payment Management** — secure gateway payment, transfer to worker, transaction record for both parties, failure notification/pause
- **Use Case 7 Dispute Resolution** — report issue, agent investigates, mediation / refund / contract modification, both parties notified
- **Use Case 8 Worker Identity Verification** — upload ID document (e.g. CNIC), agent reviews, profile marked verified/pending, re-upload if unclear
- **Notifications** — push-style alerts for bids, messages, payments, verification and reviews
- **Multilingual / language access** — English/Urdu toggle in demo; worker languages shown
- **Non-functional** — performance, reliability, security (secure auth/encryption), Android/iOS consistency, usability for all roles

## Services in the Demo

Cooking · House Cleaning · Babysitting · Elder Care · Laundry & Ironing · Full-time House Help · Kitchen Helper · Deep Cleaning — each with sample worker profile, rating, experience, area, availability, languages and verified badge.

## App Screens in the Demo

Home (search + filters + saved search) · Worker Profile · Create Bid · Worker Accept/Decline · My Bids & Contracts · Secure Chat · Notifications · Job Contract · Secure Payment + Transactions · Review & Rating · Dispute Resolution · Agent Panel · ID Verification · Login/Register with role + Profile

Top screens per documentation: home, profile, create a bid, search for a worker, notifications.

## Tech Stack

Flutter · Dart · Firebase Authentication · Cloud Firestore / Realtime Database · Firebase Cloud Messaging · Cloud Functions · Android Studio · VS Code · HTML5 · CSS3 · JavaScript · Bootstrap 5 (web demo)

Cross-platform Android & iOS; internet required for real-time data, notifications and payments; camera for ID upload.

## Data Design (Firebase)

```
User: UserID, Name, Email, Phone, Role (client/worker/agent)
Worker: specialization, working hours, hourly wage, availability, verified status
Bid: BidID, ClientID, WorkerID, budget, duration, Status (Pending/Accepted/Declined/Completed)
Contract: scope, payment terms, duration
Review: ReviewID, UserID, Rating, Comment
Payment: amount, gateway status, transaction record
Message / Notification / Dispute records
```

Components: User Interface · Authentication Service · Job Management · Worker Management · Payment Gateway · Review Service · Database.

## Files in this folder

- `index.html` — complete interactive app demo (single file)
- `README.md` — this file

*Demo with sample data created for portfolio purposes. Do not upload real ID documents to the demo.*
