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

- A few lines from the proprietor for the story on the About page
- ICT Division year
- A client testimonial
- Facebook page link

Contact details, address, map, agency no. 2811, the proprietor (Md. Nazrul Islam) and Harvest Agrovet Ltd are now on the site. The quote forms (Home and Contact) send to snb_traders@gmail.com through FormSubmit (formsubmit.co, no account, HTML only). The first submission sends an activation mail to that inbox; nothing is delivered until someone with access clicks Activate in it. After activation, FormSubmit offers a random alias you can put in the form action instead of the bare address. If the site moves to its own domain, update the _next URLs. Page links have no .html (about, services, contact): GitHub Pages serves them; other hosting needs a rewrite rule. Files: up to 10 MB in total per request.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server.

## Styles (Sass)

Install dependencies once with `npm install`, then:

- `npm run build:css` — compile `assets/scss/style.scss` to `assets/css/style.css`
- `npm run watch:css` — watch SCSS files and recompile on save
- `npm run build:css:min` — compile minified CSS for production

## Publish

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.

When you change the CSS, bump the `?v=` number on the stylesheet link in the four HTML files, so visitors don't see a cached old version (GitHub Pages caches files for about 10 minutes).
