# Deploy Guide — I Knead It Bakery

## Stack

Plain HTML / CSS / JS static site — no build step required.  
Host: **Netlify** | DNS: **Cloudflare** | Domain: `ikneaditbakery.com`

---

## Step 1 — Connect the repo to Netlify

1. Log in at [app.netlify.com](https://app.netlify.com)
2. **Add new site → Import an existing project → GitHub**
3. Authorize Netlify to access your GitHub account, then select the `i-knead-it-bakery` repo
4. Build settings (already set in `netlify.toml`, but confirm):
   - **Build command:** *(leave blank)*
   - **Publish directory:** `.`
5. Click **Deploy site**

Netlify assigns a temporary subdomain (e.g. `radiant-eclair-abc123.netlify.app`) — the site is live there immediately.

---

## Step 2 — Add the custom domain in Netlify

1. In the Netlify site dashboard → **Domain management → Add a domain**
2. Type `ikneaditbakery.com` and click **Verify** → **Add domain**
3. Also add `www.ikneaditbakery.com` (Netlify can redirect www → apex automatically)
4. Netlify will display the DNS values you need to add in Cloudflare — copy them

---

## Step 3 — Configure DNS in Cloudflare

> ⚠️ **Critical:** Set records to **DNS only (grey cloud)** — NOT proxied (orange cloud).  
> Cloudflare's proxy intercepts TLS handshakes, which prevents Netlify from issuing  
> its own Let's Encrypt certificate. Once Netlify's SSL is active you *may* re-enable  
> the proxy (see Step 5), but it's simpler to leave it off.

1. Log in to [dash.cloudflare.com](https://dash.cloudflare.com) → select `ikneaditbakery.com`
2. Go to **DNS → Records**
3. **Delete** any existing placeholder A records (Cloudflare's default IPs like `192.0.2.1`)
4. Add the records Netlify provided. Typically:

   | Type  | Name | Value / Target          | Proxy    |
   |-------|------|-------------------------|----------|
   | A     | @    | 75.2.60.5 *(Netlify IP)*| DNS only |
   | CNAME | www  | *.netlify.app address   | DNS only |

   *(Netlify's exact values may differ — use what the dashboard shows, not this table)*

5. Set **Proxy status → DNS only (grey cloud)** for each record

DNS propagation takes a few minutes to a couple of hours.

---

## Step 4 — Provision SSL on Netlify

Once DNS propagates, Netlify automatically issues a free Let's Encrypt certificate.  
Monitor progress: **Site dashboard → Domain management → HTTPS**

The site is ready when you see **"Your site has HTTPS enabled"**.

---

## Step 5 — (Optional) Re-enable Cloudflare proxy

After Netlify's SSL certificate is active and verified:

- You *can* flip records back to orange-cloud (proxied) to gain Cloudflare's CDN, DDoS protection, and analytics
- If you do, change the Cloudflare SSL mode to **Full (strict)**:  
  **SSL/TLS → Overview → Full (strict)**
- "Flexible" mode will cause redirect loops — don't use it with Netlify

For a low-traffic launch, leaving it as DNS-only is completely fine.

---

## Netlify Forms

The contact form is wired with `data-netlify="true"`. **No additional setup needed.**  
Netlify detects it at deploy time and creates a "contact" form in the dashboard.

- **View submissions:** Dashboard → **Forms → contact**
- **Email notifications:** Dashboard → **Forms → contact → Form notifications**  
  Add Stephanie's email to get a notification on every submission.

---

## Updating the Site

Push commits to the branch connected in Netlify (usually `main`).  
Netlify auto-deploys on every push — no manual steps needed.

---

## Pre-Launch Checklist

### Content & copy
- [ ] Verify Instagram handle `@ikneaditbakery` is the live account handle
- [ ] Add actual phone/text number (replace placeholder in contact sidebar)
- [ ] Review all copy — flavors, lead times, deposit policy, payment methods
- [ ] **⚠️ Legal — Cottage Food disclosure:** Confirm exact required wording with Riverside County (or your county) Environmental Health before going live. The footer currently uses a common formulation that must be verified — do not ship with placeholder text.

### Images (swap in before launch)
- [ ] `images/hero.jpg` — Full-width hero photo (recommend 1920×1080px, warm natural light)
  - After adding, uncomment `background-image` in `.hero-bg` in `css/styles.css`
- [ ] `images/about-stephanie.jpg` — Photo for the About section (portrait/square crop)
- [ ] `images/custom-cakes.jpg` — Menu card photo
- [ ] `images/cookies-treats.jpg` — Menu card photo
- [ ] `images/seasonal.jpg` — Menu card photo
- [ ] `images/og-image.jpg` — Social preview image (1200×630px, used in OG/Twitter meta)
- Replace `<div class="image-placeholder …">` markup in `index.html` with `<picture>` / `<img>` tags (see the HTML comments)

### Technical
- [ ] Test contact form end-to-end in production (Netlify Forms only works on the deployed site, not locally)
- [ ] Set up form email notifications in Netlify dashboard
- [ ] Run Lighthouse audit (target 90+ on Performance, Accessibility, Best Practices, SEO)
- [ ] Test on iOS Safari and Android Chrome
- [ ] Confirm SSL certificate is active post-DNS setup
