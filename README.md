# rtcfoundry.com

Static site for **rtcfoundry.com** — RTC Foundry studio landing page, privacy policy, and support page for *Road to Commit Softball* and future RTC Foundry titles.

## Pages

- `index.html` — home page: the game and the studio
- `privacy.html` — privacy policy (linked from the App Store listing and from inside the game)
- `support.html` — support page (linked from the App Store listing and from inside the game)
- `assets/` — the one stylesheet, the fonts and the art. Everything the pages load is served from this site.

## Rules for this site

The game's privacy policy promises no accounts, no ads, no analytics and no tracking. The site keeps the same promise:

- No scripts, no cookies, no forms.
- No requests to any other company: no hosted fonts, no analytics, no embeds.
- When `privacy.html` changes, change its "Effective" date in the same commit.

## Local preview

Plain static HTML — no build step. Preview locally with any static server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deployment

Auto-deploys to **AWS Amplify Hosting** on push to `main`. Amplify is connected to this repo and serves `rtcfoundry.com` (and `www.rtcfoundry.com`) via Route 53. A push to any other branch does not change the live site.

Required URLs that must remain stable for App Store compliance:

- `https://rtcfoundry.com/privacy.html`
- `https://rtcfoundry.com/support.html`

The game's Settings screen links to both. If these files are ever renamed, update the App Store Connect listing and the Settings links in the game.

## Email

`support@rtcfoundry.com` is the contact address on every page and the feedback address for beta testing. The domain's mail records point at ImprovMX, a forwarding service (checked 2026-12-01). Send a test message to the address before each beta goes out.

## TODOs

- [ ] Add the "Send beta report" paragraph to `privacy.html` before Beta 2.
- [ ] Update `privacy.html` before any version that adds purchases, accounts or online play.
- [ ] Add real screenshots of the game to `index.html` once they exist.

## Fonts

Rubik and Inter, both under the SIL Open Font License 1.1. See `assets/fonts/LICENSE.txt`.

## License

No license file (intentionally — content is not open-source). All rights reserved by RTC Foundry. The fonts keep their own license, above.
