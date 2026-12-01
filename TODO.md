# TODO for the owner

Everything the website still needs from you, and what is left to do before it goes live.

How it works: all facts live in three data files. A value that starts with `TODO` is **left out of the
site** until you replace it. After every change run `python3 build.py`. It rebuilds the pages and
prints the list of data that is still missing (`TODO – missing data`).

| File | What is in it |
|---|---|
| `data/site.json` | the bar: name, address, contact, hours, venue facts, legal data, social links |
| `data/drinks.json` | the drinks menu: categories, drinks, sizes, prices |
| `data/schedule.json` | the matches you show live |

Texts with languages are written as `{"de": "...", "en": "...", "it": "..."}`. Fill in all three. A
missing English or Italian text falls back to German.

Last updated: 2026-12-01.

---

## What is left (short list, 2026-12-01)

Before launch:

- [ ] **Drink sizes are made up** (placeholders by the AI): put the real ones in `data/drinks.json`. Now: Sherry, Martini Bianco, Martini Rosso 5 cl; Campari Orange 0,2 l; coffee 0,2 l; espresso 3 cl; cappuccino 0,2 l; latte macchiato 0,3 l; tea 0,3 l; all longdrinks 0,3 l.
- [ ] **Server logs:** read the real Caddy config on the server (command in `docs/deployment.md`, step 1). The privacy policy says no access logs are kept, so the site block (and anything it imports) must have no `log` line. Also check how long error logs are kept (journald).
- [ ] **Hetzner:** who rents the server? Sign the data processing agreement (AVV). If it is not the owner, that person needs an AVV with the owner too.
- [ ] **Photo:** written consent of the person shown, and permission from the photographer.
- [ ] **E-mail:** make sure Antonio agrees that `petrillo1@web.de` is public, and send a test mail to it.
- [ ] **DAZN and other sport:** the DAZN subscription must be a business one that allows public screening. Same for every other source used for other sport. Check that the plan includes the Saturday conference and Sunday Bundesliga matches. DAZN alone does not carry every Bundesliga match.
- [ ] **Printed menu:** additives and allergen information.
- [ ] **Employees** on 31 Dec 2025, and **gaming or betting machines** in the bar: can add legal duties.
- [ ] **Legal check** of Impressum and Datenschutz by a qualified person (recommended).
- [ ] **Italian review** by someone who speaks it well.
- [ ] **Final check** on a phone and a computer.
- [ ] **Go live:** server setup in `docs/deployment.md`, then `NOINDEX = False` in `build.py`.

Later or optional: social media links; tram and bus lines after 13.12.2026; Champions League wording before 2027/28; the technical items in section 3 and the branch clean-up in section 4.

Details are below and in `docs/legal-audit.md`.

---

## 1. Information the site needs from you

Tick each item once the value is in the file.

### 1.1 Required before launch

