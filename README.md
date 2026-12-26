# Mahi Physiotherapy Clinic

- **Doctor:** Dr. Ranjeet Choudhary, DPT, BPT, MIAP (formerly Maxwell Hospital, Ghaziabad and Savitri Hospital, Gorakhpur)
- **Category:** Physiotherapy, Neuro & Ortho Care
- **Status:** Full landing page demo (header, hero with word rotator and "Where does it hurt?" body map, Neuro vs Ortho care, painkillers vs physio comparison, doctor profile, bilingual fee list, find us + WhatsApp booking, full footer with links, treatments, contact and hours)
- **Fonts:** Urbanist (headings) / Onest (body) / Mukta (Hindi), Google Fonts
- **Colors:** Midnight #0f1a2e, violet #6d5dfc, fresh lime #d9f99d, off-white #f6f7f4
- **Note:** Real client. Details read from the clinic's sign board.

## Tech

Single `index.html` using Tailwind CSS (browser CDN), Google Fonts, Lucide icons and GSAP 3 (cdnjs). No build step.

Animations: word rotator (02), interactive body map, us vs them (11), click → success (12), soft fade-ups. All play once and are skipped for reduced motion. Fixed glowing call + WhatsApp buttons bottom right.

## Confirm with the client before launch

- Address (currently a Lucknow placeholder: Aliganj, Lucknow 226024)
- Phone / WhatsApp: +91 99308 70979 (TechFami demo number for now; the clinic board number is 94152 03813)
- Email: currently TechFami's demo email (info@techfami.com)
- All fees in the fee list (placeholders)
- "Free treatment for children": read from the board, confirm exact wording and conditions
- Doctor's photo: currently a free Unsplash demo photo ([Usman Yousaf](https://unsplash.com/photos/pTrhfmj2jDA), Unsplash License), loaded from images.unsplash.com. Replace with Dr. Ranjeet's real photo before launch
- Opening days (the page says every day, 10 AM – 8 PM)

## Images

`images/clinic-board.jpg`: the clinic's own sign board photo. The street photo the client sent was not used, as it looks like a Google Street View capture.

## Preview locally

```bash
python3 -m http.server 8000
```

## Deploy

This folder is a complete static site: Netlify, Vercel, Cloudflare Pages, Hostinger or GitHub Pages.
