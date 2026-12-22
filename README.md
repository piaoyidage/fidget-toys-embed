# Fidget Toys Embed

A dependency-free integration example for adding a little browser-playable fidget toy to a website, classroom resource, personal start page, or break-time dashboard.

**Current status:** [Fidget Toys](https://fidgettoys.online/) game pages are publicly available. The dedicated, game-only embed player and official embed catalog at `https://fidgettoys.online/embed` are still in development. The live game pages and ordinary links work independently of that release.

## Try the example

Open `index.html` in a browser, or serve the directory with a static web server:

```sh
python3 -m http.server 4177 --bind 127.0.0.1
```

Open [localhost:4177](http://127.0.0.1:4177/). Pick a toy and press **Load toy**. In public mode the example attempts to frame the full live game page; your browser or site may restrict framing. **Open full game** always provides a direct link. The dropdown is a snapshot of the current games for this local demo, not a separately maintained official catalog.

## Integrate today with a link

```html
<a href="https://fidgettoys.online/water-ripple">
  Take a water-ripple break with Fidget Toys
</a>
```

Browse [Fidget Toys](https://fidgettoys.online/) for playable games. Basic play does not require a download or account.

## Responsive embed (planned, not yet live)

After the compact player is released, the canonical game-only URL will be `https://fidgettoys.online/embed/<slug>`. The official embed catalog will let you select a game and copy the matching code. Until that release, use the direct link above instead of deploying the following example.

```html
<iframe
  src="https://fidgettoys.online/embed/water-ripple"
  title="Water Ripple · Fidget Toys"
  width="100%"
  height="460"
  style="border:0;max-width:100%;"
  loading="lazy"
></iframe>
```

- Use the official game's slug in the URL and its name in the accessible iframe title.
- The builder defaults to responsive full width and 460px height. Choose a fixed width of 320, 480, 640, or 800px if appropriate; the max-width style prevents overflow. Available height presets are 360, 460, and 600px, with custom heights from 360 to 900px.
- The builder's fullscreen control is for inspecting the game preview only. It is not included in the copied iframe and does not require any fullscreen permission in your embed.
- If your site uses a Content Security Policy, allow `https://fidgettoys.online` in the appropriate `frame-src` directive.

### Optional manual fallback link

The official builder copies only the iframe. The embedded player has its own visible attribution. You can separately add this link if you want a fallback for visitors who cannot load the iframe:

```html
<a href="https://fidgettoys.online/water-ripple" rel="nofollow">Play on Fidget Toys</a>
```

## Privacy and attribution

The demo creates no remote iframe until **Load toy** is pressed and removes it when **Close toy** is pressed. Once loaded, the hosted game site may use its own settings, cookies, or consent interface; see the [Privacy Policy](https://fidgettoys.online/privacy). Embedded games should remain visibly attributed to Fidget Toys.

This repository contains integration examples only. The hosted games and their assets are not included or relicensed.

## Local game-only preview (for development)

When a developer has the separate compact player running at `http://127.0.0.1:3194`, serve this example on port 4177 as shown above and open [localhost:4177/?local=1](http://127.0.0.1:4177/?local=1). The demo then loads local `/embed/<slug>` routes, without changing the ordinary fallback links to the public game pages. Local mode is only enabled on localhost and 127.0.0.1.

The compact player source is not included in this repository, so a separately running player is required for this development preview.
