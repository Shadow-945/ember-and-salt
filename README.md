# Ember & Salt: restaurant group site

A multi-location restaurant site: an editorial home page with a wordmark hero,
a filterable menu, six locations with a map and opening hours, a three-step
table booking flow, "Your bookings" with cancellation, events with seat
booking, a private dining enquiry, gift cards, careers and contact. Built on
Vite + React 19 + Tailwind 4 with a Hono Worker for the form routes.

```sh
bun install
bun run dev        # http://localhost:5309
bun run typecheck
bun run build
```

## Where things live

| What | File |
| --- | --- |
| Every string, price, location, menu item, event and role | `src/content.ts` |
| Photography (one path per photo) | `PHOTOS` in `src/content.ts`, files in `public/images/` |
| Colour, type, radius, shadow and motion tokens | `src/styles.css` (`@theme`) |
| Components (buttons, fields, chips, cards, modal, drawer, toast…) | `src/components/` |
| Screens | `src/pages/` |
| Validation shared by forms and the Worker | `src/shared/validation.ts` |
| Demo reservation book (slot generation) | `src/shared/availability.ts` |
| Worker routes | `src/worker/index.ts` |

The live style guide is at **`/styleguide`** (linked from the footer): colour
swatches, type scale, spacing, radii, shadows, motion with a replay button,
and every component in its states.

## Photos

All photography is generated placeholder imagery routed through `PHOTOS` in
`src/content.ts`. To use your own, drop files into `public/images/` and change
the path for each key; nothing else needs to change.

## Screens

`/` home, `/menu`, `/locations`, `/locations/:slug`, `/reservations`,
`/bookings`, `/events` (with `#private-dining`), `/about`, `/gift-cards`,
`/careers`, `/contact`, `/styleguide`, and a 404.

## Data and the Worker

There is no database. Bookings and event seats are stored in the browser
(`localStorage` key `ember-salt:bookings`), as are the preferred menu location
and the newsletter state. Every form posts JSON to the Worker, which validates
it with the same rules as the browser and returns `400` with field errors,
`409` when a slot or event is full, or `201` with a reference.

| Route | Purpose |
| --- | --- |
| `GET /api/health` | `{ ok: true }` |
| `GET /api/availability?location&date&party[&after]` | Slots for a day (`open`, `closed` or `full`) |
| `POST /api/reservations` | Table booking |
| `POST /api/event-bookings` | Event seats |
| `POST /api/private-dining` | Private dining enquiry |
| `POST /api/gift-cards` | Gift card (demo: no payment taken) |
| `POST /api/applications` | Job application |
| `POST /api/contact` | Contact form |
| `POST /api/subscribe` | Newsletter |

To go live, replace `slotsFor` with your booking system, connect a payment
provider before selling gift cards or event seats, and send each form to email
or a D1 table in `src/worker/index.ts`.
