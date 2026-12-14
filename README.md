# Góc Phố · Saigon Street Culture & Music Festival

Ticket and festival website for **Góc Phố**, a student identity concept by Kiet Pham (BFA Graphic Design, University of Minnesota, GDES 3352).

> Not a real event. Nothing on this site is for sale. Checkout is a demo and stores nothing outside your browser.

**April 10–11, 2027 · NRG Stadium, Houston, TX**

## What's on the site

- **Hero**: the festival poster plus a scrolling strip of all 12 artist frames
- **Lineup**: Saturday *Street Beat* and Sunday *Alley Lights* set times, with the "Meet the street" artist frames and a full-size viewer
- **Poster & festival guide**: poster and four-panel accordion brochure mockups, with PDF downloads (poster, brochure, tickets, festival map, stadium map)
- **Tickets**: interactive NRG Stadium seat map with five tiers (Vỉa Hè, Hẻm, Ghế Nhựa, Ban Công, Sân Thượng), one-day or 2-day pass, up to 4 tickets per order
- **Ticket pop-up**: after checkout the designed SAT/SUN tickets pop up with the buyer's name, section and ticket number; tap to flip for the set times
- **Festival**: wayfinding map of NRG Park with clickable zones
- **Merch Market**: 9 products, plus a free sticker sheet with every ticket
- **Plan your visit & FAQ**: getting there, times, bags, accessibility, refunds

## Run it

It's a static site with no build step. Open `index.html` directly, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

To publish with GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

## Folder layout

```
index.html        the whole site (HTML, CSS, JS in one file)
img/              mockups, artist frames, poster, stickers, logos
tickets/          SAT and SUN ticket templates (front and back SVG)
files/            downloadable PDFs
fonts/            Barlow Condensed 700 (self-hosted for the tickets)
```

Fonts: Anton and Barlow (Google Fonts) and Barlow Condensed (self-hosted, SIL Open Font License).
