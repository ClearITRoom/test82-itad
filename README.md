# Test 82 ITAD website

Plain HTML and CSS. No build step. Cloudflare Pages serves these files as they are.

## Pages
- `index.html` home, `services.html`, `businesses.html`, `schools.html`
- `quote.html` quote form, `thanks.html` after submit, `privacy.html`, `404.html`
- `styles.css` all styling, `favicon.svg`, `robots.txt`, `sitemap.xml`, `_headers` (security headers)

To change text, edit the `.html` file on GitHub (pencil icon) and commit. Cloudflare redeploys in about a minute.

## Quote form (one-time setup)
The form sends to roger.saenz@test82.com through FormSubmit (free, no account).
1. After the site is live, submit the quote form once yourself.
2. FormSubmit emails roger.saenz@test82.com an activation link. Click it.
3. From then on, every quote request arrives in that inbox.

Optional: the activation email gives you a random alias. Replace `roger.saenz@test82.com` in the form's `action` in `quote.html` with that alias to hide your address from spam bots.

## Deploy on Cloudflare Pages
1. Sign in at dash.cloudflare.com (create a free account if needed).
2. Go to **Workers & Pages** > **Create** > **Pages** > **Connect to Git**.
3. Connect GitHub and pick the `test82-itad` repository.
4. Build settings: Framework preset **None**, Build command **empty**, Build output directory **/**.
5. Click **Save and Deploy**. You get a `*.pages.dev` test address.

## Connect test82.com
1. In the Pages project, open **Custom domains** > **Set up a custom domain**, enter `test82.com`.
2. If the domain is not on Cloudflare yet, Cloudflare asks you to add it. Follow the prompts, then change the nameservers at your registrar (where you bought the domain) to the two Cloudflare gives you. This can take a few hours.
3. Add `www.test82.com` as a second custom domain too.
4. Optional: to send www to the main address, go to the domain's **Rules** > **Redirect Rules** and use the "Redirect from WWW to root" template.

Email note: if roger.saenz@test82.com is already working, copy its MX and TXT records into Cloudflare DNS before switching nameservers (Cloudflare usually imports them automatically; double check).