| Done | What | Where (`data/site.json` unless noted) | Example / note |
|---|---|---|---|
| [x] | **Domain** | `site.domain` **and** `SITE_URL` in `build.py` | set: `https://cestlavie-frankfurt.de` (without www; www will redirect to it, see `docs/deployment.md`) |
| [x] | **Owner or company name** (Impressum) | `legal.owner_name` | set: Antonio Petrillo |
| [x] | **Trade register entry** | `legal.trade_register` | set to `false` on 2026-12-01 at your request: the line is removed. If the business is registered after all, it must be added back |
| [x] | **VAT ID** | `legal.vat_id` | `false` since 2026-12-01 (none yet). Add it if one is issued |
| [x] | **Hosting provider** (privacy policy) | `legal.hosting_provider` | set: Hetzner Online GmbH |
| [x] | **Wirtschafts-Identifikationsnummer** | `legal.economic_id` | `false` since 2026-12-01 (none known). Required in the Impressum as soon as one is issued |
| [x] | **Server facts** for the privacy policy | `legal.server_location`, `legal.server_logs` | set 2026-12-01: Germany, no access logs (from `docs/deployment.md`). **Check on the real server** before launch |
| [ ] | **Who rents the Hetzner server** (owner or someone else)? Sign the data processing agreement (AVV, Art. 28 GDPR) | Hetzner account → accounts.hetzner.com/account/dpa | if someone else runs the server for the bar, an AVV between the bar and that person is needed too |
| [ ] | **Number of employees** (on 31 Dec of last year) | report only | decides the consumer-arbitration notice (§ 36 VSBG, more than 10), accessibility law (BFSG) and the data protection officer (20+). See `docs/legal-audit.md` |
| [ ] | **Gaming machines or a sports-betting terminal** in the bar? | report only | if yes, the Impressum may need the permit authority; tell the developer |
| [x] | **E-mail address** | `contact.email` | set 2026-12-01: `petrillo1@web.de` |
| [x] | **Check the phone number** | `contact.phone`, `contact.whatsapp` | confirmed, WhatsApp on the same number |
| [x] | **Opening hours** | `hours.days` | set 2026-12-01: 13:00–02:00 every day, `hours.confirmed` = `true` |
| [x] | **Official name** | `name` | set: C'est la Vie Café & Sportsbar |

### 1.2 Photos

For the start the home page shows **only the big photo at the top**. The gallery and the "About us"
photo are switched off.

| Done | Photo | File | Size |
|---|---|---|---|
| [x] | Big photo at the top of the home page (bar with bartender and cocktails) | `hero-1600.webp`, `hero-960.webp` | in place, 1600 × 1200. Optional upgrade: a larger original, 2400 px wide or more |
| [ ] | Consent of the person in the big photo to publish it (get it before launch, best in writing) | | |
| [ ] | **Rights to the big photo**: who took it? Written permission to use it on the website and as preview image, and whether the photographer wants to be named | | copyright (UrhG); see `docs/legal-audit.md` |
| [x] | `assets/shank.jpeg` (original of the big photo) is kept on this computer only: ignored by git, so it is not on GitHub or the server. Back it up yourself | | |
| [x] | Unused pictures `hero-portrait.webp` and `hero.svg` deleted | | |
| [x] | Preview image for WhatsApp, Facebook etc. (made from the big photo; it shows the same person, so the consent must cover it) | `og-image.jpg` | 1200 × 630 |

- The big photo is cropped by the page, differently on phones and wide screens, so keep the subject in
  the centre. Text never lies on top of it. A red colour filter is added in the browser (the `--hero-`
  lines in `css/themes/eintracht.css`); the image files are not tinted. Use only photos you may
  publish, with the consent of people shown.
- To replace it: put the new photo in `assets/img/` in two sizes (1600 and 960 px wide) and tell the
  agent. The crop may need adjusting.
- The big photo always has its description. `images.photos_are_real` stays `false` while
  the switched-off photos are placeholders. It turns on the descriptions of the
  "About us" and gallery photos.

**Later (not needed for launch):** the "About us" photo (`about`, landscape, at least 1200 × 900) and
six gallery photos (`gallery-1` … `gallery-6`, square, at least 800 × 800). Add the files first, then
set `images.show_about_photo` or `images.show_gallery` to `true` in `data/site.json`.

### 1.3 Facts about the bar (`venue`)

Until these are filled in, the site simply does not mention them.

