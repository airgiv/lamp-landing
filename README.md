# Lamp landing

Marketing site for **Lamp** — *the AI second brain living inside your repo.*

Live: [lamp-ruddy.vercel.app](https://lamp-ruddy.vercel.app)

## Stack

- Static HTML / CSS / vanilla JS
- Hero ping-pong video assembled with `ffmpeg` (forward + reverse concat → seamless loop)
- IntersectionObserver-driven reveal animations
- Scroll-driven warm-gold shine on muted headings
- Deployed on Vercel

## Structure

```
.
├── index.html              # Home
├── how-to-use/
│   └── index.html          # Article page
├── orb.mp4 / orb.webm      # Hero video (ping-pong loop)
├── orb.png                 # Poster / favicon
├── lamp.svg                # Wordmark
├── logos/                  # Integration icons (Gmail, Stripe, Wallet, Health, Zapier)
└── blog/                   # Article images
```

## Deploy

```bash
vercel --prod
```
