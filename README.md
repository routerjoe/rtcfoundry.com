# rtcfoundry.com

Static site for **rtcfoundry.com** — RTC Foundry studio landing page, privacy policy, and app support URLs for *Road to Commit Softball* and future RTC Foundry titles.

## Pages

- `index.html` — studio landing page
- `privacy.html` — privacy policy (linked from the App Store listing and from inside the app)
- `support.html` — support page (linked from the App Store listing and from inside the app)

## Local preview

Plain static HTML — no build step. Preview locally with any static server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deployment

Auto-deploys to **AWS Amplify Hosting** on push to `main`. Amplify is connected to this repo and serves `rtcfoundry.com` (and `www.rtcfoundry.com`) via Route 53.

Required URLs that must remain stable for App Store compliance:

- `https://rtcfoundry.com/privacy.html`
- `https://rtcfoundry.com/support.html`

If renaming or restructuring these files, update the App Store Connect listing and the in-app Settings → Support links in the rtc-softball repo (see `Sources/RTSoftballApp/Views/SettingsScreen.swift`).

## TODOs

- [ ] Set up `support@rtcfoundry.com` email forwarding to `nolanj@gmail.com` (used as the contact address on `support.html`). Use Route 53 + SES, Google Workspace, or a forwarding service like ImprovMX.
- [ ] Replace the placeholder copy on `index.html` with a real studio landing page after v1 ships.
- [ ] Add a favicon.ico when the RTC Foundry logo exists.

## License

No license file (intentionally — content is not open-source). All rights reserved by RTC Foundry.
