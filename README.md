# Shree Jagannath Temple Canada — PWA

Festival calendar app. Installable on phones, works offline.

## Files
- index.html — the app
- events.json — festival list (edit this to add/change events)
- sw.js — offline service worker
- manifest.webmanifest, icon.svg, icon-192.png, icon-512.png — install metadata and icons

## Adding an event
Add an entry to events.json:
{"id":"unique-id","name":"Name","odia":"ଓଡ଼ିଆ ନାମ","start":"2027-11-13","end":"2027-11-14","cat":"jagannath|festival|sankranti","desc":"Short description"}
`end` is optional (multi-day events). After changing app files, bump CACHE in sw.js (sjtc-v1 -> sjtc-v2).

## Deploy
Any static HTTPS host works: Netlify (drag the folder), Vercel, GitHub Pages, Cloudflare Pages.

## Temple logo
Save the logo as `logo.png` (square, at least 512x512) in this folder. It replaces the wheel in the header automatically.
For home-screen icons, also replace icon-192.png and icon-512.png with the logo at those sizes.
