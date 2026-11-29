# Hi, I'm Khampee

**Computer science student at Maejo University · Looking for a full-stack development internship**

I build web apps with TypeScript, Next.js, and NestJS. Two things I enjoy are designing the screens people use every day and writing tests for what happens behind them.

[Explore my apartment management app](https://github.com/313SAIKO/EasyApartment) · [Try my health app in English](https://healthmetrics-demo-313saiko.fitbroth256.chatgpt.site?lang=en) · [ลองเดโมภาษาไทย](https://healthmetrics-demo-313saiko.fitbroth256.chatgpt.site)

## EasyApartment

Tenants can report a repair with photos, and staff can follow it through to completion. I built that workflow in a six-person university team and now maintain the app independently.

<a href="https://github.com/313SAIKO/EasyApartment"><img src="https://raw.githubusercontent.com/313SAIKO/EasyApartment/ca28dcf6ca71aa9a67c89f0c53196f7358e4a61f/docs/screenshots/admin-dashboard.png" width="680" alt="EasyApartment staff dashboard in Thai, showing payments to review and repairs to follow up on."></a>

When I moved the app from MongoDB to PostgreSQL with Prisma, I added a rule that prevents two active leases for one room. I also redesigned the dashboards and added API and browser tests that run in GitHub Actions.

[Maintenance API](https://github.com/313SAIKO/EasyApartment/blob/main/backend/src/maintenance/maintenance.service.ts) · [PostgreSQL integration tests](https://github.com/313SAIKO/EasyApartment/blob/main/backend/prisma/verify-app.cjs) · [What changed after the team project](https://github.com/313SAIKO/EasyApartment#improvements-to-the-original-project)

## HealthMetrics

A Thai and English web app for comparing health measurements over time. The full app keeps saved records private using Better Auth and SQLite. To try the demo, open the sample history and select two records to see what changed between dates.

[Open HealthMetrics on GitHub](https://github.com/313SAIKO/HealthMetrics) · [Comparison tests](https://github.com/313SAIKO/HealthMetrics/blob/main/tests/ux-comparison.test.tsx)

<details>
<summary>Preview the comparison screen with sample data</summary>

<a href="https://github.com/313SAIKO/HealthMetrics#screenshots"><img src="https://raw.githubusercontent.com/313SAIKO/HealthMetrics/0215f67eb05277d27b6014c906801b423a68c732/docs/screenshots/history-desktop-th.png" width="580" alt="HealthMetrics compares two example records side by side and shows the difference for each measurement."></a>

</details>

## BadmintonFX

A JavaFX desktop app for booking badminton courts. Staff can reserve several time slots together. The app saves the booking only when every requested slot is available.

[View the Java project](https://github.com/313SAIKO/BadmintonFX) · [Class diagram](https://github.com/313SAIKO/BadmintonFX/blob/master/docs/class-diagram.md) · [Booking rules in JUnit](https://github.com/313SAIKO/BadmintonFX/blob/master/src/test/java/org/example/badminton/BookingRulesTest.java)
