# Northampton Laundry Redesign

Build a single-page static website (plain HTML/CSS/JS — no frameworks) for Masonic Street Laundromat.

## Design Direction: Modern Retro
Think 1950s-60s laundromat aesthetic modernized — warm cream/yellow tones, retro typography (use Google Fonts like "Playfair Display" for headers, "Inter" for body), rounded corners, subtle shadows, maybe a pastel color palette with the original yellow (#FFF9AA) as an accent. Clean layout with generous whitespace. Think "if a hipster redesigned a 1960s laundromat brochure as a website."

## Structure
Single page with smooth-scroll sections:
1. **Hero** — Big "MASONIC STREET LAUNDROMAT" header with tagline, the 3 photos in a nice grid
2. **About** — Coin & Credit Card operated, 18 Masonic Street, downtown Northampton MA 01060
3. **Hours & Location** — 6:00 AM to 9:30 PM Daily, OPEN every day including ALL HOLIDAYS, near Pulaski Park, next to Kestrel Gifts and Packards, near Woodstar Cafe, large public parking lot across the street
4. **Machines & Services** — LG Triple Load Large Washers (400G spin), Speed Queen front loaders, ADC Gas Dryers, PayRange App for credit card + coin payment, 10 Brand New Large Capacity triple load machines for Comforters and Big Loads, laundry detergent vending, drink/snack vending, FREE WiFi
5. **Pricing** — Speed Queen front load: $5.25, Large triple load: $9.75 (25% discount vs single), Drying: $0.25 per 4 minutes
6. **Contact** — info@northamptonlaundry.com, Operated by Northampton Laundry L.L.C.

## Assets
Images are in `public/images/`:
- `outside.jpg` — exterior shot
- `washers.jpg` — washing machines
- `dryers.jpg` — dryers

## Requirements
- Responsive (mobile-first)
- Sticky nav with smooth scroll
- All content from the original site preserved
- `index.html` in root directory
- CSS can be inline or separate file
- NO build step — just static files ready to deploy
- Add a subtle retro pattern or texture via CSS (no external images needed)
