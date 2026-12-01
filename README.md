<div align="center">

<h1>الحضانة الذكية · Smart Nursery</h1>

<h3>A nursery management SaaS: a parent app plus a multi-role admin dashboard</h3>

<p>
  <img src="https://img.shields.io/badge/Platform-iOS-000000?style=for-the-badge&logo=apple&logoColor=FFFFFF" alt="Platform" /> <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=FFFFFF" alt="Platform" /> <img src="https://img.shields.io/badge/Stack-Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=FFFFFF" alt="Stack" /> <img src="https://img.shields.io/badge/Stack-React-61DAFB?style=for-the-badge&logo=react&logoColor=000000" alt="Stack" /> <img src="https://img.shields.io/badge/Stack-Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=FFFFFF" alt="Stack" /> <img src="https://img.shields.io/badge/Stack-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=000000" alt="Stack" />
</p>

<p align="center"><img src="screenshots/01.webp" height="340" alt="الحضانة الذكية · Smart Nursery app screenshot" /></p>

<p>
  <a href="https://apps.apple.com/eg/app/%D8%A7%D9%84%D8%AD%D8%B6%D8%A7%D9%86%D8%A9-%D8%A7%D9%84%D8%B0%D9%83%D9%8A%D8%A9/id6769857559"><img src="https://img.shields.io/badge/App%20Store-Download-0D96F6?style=for-the-badge&logo=apple&logoColor=FFFFFF" alt="App Store" /></a> <a href="https://play.google.com/store/apps/details?id=com.hadanazakia.app"><img src="https://img.shields.io/badge/Google%20Play-Download-34A853?style=for-the-badge&logo=google-play&logoColor=FFFFFF" alt="Google Play" /></a> <a href="https://hadanazakia-landing-page.vercel.app"><img src="https://img.shields.io/badge/Website-Visit-F37B19?style=for-the-badge&logo=firefox-browser&logoColor=FFFFFF" alt="Website" /></a>
</p>

</div>

---


## Overview

Smart Nursery is two products in one system. Parents get an app that answers the questions they actually ask: was my child there today, how did the week go, has the subscription been paid, what is the next trip. Nursery staff get a dashboard for students, attendance, evaluations, subscriptions and statements, expenses, salaries and reports, with roles for the manager, teachers and the accountant.

| | |
|:--|:--|
| **Platforms** | iOS 15+ · iPadOS · Android · web dashboard |
| **Stack** | Flutter · React · Supabase (one isolated instance per nursery) · Firebase |
| **Roles** | Nursery manager · teacher · accountant · parent |
| **Stores** | App Store · Google Play |
| **Public signals** | Google Play: 50+ installs |
| **Latest release** | v1.0.3, updated 22 August 2026 |

## Why it exists

The product answers the four questions a parent asks every week - was my child there, how did the week go, has the subscription been paid, what is the next trip - and gives the nursery the administration side behind them, so the same records serve both sides instead of being retyped.

## What I built

I led the Flutter app team and independently owned the dashboards and the system architecture: the data model, the role and permission model, attendance and evaluation flows, financial statements with PDF export, Excel/PDF reports, salaries and leaves, and the multi-instance setup where each nursery is provisioned its own Supabase project.

## Features

- **Attendance.** Daily presence with a monthly calendar per child.
- **Weekly evaluations.** Academic level, learning and social ability, motor skills, behaviour and commitment.
- **Progress over time.** Charts from the start of the year to today, per child.
- **Health and notes.** General health status and notes from the administration.
- **Payments.** Paid and due subscriptions visible to the parent.
- **Activities and trips.** Upcoming events with teacher notes.
- **Multiple children.** One login, several children, no sign-out to switch.
- **Financial reporting.** Account statements as PDF, expenses, and monthly or yearly reports carrying the nursery's name and logo.
- **Roles and permissions.** Separate manager, teacher and accountant views.
- **Per-nursery setup.** Each nursery is provisioned its own Supabase project rather than sharing one database.

## Engineering notes

The decision worth explaining is the data topology. A single database with a nursery_id column is cheaper to run and simpler to migrate. Provisioning a dedicated Supabase project per nursery keeps each tenant's records in a separate deployment, and costs per-tenant provisioning plus a shared configuration layer in the dashboard. I chose the second, and it is a trade-off I can argue both sides of.

## Screenshots

<p align="center">
  <img src="screenshots/02.webp" height="400" alt="الحضانة الذكية · Smart Nursery screen 2" />&nbsp;&nbsp;
<img src="screenshots/03.webp" height="400" alt="الحضانة الذكية · Smart Nursery screen 3" />&nbsp;&nbsp;
<img src="screenshots/04.webp" height="400" alt="الحضانة الذكية · Smart Nursery screen 4" />
</p>

<p align="center">
  <img src="screenshots/05.webp" height="400" alt="الحضانة الذكية · Smart Nursery screen 5" />&nbsp;&nbsp;
<img src="screenshots/06.webp" height="400" alt="الحضانة الذكية · Smart Nursery screen 6" />
</p>

## Status

Live on the App Store and Google Play, with the web dashboard used for nursery operations.

## Source code

The source code for this product is private. This repository is a case study: it documents the product as it exists publicly and the part I built. It does not contain or grant access to the private source.

---

<p align="center">
  <sub>Built by <b>Ahmed Etman</b> · <a href="https://3tman.vercel.app">Portfolio</a> · <a href="https://github.com/ahmed3tman">GitHub</a></sub>
</p>