| Done | Question | Where | Answer format |
|---|---|---|---|
| [x] | How many **screens**? | `venue.screens` | set: 2 |
| [x] | How many **seats**? | `venue.seats` | set: 30 |
| [x] | Which **TV subscriptions**? | `venue.subscriptions` | set: DAZN |
| [x] | Do you take **reservations**? | `venue.accepts_reservations` | set: yes |
| [x] | If yes: **how** do guests reserve? | `venue.reservation_how` | set: by phone |
| [x] | **How do guests choose the music?** | `venue.music_choice_how` | set: ask at the bar |
| [x] | **Price range** | `venue.price_range` | set: `€` (suggested by the AI from limited price data; change if wrong) |
| [x] | Check the **sports list** (`sports.items`) | `sports.items`, then `sports.confirmed` to `true` | confirmed: football, basketball, Champions League, Bundesliga, internationals and major tournaments. Check that DAZN covers what the site promises |
| [x] | **Sport texts** | `sport1`–`sport4` in `data/i18n.json` | 2026-12-01: DAZN is the subscription, other sport is shown too. Bundesliga and Champions League texts name DAZN only |
| [ ] | **Public screening rights** (before launch): are the TV subscriptions allowed for showing in a bar? | with the provider | not checked |
| [ ] | **Champions League from 2027/28**: media reports say DAZN loses the rights (Paramount+ and Amazon from 2027/28); today Amazon also has the Tuesday top game | `sport3`, ticker in `build.py` | reword before summer 2027 unless the bar has the new services. Source status in `docs/legal-audit.md` |
| [x] | Check the **four events** | `events.items` | confirmed: all four happen occasionally, no drink specials or prizes |
| [ ] | Optional: **more details per event** (day, time, price, prizes) | `events.items[].more` | de/en/it; the event card then opens to show the text |

### 1.4 Drinks menu (`data/drinks.json`)

| Done | What | Note |
|---|---|---|
| [ ] | **Legal check: food additives.** The footnote numbers 1–14 from the printed menu were removed at the owner's request. Ask whether the website menu must still declare additives (German law) | old numbers are in git history. Audit 2026-11-28: the menu in the bar must declare additives and allergens; the website (no online ordering) most likely not. Proposed: a one-line note under the menu, see `docs/legal-audit.md` |
| [ ] | **Real drink sizes** | the sizes of aperitifs, hot drinks and longdrinks are placeholders (list at the top). Wrong sizes next to prices can be misleading (UWG/PAngV) |
| [x] | **Prices** | confirmed (sizes: see the row above) |
| [ ] | Check the **English and Italian drink names** and cocktail ingredients | |

### 1.5 Matches (`data/schedule.json`)

**The schedule is hidden for now** (`SHOW_SCHEDULE = False` in `build.py`). The code and data are kept. To bring it back: set it to `True`, and in `.github/workflows/deploy.yml` add `spielplan` to `GENERATED` and set `MIN_PAGES` to `15`. Not needed for launch while hidden.

One entry per match you show. Past matches are hidden 3 hours after kick-off, but only when the site is rebuilt. Once deployment is switched on, GitHub rebuilds the site every day and on every change to `main`.

```json
{
  "id": "bvb-fcb-2027-02-06",
  "competition": "Bundesliga",
  "home": "Borussia Dortmund",
  "away": "Bayern München",
  "start": "2027-02-06T15:30:00+01:00",
  "note": { "de": "", "en": "", "it": "" }
}
```

- [ ] Delete the three example matches.
- [ ] Add the upcoming matches.
- [ ] Keep the list up to date (for example once a week).

### 1.6 Location (`local`)

| Done | What | Where | Now |
|---|---|---|---|
| [x] | **Map position** | `geo.lat`, `geo.lng` | set from the OpenStreetMap entry for the bar |
| [ ] | **Public transport**: check the line numbers again **after the timetable change on 13.12.2026** (also whether tram 20 stops at DFB-Campus regularly) | `local.public_transport` | from OpenStreetMap: DFB-Campus 21/61, Triftstraße 12/19, Schwarzwaldstraße 15 |
| [x] | **Walking time from the stadium** | `local.walk_from_stadium` | about 2 km, 25-30 minutes (map route) |
| [x] | **Nearby places** | `local.nearby_places` | DFB-Campus 0.3 km, Uniklinik 1.2 km, Deutsche Bank Park 1.7 km (straight line) |

### 1.7 Social media

| Done | What | Where | Note |
|---|---|---|---|
| [ ] | Instagram link | `social.instagram.url` | the handle is now `01744800000`, which looks like a phone number. Correct it too. |
| [ ] | Facebook link and page name | `social.facebook.url`, `.handle` | |
| [ ] | TikTok link and handle | `social.tiktok.url`, `.handle` | |
| [ ] | Google Business Profile: same name, address, hours and phone as the site | on Google | |

