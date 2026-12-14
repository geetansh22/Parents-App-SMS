# 👨‍👩‍👧 Parents App — School Management System

A mobile app that lets parents follow their child's school life in real time: attendance, fees, homework, results and school updates. It's built with **Flutter** and **Supabase**.

This is part of a three-app school management system:

| App | Who uses it | Repo |
|---|---|---|
| School App | School admins and teachers | [`School-app-sms`](https://github.com/geetansh22/School-app-sms) |
| **Parents App** (this repo) | Parents and guardians | `Parents-App-SMS` |
| Super Admin Panel | Platform owner (schools, billing) | [`Super-Admin-SMS`](https://github.com/geetansh22/Super-Admin-SMS) |

## ✨ Features

- **Secure linking**: parents sign up and link their child using a school-issued access code
- **Multiple children**: switch between linked children with one tap
- **Attendance**: daily and monthly attendance history
- **Fees**: dues, payment history and receipt details
- **Academics**: homework, exams, results and report cards
- **Timetable and class info**
- **School calendar, notices and notifications**
- **PTM**: parent-teacher meeting schedules
- **Messages**: threads with the school
- **Transport**: route and bus details
- **Documents** and **correction requests** for student data
- **AI assistant screen** for quick questions
- Polished UX with an offline banner, shimmer loaders, empty and error states and custom school branding

## 🛠 Tech Stack

- **Flutter** (Dart 3), **Provider** for state management
- **Supabase**: Auth, Postgres, RLS and RPC functions (`supabase/migrations`)
- **google_fonts**, **intl**, **shared_preferences**

## 📁 Project Structure

```
lib/
├── core/           # config, services (Supabase), theme, utils, constants
├── data/models/    # student, fee, attendance, result, homework, notice…
├── providers/      # app state (ParentAppProvider)
└── presentation/   # screens and reusable widgets
supabase/migrations # RPCs and security hardening for parent access
```

## 🚀 Getting Started

```bash
git clone https://github.com/geetansh22/Parents-App-SMS.git
cd Parents-App-SMS
flutter pub get

flutter run \
  --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co \
  --dart-define=SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
```

Apply the SQL files in `supabase/migrations/` to the same Supabase project that the School App uses.

> 🔒 Only the public (publishable/anon) key belongs in the app. Never put the service-role key here.

## 👤 Author

**Geetansh Dadani** — B.Tech CSE, JECRC Foundation
GitHub: [@geetansh22](https://github.com/geetansh22)
