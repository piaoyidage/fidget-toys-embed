# Fidget Toys Embed

A dependency-free example for adding a little browser-playable fidget toy to a website, classroom resource, personal start page, or break-time dashboard.

The examples link to the public games on [Fidget Toys](https://fidgettoys.online/), a collection of interactive virtual fidget toys. No account or download is required for basic play.

## Try the example

Open `index.html` locally or serve this directory with any static web server. Choose one of four toys, then press **Load toy**. The remote iframe is only created after that click. A normal link to the game is always available if your browser or website blocks framing.

## Use a direct link

For the smallest integration, use an ordinary link to a game:

```html
<a href="https://fidgettoys.online/water-ripple">Take a water-ripple break</a>
```

## Embed the public game page

You can also embed the full game page with a responsive iframe. This loads the real website, including its navigation and content; it is not a standalone offline game or an official SDK.

```html
<iframe
  title="Water Ripple game on Fidget Toys"
  src="https://fidgettoys.online/water-ripple"
  loading="lazy"
  allow="fullscreen"
  referrerpolicy="strict-origin-when-cross-origin"
  style="width:100%;height:min(760px,85vh);border:0;border-radius:16px"
></iframe>
```

For a privacy-conscious option, use the click-to-load pattern in `index.html` instead of loading the iframe immediately. Once loaded, the hosted site may use its own settings, cookies or consent interface. See its [Privacy Policy](https://fidgettoys.online/privacy).

## Free browser toys to try

- [Water Ripple](https://fidgettoys.online/water-ripple) — tap and swirl a quiet pond.
- [Fidget Spinner](https://fidgettoys.online/fidget-spinner) — flick, spin, and brake.
- [Virtual Bubble Wrap](https://fidgettoys.online/pop-the-bubbles) — pop bubbles one at a time or swipe.
- [Rainbow Sand Slicing](https://fidgettoys.online/rainbow-sand-slicing) — move a blade through colored sand.

This repository contains integration examples only; the hosted games and their assets are not included or relicensed. Use the game links respectfully and do not imply that an embedded game belongs to your own website.

## Local game-only preview

During development the dedicated `/embed/<slug>` routes run at `http://127.0.0.1:4180`. With this sample served at `http://127.0.0.1:4177`, open `http://127.0.0.1:4177/?local=1` to test the compact player before the public routes are released. The normal example still uses the live game pages until the dedicated routes are deployed.
