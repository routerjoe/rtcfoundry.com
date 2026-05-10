# Deployment runbook — rtcfoundry.com

How to deploy this static site to AWS Amplify Hosting and wire it to `rtcfoundry.com` via Route 53. One-time setup; subsequent updates are just `git push`.

**Estimated time:** 20–30 minutes, mostly waiting for SSL cert provisioning. Cost: free tier covers this site indefinitely (well under 1 GB transfer/month).

---

## Prerequisites

- AWS account with admin or Amplify + Route 53 + ACM permissions.
- `rtcfoundry.com` already registered in Route 53 (confirmed).
- This repo on GitHub at `https://github.com/routerjoe/rtcfoundry.com`, public, on `main`.

---

## Part 1 — Create the Amplify Hosting app

1. Open the AWS Console → **Amplify** → **Get started** under "Amplify Hosting" (or "Host your web app").
2. Choose **GitHub** as the source. Click **Continue**.
3. Authorize AWS Amplify to access GitHub if prompted. Grant access to the `routerjoe/rtcfoundry.com` repo specifically (not all repos).
4. Pick the repo: `routerjoe/rtcfoundry.com`. Branch: `main`. Click **Next**.
5. **App name:** `rtcfoundry-com` (or anything — internal label only).
6. **Build settings:** Amplify will auto-detect this as a static site with no build. Confirm the build spec looks like:

   ```yaml
   version: 1
   frontend:
     phases:
       build:
         commands: []
     artifacts:
       baseDirectory: /
       files:
         - '**/*'
     cache:
       paths: []
   ```

   If Amplify proposes a more complex spec (e.g., it guessed Node), replace it with the above. Click **Next**.
7. Review and click **Save and deploy**.
8. First deploy runs in 1–2 minutes. When it finishes, you'll have a URL like `https://main.d1abcdef123.amplifyapp.com`.
9. Click that URL — verify the landing page loads. Visit `/privacy.html` and `/support.html` — confirm they render.

If everything renders, the site is live on the Amplify-provided URL. Time to point your domain at it.

---

## Part 2 — Add custom domain rtcfoundry.com

1. In the Amplify app, left sidebar → **Hosting → Custom domains** → **Add domain**.
2. Domain selector shows your Route 53 domains. Pick `rtcfoundry.com`.
3. Configure subdomains:
   - `rtcfoundry.com` (root) → branch `main`
   - `www.rtcfoundry.com` → branch `main` (Amplify will redirect this to root automatically)
4. Click **Save**.

Amplify now does several things for you:
- Requests an SSL certificate from AWS Certificate Manager (ACM).
- Creates DNS validation records in Route 53 (because the domain lives there).
- Once validated, creates the actual A/CNAME records pointing to Amplify's CloudFront distribution.

This typically takes **10–25 minutes**. The Amplify console shows the status. You'll see phases:
- Domain ownership verification
- SSL certificate creation
- SSL configuration
- Activation

Make a coffee. Don't refresh the AWS console aggressively — it doesn't speed it up.

---

## Part 3 — Verify

When all phases show green:

1. Open `https://rtcfoundry.com` in a fresh browser tab (no cache). Should load the landing page.
2. Open `https://rtcfoundry.com/privacy.html`. Should load the privacy policy.
3. Open `https://rtcfoundry.com/support.html`. Should load the support page.
4. Confirm `https://www.rtcfoundry.com` redirects to `https://rtcfoundry.com` (or vice versa — either is fine, Amplify handles it).
5. Confirm the padlock icon shows a valid SSL certificate.

If you get a "site can't be reached" or DNS error, give it another 10 minutes — Route 53 propagation can lag the AWS console state.

---

## Part 4 — Future updates

After the initial setup, every push to `main` auto-deploys:

```bash
cd ~/Nextcloud/Projects/foundry.com
# edit files
git add .
git commit -m "Update support FAQ"
git push origin main
```

Amplify picks up the push within ~30 seconds, builds (no build step, just copies files), and deploys. Live in 1–2 minutes.

---

## Part 5 — Troubleshooting

**Domain stuck on "Pending verification" for >30 min.** Open Route 53, check that the validation CNAME records Amplify created actually exist in the hosted zone. If they're missing, delete the domain in Amplify and re-add it.

**`/privacy` (no `.html`) returns 404.** Expected — current setup uses `.html` extensions. To enable extensionless URLs later, add an Amplify rewrite rule (Hosting → Rewrites and redirects):
- Source: `/privacy`, Target: `/privacy.html`, Type: `200 (Rewrite)`
- Source: `/support`, Target: `/support.html`, Type: `200 (Rewrite)`

Not needed for v1 launch — Apple accepts `.html` URLs.

**Build fails with "no artifacts."** The build spec didn't get saved correctly. In Amplify console → App settings → Build settings, paste the YAML from Part 1 step 6 and save.

**SSL cert stuck in "Pending."** ACM validation can take up to an hour in rare cases. If it's been 2+ hours, delete and re-add the domain in Amplify.

---

## Cost

- Amplify Hosting: free tier includes 5 GB stored, 15 GB served per month, 1000 build minutes. This site uses <1 MB stored, will serve <1 GB/month. Effectively free.
- Route 53: ~$0.50/month for the hosted zone, regardless of traffic.
- ACM SSL cert: free.

Total: ~$0.50/month for the domain hosted zone. Effectively at-cost.

---

## After it's live — App Store Connect

When you submit to the App Store, paste these into App Store Connect:

- **Privacy Policy URL:** `https://rtcfoundry.com/privacy.html`
- **Support URL:** `https://rtcfoundry.com/support.html`

And update the in-app links in `Sources/RTSoftballApp/Views/SettingsScreen.swift` (currently pointing to `example.com` placeholders) before the Sprint 7 App Store assets pass.
