# CLAUDE.md — Srijoni Website Project Memory

> **IMPORTANT FOR CLAUDE:** Read this file at the start of every session or when resuming after a break. Update the "Current Status" and "Task Log" sections after completing any work.

---

## Project Overview

**Website:** Srijoni Cultural Society — single-page website for a Bengali cultural association.
**Primary purpose:** Showcase Durga Puja celebrations, social/CSR activities, enable membership sign-ups, and accept donations.
**File location:** `/Users/ayushbhatti/Desktop/Ayush_work/Srijoni/index.html`

---

## Client

- **Name:** Amardeep (last name unknown)
- **Role:** Representative / decision-maker for Srijoni Cultural Society
- **Developer:** Ayush (Ash) Bhatti — ayushvb99@gmail.com
- **Communication style:** Non-technical; may over-request features, open to developer guidance on feasibility.
- **Point of contact for content:** Amardeep; a person named Surojit previously managed the domain.

---

## Design System

| Token | Value |
|---|---|
| `--gold` | `#C8922A` |
| `--deep-red` | `#8B1A1A` |
| `--saffron` | `#E8650A` |
| `--cream` | `#FDF6E3` |
| `--dark` | `#1A0A00` |
| `--text-dark` | `#2C1810` |
| `--text-muted` | `#6B4423` |
| Body bg | `#0D0500` (near-black brown) |

**Fonts:**
- `Playfair Display` — headings, logo, quotes (serif, italic)
- `Inter` — body, labels, UI (sans-serif)

**Aesthetic:** Dark, luxurious, warm gold tones. Subtle animations. Cultural/devotional feel.

---

## Required Website Sections (from Amardeep's brief)

### a. Hero Section
- [x] Strong visual (canvas particle animation; video background slot ready)
- [x] Video placeholder (client to supply footage of Bengali culture, Durga Puja, Tagore, cuisine, CSR)
- [x] CTA: "Know More" → scrolls to #about
- [x] CTA: "Become a Member" → scrolls to #join

### b. Navigation Tabs
- [x] About Us
- [x] Puja
- [x] Social Activities
- [x] Gallery
- [x] Sponsors
- [x] Join Us
- [x] Contact Us
- [x] Donate (button style)

### c. About Us
- [x] Brief intro to Srijoni Cultural Society
- [x] "President's Message" button → floating modal/popup

### d. Puja Section
- [x] What is Durga Puja?
- [x] Significance & Prominence (Mahalaya, Navaratri, Dashami)
- [x] The Most Sacred Days (existing timeline)
- [x] Key Attractions
- [x] **Durga Puja 2026** dedicated sub-section:
  - [x] Invitation
  - [x] Puja Schedule
  - [x] Key Attractions
  - [x] Cultural Programme
  - [x] Venue Map & Location (Google Maps embed placeholder)

### e. Social Activities
- [x] Brief community intro
- [x] Activity cards: Rabindra Jayanti, Blanket Drive, Cloth Distribution Drive, Mahalaya Ceremony

### f. Gallery
- [x] Tab 1: Durga Puja Events
- [x] Tab 2: Social & Community Activities

### g. Sponsors
- [x] Sponsor logo grid (placeholder cards, real logos to be added)

### h. Join Us
- [x] Full membership/volunteer registration form (name, email, phone, city, type)

### i. Contact Us
- [x] Address, phone, email, social links
- [x] Map embed placeholder

### j. Donate
- [x] Dedicated donate section with UPI/bank placeholder

### k. Footer
- [x] Social media links
- [x] Quick links (all major nav tabs)
- [x] Privacy Policy (modal placeholder)
- [x] Refund Policy (modal placeholder)
- [x] Terms & Conditions (modal placeholder)
- [x] Contact details
- [x] FAQ section (accordion)
- [x] Society Registration Number (placeholder — get from Amardeep)
- [x] Darpan Registration Number (placeholder — get from Amardeep)

---

## Technical Requirements

- [x] Fully mobile responsive (hamburger menu)
- [x] Scroll animations (Intersection Observer)
- [x] SEO meta tags (title, description, keywords, OG, Twitter Card)
- [x] JSON-LD structured data (AEO/GEO)
- [x] Proper heading hierarchy (H1 → H2 → H3)
- [x] Alt text on all images
- [ ] Favicon (needs artwork from client)
- [ ] Sitemap (to be generated when domain is finalized)
- [ ] Payment gateway integration (future scope)

---

## Pending / Awaiting from Client

1. **President's name and message** (placeholder text in modal — real name/message needed)
2. **Cultural programme details** — performers, timings, event names for Puja 2026 (Amardeep said he'll share later)
3. **Gallery photos** — Puja events + social activity photos (not yet received)
4. **Sponsor logos** — Amardeep said "enclosed" but not received yet
5. **Favicon artwork** — Amardeep said "shared" but not received yet
6. **UPI ID** for donations (bank details filled in but UPI missing)
7. **Domain situation** — clarify current host, discuss GoDaddy transfer
8. **Microsoft 365 email** — purchase after domain transfer is done
9. **Community stats** — years active, number of members (currently using placeholder numbers)

## Confirmed / Filled In

- ✅ Video: `assets/hero-video.mp4`
- ✅ Society Reg. No.: GBN/04523.2019-2020
- ✅ Darpan Reg. No.: UP/2023/0373568
- ✅ Venue: Gaur Grandeur Park, Sector 119, Noida
- ✅ Google Maps: https://maps.app.goo.gl/ZNeue7AoT9q7Q8fa7 (embedded)
- ✅ Puja 2026 dates: 16 Oct (Shashthi) – 20 Oct (Dashami), Visarjan 21 Oct
- ✅ Phone: +91 9810998868
- ✅ Email: connect@srijoni.org
- ✅ Facebook: https://www.facebook.com/durgapujanoida119
- ✅ Instagram: https://www.instagram.com/srijoni119
- ✅ WhatsApp: https://chat.whatsapp.com/DPyZF0YP4DxDrWh6P9FtNd
- ✅ YouTube: https://www.youtube.com/@teamsrijoni300
- ✅ Bank: Srijoni Cultural Society, A/c 250601001734, IFSC ICIC0002506 (ICICI Bank)

---

## Domain & Email Notes

- Domain was purchased by "Surojit" (unknown platform); cPanel access is complicated.
- Amardeep asked about transferring to GoDaddy — this is reasonable, but:
  - Need to get EPP/auth code from current registrar
  - Wait for domain unlock period
  - Transfer can take 5–7 days
- Microsoft 365 custom email should be set up AFTER domain transfer is complete.

---

## Task Log

| Date | Task | Status |
|---|---|---|
| 2026-06-22 | Read client brief from Amardeep | ✅ Done |
| 2026-06-22 | Created CLAUDE.md project memory | ✅ Done |
| 2026-06-22 | Expanded index.html with full site structure | ✅ Done |
| 2026-07-04 | Filled in client-provided details (reg numbers, venue, dates, contacts, socials, bank) | ✅ Done |

---

## Where We Left Off

**Last session (2026-06-22):** Built out the full expanded single-page website from the initial skeleton. All sections are now stubbed out with placeholder content. Next steps are to get real content from Amardeep (see "Pending" list above) and fill in the placeholders.

**Next priorities:**
1. Get registration numbers, president's name/message, and venue details from Amardeep
2. Add real gallery photos when available
3. Set up domain transfer and email
4. Eventually: payment gateway for donations and membership
