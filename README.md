# Sweet & Crispy

A bakery and kitchen website concept: pizza, burgers, pastries, donuts and cakes, ordered on WhatsApp in under a minute.

**Live site:** [sweet-and-crispy.vercel.app](https://sweet-and-crispy.vercel.app)

![Sweet & Crispy homepage on desktop](screenshots/home-desktop.jpg)

<p>
  <img src="screenshots/home-phone.jpg" alt="Homepage on a phone" width="260" />
  &nbsp;
  <img src="screenshots/menu-phone.jpg" alt="Menu on a phone" width="260" />
</p>

## What it does

- **A first screen that makes you hungry.** Full-screen wood-fired pizza with soft rising steam and a headline that cycles through the menu.
- **A real menu.** 46 dishes across 8 categories, with search, filters, sorting and a detailed page for every item (options, add-ons, allergens and pairings).
- **Ordering in under a minute.** The basket turns into a neat, ready-to-send WhatsApp order with items, totals and delivery details. No sign-up and no app.
- **A craving finder.** Visitors type what they feel like ("something sweet", "spicy under $15") and get real dishes from the menu at real prices.
- **Cake pre-orders and table booking.** Both forms are checked on the server.
- **Honest urgency only.** "Open now" and "next fresh batch" times come from the real opening hours.
- **Built for phones first.** Tested at 360, 390, 820 and 1440 pixels wide, with no sideways scrolling and readable text everywhere.

![Product page](screenshots/product-desktop.jpg)

See the [full homepage on desktop](screenshots/home-desktop-full.jpg) or [on a phone](screenshots/home-phone-full.jpg).

## Under the hood

- React, TypeScript, Vite, Tailwind CSS and Motion
- Serverless API functions on Vercel
- 65 pre-rendered pages with a sitemap and structured data for search engines
- WebP images with JPG fallbacks, so the site loads fast on mobile data

## Security

- Every form and the craving finder are validated on the server
- Rate limits stop abusers without blocking real visitors
- Requests from other websites are blocked, and strict security headers are set
- No API keys in the code; secrets live only in the hosting settings

## About this project

Sweet & Crispy is a concept project by **CFI Builds**. The business details, reviews and team shown on the site are samples.

The source code is private. Want a site like this for your restaurant, bakery or café? Email **cfi.builds.ltd@gmail.com**.
