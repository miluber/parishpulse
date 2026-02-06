# ParishPulse Ontario ⛪

A modern, responsive platform designed to connect the Catholic community across Ontario. Users can locate the nearest churches, view up-to-date Mass/Confession times, and engage with their local parish communities.

## 🚀 The Vision
To solve the "missing data" problem in local parishes by using AI-driven scraping to aggregate service times and providing a mobile-first community space for parishioners.

## 🛠 Tech Stack
- **Frontend:** Flutter (Single codebase for iOS, Android, and Web)
- **Backend:** Supabase (PostgreSQL, Auth, Real-time Chat)
- **Intelligence:** Gemini 1.5/2.0 API (Data extraction & Content moderation)
- **Scraper:** Python (BeautifulSoup/Selenium)

## 📁 Project Structure
- `/app` - The Flutter mobile and web application.
- `/scrapers` - Python scripts for extracting church data from diocesan directories.
- `/supabase` - Database schemas, migrations, and Row-Level Security (RLS) policies.
- `/docs` - Project planning, research, and Gemini instructions (`gemini.md`).

## 📍 Key Features
- **Intelligent Search:** Find the nearest Mass based on GPS location and time.
- **One-to-Many Services:** Dynamic schedules for Mass, Confession, and Adoration.
- **Parish Communities:** Real-time chat and announcement boards for every church.
- **Responsive Design:** Optimized for the car (mobile) and the home (desktop).

## 🛠 Getting Started
1. **Prerequisites:** - Flutter SDK
   - Python 3.x
   - VS Code (with Flutter and Python profiles)
2. **Environment:** - Copy `.env.example` to `.env` and add your Supabase and Gemini API keys.
3. **Execution:** - `cd app && flutter run` to start the app.
   - `cd scrapers && python main.py` to update the database.

---
*Developed with the assistance of Gemini AI.*