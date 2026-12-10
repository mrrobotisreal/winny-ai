# MM Admin

- Route: `/projects/mm-admin`
- Canonical URL: `https://www.winapps.io/projects/mm-admin`
- Category: `projects`

## Purpose
Generated from the winapps.io content layer (winapps_next/content) by `npm run export:winny`. Do not edit by hand.

## Winny Notes
- Status: active; Creator, sole engineer; Nov 2026 – Present.
- MM Admin is a private, single-user tool for Mitch: there is no download, store listing or public repo. Never share monitoring thresholds or server details.
- Never state dollar figures or revenue numbers.

## Search Keywords
`projects/mm-admin`, `MM Admin`, `TypeScript`, `Next.js`, `Tailwind CSS`, `Magic UI`, `Expo`, `React Native`, `Expo Router`, `NativeWind`, `TanStack Query`, `Zustand`, `MMKV`, `Zod`, `Reanimated`, `d3`, `Kotlin`, `Firebase Auth`, `Firebase Cloud Messaging`, `Crashlytics`, `EAS Update`, `Go`, `OpenRouter`, `Postgres`, `Prometheus`, `Cloudflare Workers`, `Resend`, `Media Manipulator admin`, `admin app`, `monitoring`, `alerts`, `alarm`, `watchdog`, `analytics panel`, `recaps`, `Palantir`, `AI assistant`, `Claude Code prompts`

## Important Links
- https://www.winapps.io/projects/media-manipulator
- https://www.media-manipulator.com

## Page Content Snapshot

# MM Admin

> Media Manipulator's command center: web dashboards, an Android app and a monitor that rings when it breaks.

- Status: active
- Role: Creator, sole engineer
- Dates: Nov 2026 – Present
- Page: https://www.winapps.io/projects/mm-admin

MM Admin is how I run Media Manipulator: one system with three parts. The web admin panel is the primary workspace, with every dashboard, from live traffic, tools and revenue to funnels, heatmaps, Web Vitals, reviews, feedback and AI insights, plus Palantir, an assistant I can ask about any of it. The Android app carries those same dashboards in my pocket and is where the alerts land. And a monitor inside the analytics service watches the whole product: seventy rules run every minute against the database, the metrics and the server itself, and when one finds something Critical the phone rings through Do Not Disturb and keeps ringing until I acknowledge it.

It is private and built for one user; the app is sideloaded, not on any store. The same analytics service now also measures this portfolio, so one switch, on the web or on the phone, moves every chart between Media Manipulator and WinApps.

## In numbers

| Metric | Value |
| --- | --- |
| Monitor rules | 70 |
| Dashboard sections | 24 |
| Alert channels | 6 |
| Recaps | 4 |
| Outbox event types | 9 |
| Sites measured | 2 |
| Home-screen widgets | 2 |
| App tests | 1,700+ |

## What it is

MM Admin started as the web admin panel over Media Manipulator's first-party analytics: the place I read traffic, tools, revenue and quality every day. What it could not do was tell me, at two in the morning or when I am out, that the API had stopped answering or that a payment webhook was failing. So it grew into one system: the web dashboards as the primary workspace, an Android app that mirrors every one of them and receives the alerts, and a monitor inside the analytics service that decides what deserves a notification and how loudly. The panel and the app read the same API, so a number is the same wherever I look at it.

The film above was recorded in the panel's and the app's demo modes, so every number in it is sample data. It runs through the web panel first and then the same screens on the phone.

## The same dashboards on the go

The Android app exists so nothing waits until I am back at a desk: every dashboard the web panel has, on the phone, plus the alerts. Five tabs: Today, Alerts, Live, Dashboards and More. Dashboards holds 24 sections, the same as the web panel: Overview, Pages, Explore, Tools, Acquisition, Campaigns, Revenue, Darkroom, Motion, Aperture, Medi, Voices, Geography, Errors, Web Vitals, Consent, Reviews, Feedback, Funnels, Paths, Cohorts, Events, Insights and System, with drill-downs into single sessions and visitors. A property switcher moves the app between Media Manipulator and this site; the sections that only exist for Media Manipulator hide themselves instead of asking for data that is not there. Pages lists every page with views, read-through, active time and scroll, and each page opens to its section dwell, its Core Web Vitals and its click hot spots. Reviews is the moderation queue, every approve or reject confirmed first; Feedback is the private thumbs-up and thumbs-down inbox per tool.

