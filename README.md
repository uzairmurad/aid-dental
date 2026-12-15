# Alaska Interior Dentistry — Redesign (Tailwind v4)

Static multi-page site. Design inspired by the Fitbricks Framer template; content from akinteriordentistry.com.

## Structure
```
index.html          Home
about.html          About + Dr. Christopher Olsen
services.html       9 services + FAQ accordion
testimonials.html   Patient reviews
contact.html        Appointment form (date + day sync) + hours + map
src/
  input.css         Tailwind v4 foundation (@theme tokens, components, animations)
  output.css        Compiled CSS (linked in every page)
  main.js           Animations + appointment logic
  img/logo.svg      Transparent logo (dark text)
  img/logo-white.svg Transparent logo (white text, for dark backgrounds)
```

## Run
```
npm install
npm run dev     # watch mode → rebuilds src/output.css
npm run build   # minified build
```
Then open `index.html` in the browser (or use the Live Server extension).

## Appointment form
- Pick a **date** → the **day** fills in automatically (and the day chip lights up).
- Pick a **day** (chip or dropdown) → the next matching date fills in.
- Saturday/Sunday are blocked (clinic hours: Mon–Fri, 9 AM–5 PM).
- Time slots run 9:00 AM–4:30 PM, every 30 minutes.
- Submitting shows a confirmation message. Hook up a backend/email/WhatsApp in `initAppointment()` in `src/main.js`.

## Animations
Split-text hero, scroll reveals (fade/slide/zoom), count-up stats, infinite marquee,
floating cards, rotating "Book now" badge, magnetic buttons, button shine,
image zoom on hover, parallax, scroll progress bar, testimonial slider, FAQ accordion.
All animations are turned off for users who prefer reduced motion.

## Images
The photos are Unsplash placeholders. Swap them for the clinic's real photos in `src/img/`.
