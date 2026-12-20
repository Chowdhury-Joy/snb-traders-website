# S N B Traders website

Static website for S N B Traders, customs clearing and forwarding (C&F) agent at Chattogram since 1999.
Built from the Figma design "S N B Traders Website" (Mena Motion file), in plain HTML and Sass (compiled to CSS): no JavaScript, no framework.

## Pages

- `index.html`: Home (hero, trusted by, stats, services, 7-step process, free tools, credentials, team, clients, quote form, FAQ)
- `services.html`: Services in detail
- `about.html`: Story, timeline, values, leadership, full team
- `contact.html`: Quick contact, quote form, FAQ
- `assets/scss/`: modular Sass source files (`style.scss` entry point + partials)
- `assets/css/style.css`: compiled stylesheet loaded by all pages
- `assets/img/`: logo, staff photos, client and government logos

## Animation (CSS only)

- Hero copy fades up on load; the shipment status card floats and its steps tick in one by one
- Sections and cards reveal on scroll (scroll-driven animations, with a plain fallback in browsers that lack them)
- Stats count up as they scroll into view
- Client logo marquee, card hover lift and glow, button arrow nudge, FAQ open/close, timeline line growth
- All motion is switched off for visitors who ask for reduced motion

## Still to get from the client (shown on the site in [brackets])

- Phone / WhatsApp number, email, full office address, Google Map location
- C&F licence no., AIN, BIN, TIN, association member no.
- Proprietor name and short bio, a few lines for the story
- Number of consignments cleared, ICT Division year, reply time
- A real hero photo (port or cargo) and a client testimonial
- Facebook page link

When the WhatsApp number and Facebook link are known, replace the `contact.html#quick` placeholders (search for `contact.html#quick`) with `https://wa.me/<number>`, `tel:<number>` and the Facebook URL. The quote form is a visual preview: connect it to WhatsApp, email or a form service before launch.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server.

## Styles (Sass)

Install dependencies once with `npm install`, then:

- `npm run build:css` — compile `assets/scss/style.scss` to `assets/css/style.css`
- `npm run watch:css` — watch SCSS files and recompile on save
- `npm run build:css:min` — compile minified CSS for production

## Publish

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.
