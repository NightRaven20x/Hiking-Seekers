# Hiking Seekers: trip booking website

A booking site for a hiking agency in Algiers. Customers choose a trip and request places, and the team confirms them and takes payment in cash.

![Hiking Seekers home page on desktop and a trip page on a phone](docs/images/hiking-seekers-01-cover.jpg)

**Live site:** [hiking-seekers-web.vercel.app](https://hiking-seekers-web.vercel.app)

There are two versions of this project:

| | First version | Live version |
| --- | --- | --- |
| Where | The code in this repository | Private repository, because it is a client project |
| When | February to June 2026 | Started in December 2026, still being developed |
| Languages | English | English, French and Arabic |
| Built with | Next.js, TypeScript, Tailwind CSS, Supabase | Next.js, TypeScript, Payload CMS, PostgreSQL |
| Design | Nihad Beniman and Essam Alarbashli | Essam Alarbashli |
| Development | Essam Alarbashli | Essam Alarbashli |

## The live version

I rebuilt the site so the agency can manage its own trips, dates and photos in three languages.

- **Requests, not online payment.** Customers pay in cash on the day, so the site takes booking requests. A place is taken only when the team confirms it, so an unconfirmed request never blocks someone else.
- **A waitlist for full trips.** When a trip has no places left, new requests are waitlisted.
- **Three languages, one set of content.** If a French or Arabic translation is missing, visitors see the English text, and the team sees a marker in the admin panel.
- **An admin panel for daily work.** The team follows each booking from new to confirmed, sees who to contact before tomorrow's trip and marks attendance.
- **Tested.** Playwright and Vitest tests cover booking, the admin panel and all three languages. In a check on 20 December 2026, axe found no WCAG 2.1 A or AA problems on the 27 public pages tested.

![The home page in English, French and Arabic](docs/images/hiking-seekers-02-three-languages.jpg)

![Trip list, trip page and Arabic home page on phones](docs/images/hiking-seekers-03-phone.jpg)

![Booking request form, from the design file](docs/images/hiking-seekers-05-booking-design.jpg)

![Admin screen for tomorrow’s trips, from the design file](docs/images/hiking-seekers-04-admin-design.jpg)

*The booking form and admin images come from the design file and use sample data.*

I use AI coding tools on this project and review what they produce.

## The first version

This repository has the public pages, a booking form for one or more people, and an admin dashboard to schedule trips and approve or reject bookings.

### Run it

You need Node.js and a Supabase project of your own. The database schema is not included, so the pages run but booking and the dashboard need matching tables.

```bash
npm install
npm run dev
```

Set these in `.env.local`:

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
```

Then open [http://localhost:3000](http://localhost:3000). On Linux, first rename `app/data/trips.ts` to `Trips.ts`, because the imports use a capital letter.

### Where things are

| Path | What it holds |
| --- | --- |
| `app/page.tsx`, `app/trips`, `app/about`, `app/contact` | Public pages |
| `app/Components` | Shared parts such as the trip cards and booking form |
| `app/admin` | Sign-in and the dashboard |
| `app/api/bookings` | Saves a booking and the people on it |

In the dashboard, `page.tsx` loads the data and passes it down. `BookingsTab` and `ScheduleTab` handle the two main views, and `TripDetailModal` shows one trip with its bookings.
