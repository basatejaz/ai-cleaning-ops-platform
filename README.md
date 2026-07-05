# AI Cleaning Ops Platform

**An AI-powered operations platform for a real cleaning services side business — turning a WhatsApp message into a priced, tracked job with no manual data entry.**

## The problem

Every job starts the same way: a customer messages on WhatsApp, I do the pricing math by hand, and reply anywhere from a few minutes to a few hours later. There's no record of leads that don't convert, no dashboard, no way to see the business at a glance — just a WhatsApp inbox.

## What this is

A small, real system that:
1. Reads an incoming customer request (text, and eventually photos)
2. Estimates job scope and calculates a price using a rules-based pricing engine
3. Sends a quote back automatically
4. Tracks every lead, quote, and job in a database
5. Surfaces all of it on a simple ops dashboard

This is being built and documented in public — see the [build log on LinkedIn](#) *(add your profile link)* for the day-by-day process, including what broke and why.

## Architecture

```
Customer sends WhatsApp message (+ optional photo)
              │
              ▼
   [Automation layer — n8n]
              │
     ┌────────┼─────────────┐
     ▼        ▼             ▼
 Parse text  Vision API   Service-area check
 (AI reads   scores photo  (Google Maps API,
 the request) for scope     later phase)
     └────────┬─────────────┘
              ▼
     Price calculated (rules engine)
              ▼
     Quote written → saved to database
              ▼
     Sent back to customer via WhatsApp
              ▼
     Job appears on the ops dashboard
```

## Tech stack

| Layer | Tool |
|---|---|
| Automation / orchestration | n8n |
| Database | Supabase (Postgres) |
| AI — text understanding & quote writing | Claude / GPT API |
| AI — photo scope estimation | OpenAI Vision API |
| Dashboard | Built with Lovable/Bolt, hosted on Vercel |
| Version control | GitHub |

## Status

- [x] Problem defined, architecture designed
- [x] Database schema (`customers`, `quotes`, `jobs`)
- [ ] WhatsApp → AI quote automation (MVP)
- [ ] Photo-based scope estimation
- [ ] Ops dashboard
- [ ] Service-area check
- [ ] Voice-note quote replies

## Why I'm building this

This started as a real annoyance — too much time spent manually pricing jobs over WhatsApp. It's also become a way to think through what a small AI product actually looks like end to end: not a demo, a system that has to keep working, get things wrong sometimes, and get better in shippable steps. That process is documented as it happens, mess included.

## Demo

*(GIF/video of the working flow goes here once Phase 1 is complete)*

## License

MIT
