# Salah Tracker App — Website

The website for **Salah Tracker App**.

An ad-free companion for building a consistent prayer habit, reviewing your progress, and planning missed (Qaza) prayers.

<p align="center">
  <img src="img/Salah%20Tracker%20App%20Feature%20Showcase.png" alt="Salah Tracker App feature showcase" width="800">
</p>

[Get Salah Tracker App on Google Play](https://play.google.com/store/apps/details?id=com.sahed.salah_tracker)

## Website

The responsive landing page puts everyday tracking of all five Salah first, with daily logs, consistency, and progress insights as the main message. It features a calm green design, app screenshots, onboarding, Free and Premium comparisons, FAQs, and download links. Qaza planning is presented as an additional tool after the daily tracking and sync sections, using the updated Lifetime Qaza Calculator screenshot.

- All **8 app screenshots** appear in a responsive grid.
- A dedicated onboarding section displays **all 6 onboarding screenshots** in order.
- The feature showcase uses `img/Salah Tracker App Feature Showcase.png`.
- Images are referenced directly from `img/`; the website does not use `img/extra/`.
- Mobile navigation supports closing on link selection and Escape, with accessible expanded states.
- A skip link, visible keyboard focus, and reduced-motion support help make navigation accessible.
- Privacy policy, terms of service, data-deletion information, and optional community support links remain available.

## App features

- **Daily Salah and Tahajjud:** Log Fajr, Dhuhr (Jummah on Fridays), Asr, Maghrib, and Isha. Track Tahajjud (Sunnah) separately with Premium, including monthly, yearly, and lifetime counts. Mark prayers On Time, Qaza, Missed, or Excused for female users, review or update past days in the calendar, and enjoy supportive prayer-status feedback with reduced-motion support.
- **Prayer times, custom times, and reminders:** View local prayer times by detecting your location or entering a city and country. Set custom Salah times to match your mosque, shared across the tracker, reminders, and widget (saving or resetting requires an online session). Follow your device's 12/24-hour format, view cached times offline, and enable an optional evening reminder and app announcements. Individual Salah alerts can be set at prayer time or up to one hour before.
- **Statistics:** Review daily, weekly, monthly, and yearly performance with animated charts, and browse past periods. Compare On Time, Qaza, Missed, Excused, and Not Added records.
- **Streaks, calendar, and milestones:** Celebrate 15 Salah milestones on a 10-year journey with one-time celebration dialogs. Follow current and best streaks with Premium, plus tappable stat details. Advanced Streak Analysis (Premium) adds a monthly activity calendar, 5 milestone stages with reflections and references, and progress filters. Excused prayers do not unfairly break streaks or reduce completion rates.
- **Qibla Finder (Premium):** Find the Kaaba's direction with your location and device compass, and see the bearing in degrees and cardinal direction with live alignment feedback.
- **Lifetime Qaza Calculator and roadmap (Premium):** Estimate missed prayers from the date Salah became obligatory for you. Uses your real logs, including Excused prayers and estimated menstruation exemptions for female users. See a lifetime breakdown, remaining Qaza, and equivalent missed duration; compare Light, Moderate, Serious, and Devoted daily paces with completion projections; refresh with latest logs; and copy a summary. A free standalone web calculator is also available without using tracked app data.
- **Android widget:** See today's five-prayer times and statuses at a glance, follow the next-prayer countdown, and tap to open Salah Tracker and update your log.
- **Guest mode, sync, and data controls:** Start in guest mode or sign in with Google for cloud sync across Android devices. Edit offline; pending changes retry when connectivity returns and sync runs. Use Sync Now in Settings and check the last successful sync time. Export Salah Data as CSV with Premium. Permanently delete an anonymous guest account and its data after confirmation; deletion does not cancel Google Play subscriptions.
- **Calm, flexible design:** Follow your system theme by default or choose Light or Dark. Enjoy Material 3 design, bundled offline fonts, and automatic and manual update checks through Google Play.

## Free and Premium

Both plans are ad-free, with no ads or sponsored distractions.

| Free essentials | Premium additions |
| --- | --- |
| Five-prayer tracking and calendar history | Export Salah Data (CSV) |
| Daily, weekly, monthly, and yearly statistics | Qibla Finder with live alignment feedback |
| Prayer times, location settings, and custom Salah times | Tahajjud (Sunnah) tracking with monthly, yearly, and lifetime counts |
| Evening reminder, app announcements, and individual Salah alerts | Lifetime Qaza Calculator using real app logs |
| Android home-screen widget with next-prayer countdown | Advanced Streak Analysis with a monthly activity calendar, 5 milestone stages, and progress filters |
| Guest mode, offline editing, cloud sync, and Sync Now | Current and best streaks with tappable stat details |
| Milestone celebrations and Light, Dark, and System themes |  |

Premium is available through Google Play as a monthly or yearly subscription or a one-time Lifetime purchase. Eligible free users may get a limited-time yearly offer: 3 months free, then paid yearly renewal, during Ramadan or after milestones (Google Play availability). Current pricing, eligible offers, and supported purchase restoration are available inside the app.

## Project structure

```text
index.html                 Landing page, screenshot grids, onboarding, and FAQ
style.css                  Shared website theme and responsive page styles
script.js                  Shared accessible navigation and footer year
privacy-policy.html        Privacy policy
terms-of-service.html      Terms for app use, Premium billing, and service limitations
data-deletion.html         Data-deletion information
sitemap.xml                Search-engine sitemap
img/                       App icon, showcase, screenshots, and onboarding images
LICENSE                    MIT license
```

## Run locally

Open `index.html` in a browser, or serve the repository with Python:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000`. No package installation or build step is required.

## Technology

All pages use semantic HTML, custom responsive CSS, vanilla JavaScript, and Google Fonts (DM Sans and Manrope). The landing page and all legal pages share the green theme, typography, navigation, footer, `style.css`, and `script.js`. No page requires Tailwind CSS or GSAP. Legal pages include a responsive reading layout and horizontally scrollable tables on narrow screens.

The terms of service reflect the app's guest mode, cloud sync, prayer-time, custom-time and Qaza limitations, Qibla and sensor caveats, data export, milestones, and Google Play billing and offers. Have the legal text reviewed by qualified counsel before publication, especially when changing paid offerings or account policies.

## Updating content and images

Use the app repository's `play-store-description.text` as the source for app feature descriptions and Free/Premium availability. Update the landing-page copy and this README together when those details change.

Keep website image references directly under `img/`, using the supplied filenames. The current galleries use `salah-tracker-app-dark-screenshot (1).jpeg` through `(8).jpeg` and `onboarding (1).jpeg` through `(6).jpeg`. Spaces in HTML image URLs are encoded as `%20`. The Qaza section uses the Lifetime Qaza Calculator screenshot, `salah-tracker-app-dark-screenshot (6).jpeg`.

After changes, check desktop and mobile layouts, confirm all images load, test section links and the mobile menu, and review the legal-page links.

## Support the mission

Optional Sadaqah supports maintenance and future development:

- **International:** [Donate via Stripe](https://donate.stripe.com/3cI8wO6bWcqd7F46az8AE01)
- **Bangladesh:** bKash Send Money to `01773615582` (Personal).

## License

Distributed under the [MIT License](LICENSE).

Built with care by [Sahed Alom Sumit](https://sahedalomsumit.com).