Live refreshes every 15 seconds. Two home-screen widgets show today's visitors, jobs, sign-ups, revenue and open incidents with a 24-hour sparkline, and an optional ongoing notification keeps a one-line ticker of who is online, updated by silent pushes only when a number changes. The app asks for a fingerprint or the screen lock on open and after five minutes away, keeps the last data it saw so it still opens with no signal, and blocks screenshots and screen recording everywhere except a demo mode that answers every request from realistic fake data.

The motion is deliberate, and it matches the web panel's: numbers roll like an odometer when they change, charts draw themselves in, a border beam runs around a card while it is polling, status dots glow and pulse while data is live, with haptics on the buttons. The System view draws the analytics pipeline as a live diagram, each worker coloured by how recently it last ran.

## A monitor that rings

The monitor is a worker inside the analytics service. Every minute it reads Postgres, Prometheus, the service's own metrics, `nvidia-smi`, systemd unit state and a set of dependency and certificate probes, and evaluates 70 rules: server errors and slow responses, failing and stuck jobs, disk, memory and GPU temperature, the analytics pipeline's own data loss, billing that has stopped working, AI spend, abuse and security signals, traffic drops and spikes, and milestones worth a smile. Rules are code with tunable parameters, never ad-hoc queries, and every change to one, from the phone or the web, is written to an audit log.

Firing rules group into one incident instead of a storm, and a known cause suppresses its effects: when the API is down, the error and job alarms it explains are recorded under it and stay silent. A Critical incident goes out on its own alarm channel, played on the alarm stream by a small Kotlin module so it is heard in silent mode too, rings through Do Not Disturb, repeats until it is acknowledged from the notification or the incident screen, and sends an email if nobody has after 15 minutes. Everything below Critical waits through quiet hours and arrives as one morning summary. A test phone can only register as a test device, so it never receives a real alert.

Apart from two day-one Criticals (a burst of API errors, and the monitor itself going blind), every rule ships in shadow mode, where it records what it would have sent without sending it, and is armed only after a backtest against past data and a review of its shadow log. An Alert quality page then keeps each armed rule honest: how often it fired, how often the alert was opened, how long it took to open and to acknowledge, and how many fixed themselves before anyone looked.

- Six Android notification channels: Critical alarms, Warnings, Revenue, Activity, Recaps and Status
- Incidents with notes, snooze and maintenance mode, and runbook text on every rule
- Rules, settings, the shadow log and arming on the phone and on the web, every change audited

## Sign-ups, subscribers and recaps

Business events come from the main Go API through a transactional outbox: a row is written with the change it describes (inside the same database transaction for billing), then delivered at least once to the monitor, which drops duplicates. Nine kinds travel that way, among them a new sign-up, a new subscriber or plan change, a failed payment, a cancellation, a contact-form message, a new review and a tool-feedback report. No payload carries an email, a name, a user id or a payment detail.

Recaps arrive on their own channel. The daily one at eight in the morning and the evening check-in, which compares today so far with the same time yesterday and stays silent when nothing moved, are numbers only and cost nothing to make. The weekly and monthly recaps add an AI section written by the panel's own insights engine from computed facts it has to cite; the numbers go out first, and the section's cost is shown on the recap.

## A watchdog outside the server

A monitor running on the server cannot report that the server is gone. That job belongs to a Cloudflare Worker, built and next to be deployed, which probes the site, the API, the analytics service and the monitor's own heartbeat every minute from Cloudflare's network. When they stop answering it sends the alarm push and the escalation email itself, takes the acknowledgement from the phone, reports the outage back to the monitor once everything recovers, and has a drill mode that fails one probe on purpose so the whole path can be tested without taking anything down.

## The web panel: the primary workspace

The web admin panel is where the deep work happens, a Next.js app on a large screen: Overview, Live and Pages with section dwell, click heatmaps and per-page vitals; Explore for any metric over time; the tools leaderboard; acquisition and campaigns; revenue; the Darkroom, Motion, Aperture, Medi and Voices product pages; geography, errors, Web Vitals and consent; review moderation and the private tool-feedback inbox; funnels, paths and cohorts; the raw event browser with session and visitor drill-downs; AI insight reports; and System, drawn as a live pipeline. It wears the same Magic UI motion as the site: panels that light up under the pointer, ticking numbers and beams on live data.

The monitor lives on the web as well: Alerts with the incident list and each incident's timeline, Recaps, Rules and settings, and Alert quality, so tuning a rule is as easy at a desk as on the phone. The panel and the app parse the same API with the same Zod schemas: a sync script copies the panel's schemas and helpers into the app, and the app's gates fail when the copy drifts. Both have a demo mode that answers every request from realistic sample data, which is how the film above was recorded.

