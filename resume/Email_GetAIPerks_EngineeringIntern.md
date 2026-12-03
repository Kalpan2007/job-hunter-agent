**To:** jobs@getaiperks.com
**Subject:** Engineering Intern – India (and a small bug on your investors page)
**Attach:** Kalpan_Kaneriya_Resume_GetAIPerks_EngineeringIntern.pdf

---

Hi Get AI Perks team,

Before writing this I spent an evening on getaiperks.com, mostly on the investors directory, and one thing stuck with me. Under "Investors by country", United States appears at least 8 times (14,723, then 1,263, 968, 478, 424…) and the United Kingdom twice.

My guess is that the list is grouped by the raw location text (city or state included) but only the country name is printed. I may be wrong about the cause, but the fix I'd try first is to save an ISO country code when an investor is imported, backfill the existing rows with a migration, and group on that code. That way one country gets one row, and one page.

Two smaller things, since I read Hindi and Gujarati:
- On the Hindi version the hero and FAQ are translated, but the perk conditions, category filters and the Low/High labels on the Approval Index are still in English.
- The Supabase perk page says "Free tier available: Paid plans only" and was last updated 2025-11-28. Supabase does have a free plan.

I'm not pointing these out to nitpick. Small scoped fixes, tests and clean PRs are what the internship describes, so I wanted you to see how I'd go about one before you read my CV.

About me, briefly:

- **Production work:** From Feb to May 2026 I was a software engineer intern on a distribution management system that is live with 12K+ users and 5K+ daily actives. I built role-based access for 11 roles and the order, inventory and ledger flows, and I load-tested the APIs with k6.
- **Live side project:** HabitEcho (habitecho.vercel.app) is built with Next.js, TypeScript, Postgres and Tailwind. It uses server-side rendering and optimistic updates, and its email reminders are idempotent, so a retry never sends twice. That's the same thinking your Resend and Polar webhooks need.
- **Data modelling:** NyayaSankalan is a court case system with a 23-table Postgres schema, 60+ REST APIs and a 16-state workflow with a full audit trail.

I've worked with Supabase and Tailwind. PostHog would be new to me, and I'd learn it by instrumenting the first thing I ship.

I'm a second-year B.Tech CSE student (CGPA 9.7) in Surat, India. I can work full-time hours remotely and overlap with any time zone.

CV attached · GitHub: github.com/Kalpan2007 · Portfolio: kalpankaneriya.in

If it helps, I can send the country fix as a short write-up (the query plus the migration) so you can judge my code before we talk.

Thanks for reading,
Kalpan Kaneriya
+91 6352169258
