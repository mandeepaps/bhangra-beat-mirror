# Bhangra Beat Mirror

Webcam tracks your arms and shoulders; moves trigger dhol and chimta sounds with colour bursts, and you can record a 10-second clip.

**Live:** https://bhangra.itsmandeep.in

## Structure

- `public/` - the site (static files served by Workers Static Assets)
- `wrangler.jsonc` - Cloudflare Workers config

## Run and deploy

```bash
npx wrangler dev      # local preview
npx wrangler deploy   # deploy to Cloudflare
```

## Source note

This repository was exported from the live deployment on 2 December 2026. Front-end files are the exact files served at the live URL; `wrangler.jsonc` was reconstructed, so confirm its settings before redeploying.

---

Built by **Mandeep Singh** - [itsmandeep.in](https://itsmandeep.in) · [lab.itsmandeep.in](https://lab.itsmandeep.in) · [Instagram](https://instagram.com/itsmandeep.in)