---

## 2. Before going live

- [ ] **Legal check**: have the Impressum and Datenschutz (and their English and Italian versions) checked by someone qualified. The German texts are the binding ones. The audit of 2026-11-28 (`docs/legal-audit.md`) lists what a lawyer should look at.
- [ ] **Legal placeholders**: every "[wird ergänzt: …]" on the legal pages must be filled (or the line set to `false`). `python3 build.py` stops with an error while one is left and `NOINDEX = False`.
- [ ] **Italian review**: a native speaker should read every Italian text. They were written by the AI and not checked by a person: the `"it"` blocks in `data/i18n.json`, `data/site.json` and `data/drinks.json`.
- [ ] **Final check** (again after the changes of 2026-11-28) of the finished site on a computer and a phone (no automated tests, by your choice). Checked in a headless browser on 2026-11-26; the layout and photo viewer with the photo switches on are still unchecked.
- [ ] **Deployment**: the server, HTTPS and the domain are ready. Do the one-time setup in `docs/deployment.md` (steps 1–5), then go live (step 6).
- [ ] **Search engines**: set `NOINDEX = False` in `build.py` (while it is `True`, every page tells search engines not to index it). Leave `robots.txt` as it is.
- [x] **Old Eintracht page** (`/eintracht/`, `/en/eintracht/`, `/it/eintracht/`) removed. If an older version with these pages was ever online, redirect the three addresses (301) to the schedule page.
- [ ] After launch: add the site to Google Search Console and keep the Google Business Profile in sync.

## 3. Open technical work (from the audit of 2026-11-28)

Set up later:

- [ ] **Browser caching:** add `Cache-Control "no-cache"` to the `header` block of the Caddy config in `docs/deployment.md` (and on the server), so returning visitors get updates. Do it at go-live (step 6).
- [ ] **Run the site check before upload:** add a step to `.github/workflows/deploy.yml` that serves the build and runs `check_site.py`. Fix the "todo" false alarm below first.

Nice to have:

- [ ] `check_site.py` rejects any page containing "todo", which also matches the Italian word "metodo". Match whole words only.
- [ ] Delete the unused colour themes (`css/palette.css` and every file in `css/themes/` except `eintracht.css`) and update the comments that mention them. They are uploaded to the server.
- [ ] Update `README.md`: it calls the images placeholders and lists the hidden schedule page as generated. Delete the outdated AI prompt.
- [ ] Delete the unused texts `ogDescription`, `navVisit`, `navContact`, `faqNav` in `data/i18n.json` (all three languages).
- [ ] Add a "page not found" page and point the web server to it.
- [ ] Map notice on the contact page (`mapText`): add a link to the privacy policy (section 4) next to "Karte laden" (from the legal audit; texts in all three languages).

## 4. Repository clean-up

- [x] `drinks-menu-merge` merged into `main`.
- [ ] Delete the old branches on GitHub that are already in `main`: `design-eintracht`, `drinks-menu-merge`, `final-redesign`, `light-tema-jaka-akcenat`, `nav-page-links`, `seo-music-beer-nearby`.
- [ ] Decide what happens with the branches that are not in `main` (`design-pub`, `design-neon`, `design-modern`, `design-editorial`, `redesign`, `theme-italy`, `theme-neon`, `theme-ocean`, `theme-sunset`): keep, delete or reuse parts. The red, black and white matchday design on `main` is the chosen one.

## 5. Tips

- Preview the site locally: `cd /home/l/projects/CLV_site && python3 -m http.server 8765 --bind 127.0.0.1`, then open http://127.0.0.1:8765.
- `python3 build.py` after every change in `data/`. Never edit the generated `.html` files by hand.
- Design branches and their status are described in the Claude project memory (`design-catalog.md`, `design-variations-plan.md`).