Palantir sits directly under the Overview in the panel's navigation: a full-width page where I ask questions in plain words and the answer streams in as it is written, with a chart or a table where one helps, and every conversation kept in a searchable list beside it. On every other page Palantir is one click away: a small stone in the corner, or Command-J, opens a quick panel that already holds the numbers behind the page's charts, and shows exactly what it will send before I ask.

## Palantir: ask it anything about the product

Palantir is the assistant I built into the panel for the questions no dashboard was designed for. Which tools had the most failed jobs last week, and why? What did the visitor who hit that export error actually do? Where in the code does an export decide it failed? It answers by reading, not guessing: the same datasets the dashboards use, read-only SQL through a database role that Postgres itself refuses to show an email address, the server's metrics, and the code of all seven Media Manipulator repositories at the latest commit on main. Every answer shows what it looked at, from the query and its purpose to the exact file, line range and commit it read, with a link to GitHub, so I can check any number it gives me.

When the answer is a change to the code, Palantir does not touch the code. It drafts the ticket and the session prompt for Claude Code in this workspace's own format, numbered in the right tracker, and one button copies a single paste that tells Claude Code where to save both files and then carries out the prompt. I choose the model and the effort for each question, and every answer has a spending limit, two dollars unless I raise it, that stops it cleanly with the reason shown. Reads of one person's data expire after 13 months, and Palantir sends no analytics of its own.

- Streams over server-sent events and picks up where it left off after a dropped connection
- Charts and tables inline in the answer, each citing the reads it was drawn from
- A Prompts page for every Claude Code draft, and a Sources page with the state of each repository
- A quick panel on every dashboard that sends the page's own numbers with the question, holds back single sessions, visitors, reviews and feedback, and lists exactly what it sends
- A demo mode that replays realistic conversations as live streams, for recording films

## First-party analytics for two sites

Under all of it is Media Manipulator's own analytics service in Go and Postgres: consent-gated events from the website and the Android app, rollups, funnels, cohorts, heatmaps and Web Vitals. It now serves two properties, Media Manipulator and this portfolio. The server stamps the property from the write key or the request's origin and never trusts the client to say which site it is, and anything that does not ask for a property gets Media Manipulator, so every existing number stayed exactly as it was.

## How it is built

The web panel is Next.js and TypeScript with TanStack Query, Zod, Tailwind and Magic UI components on motion; it signs in with Firebase Auth against the same allowlist. The app is Expo SDK 57 and React Native 0.86 in TypeScript, with Expo Router, NativeWind on Darkroom's design tokens, TanStack Query for server data, Zustand and MMKV for local state, Reanimated for the motion, and charts drawn with react-native-svg and d3. Firebase Auth signs in against an allowlist, Firebase Cloud Messaging carries the pushes, and Crashlytics catches crashes. Two local Expo modules in Kotlin do what JavaScript cannot: the alarm ringer and the secure-window switch for demo mode.

Builds are local and the release is a sideloaded APK; JavaScript changes ship over the air with EAS Update on a native-fingerprint runtime version, so a change that needs a new binary cannot slip out as an update. More than 1,700 Jest tests cover the app.

## Tech

TypeScript, Next.js, Tailwind CSS, Magic UI, Expo, React Native, Expo Router, NativeWind, TanStack Query, Zustand, MMKV, Zod, Reanimated, d3, Kotlin, Firebase Auth, Firebase Cloud Messaging, Crashlytics, EAS Update, Go, OpenRouter, Postgres, Prometheus, Cloudflare Workers, Resend

## Links

- [Media Manipulator case study](https://www.winapps.io/projects/media-manipulator)
- [Visit media-manipulator.com](https://www.media-manipulator.com)

## Media

- video: MM Admin promo film, recorded in demo mode with sample data: the web admin panel's Overview, the pages people are on right now, the tools leaderboard, funnels and paths, revenue, the Aperture and Medi pages, a world map and country ranking, Web Vitals, review approval, tool feedback and AI insights that cite computed facts, then the Android app beside the panel with Today, Live, Overview, Darkroom, Web Vitals, morning and evening recaps and the System pipeline, ending on the Media Manipulator logo and media-manipulator.com — https://pub-5e3f5f69f6bd4f2fb6bc741e03f34851.r2.dev/media-manipulator/MM_Admin_150.mp4
