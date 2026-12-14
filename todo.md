# riotpet.com pre-launch to-do

Checks run on 2026-12-14. Code changes are on branch `seo/pre-launch-prep`.

## Accounts and IDs I need to create

- [ ] **Google Search Console, Domain property for `riotpet.com`.** Add the property as a *Domain* (not URL-prefix) and verify it by adding the TXT record Google gives you in GoDaddy DNS. A Domain property covers http/https and www/apex, and it carries over to Shopify later. Note: a `google-site-verification=W48ro_…` TXT record already exists, probably from Google Workspace setup. Leave it in place and add Search Console's record if it asks for a different one.
- [ ] **Bing Webmaster Tools.** Sign in and use "Import from Google Search Console" once the GSC property is verified. That gets Bing (and DuckDuckGo, which uses Bing's index) with no extra DNS work.
- [ ] **Waitlist provider.** Pick one of Formspree, Kit, Buttondown or Mailchimp, then paste its endpoint into the form (see `FORM_ENDPOINT_TODO` below). **Check Formcarry first:** until today the live page posted signups to a Formcarry form (`https://formcarry.com/s/kJx_psbYZGf`), and the endpoint still responds. Log in and see whether anyone has already signed up. If that account is active, you can paste that URL back in as the endpoint.
- [ ] **Privacy-friendly analytics (Plausible or Fathom).** Create the account for `riotpet.com`, then uncomment the matching line in `<head>`. Google Analytics (G-JEEXJBQC89) is still installed. Decide whether to keep it alongside, because GA usually means you need a cookie-consent banner and Plausible/Fathom don't.

## Placeholders to fill in the code

All are in `index.html`. Search for `TODO` to find them all.

- [ ] **`FORM_ENDPOINT_TODO`**: the form's `action` attribute. **This is the only change needed to switch the waitlist on.** While the action contains "TODO", the form stays hidden. Paste a real URL and the page shows it automatically, with "Sending…", success and error states. The email field is named `email`, which Formspree and Formcarry accept as-is. Kit, Buttondown and Mailchimp may use a different field name or block this kind of in-page submission, so check their embed code before you pick one of them.
- [ ] **`TODO_INSTAGRAM_URL`, `TODO_TIKTOK_URL`, `TODO_FACEBOOK_URL`**: the `sameAs` list in the JSON-LD block. Replace each with the full profile URL (e.g. `https://www.instagram.com/riotpet`), and delete any you don't use. Don't push with the TODO strings still there, because Google will flag them as invalid URLs.
- [ ] **`FATHOM_SITE_ID_TODO`** (or the Plausible line): in the commented analytics block in `<head>`. Uncomment only the one you use. If the provider's dashboard gives a slightly different snippet, use theirs.

## Settings I need to change

- [ ] **GoDaddy forwarding for `riotpet.org` and `riotpet.net`.** They 301 to `http://riotpet.com`, which then makes a second hop to https. Change the forward target to `https://riotpet.com` (keep it a 301 and "forward only", no masking). `riot.pet` and `riotpet.co` are already correct.
- [ ] **GitHub Pages "Enforce HTTPS".** It appears to be on already, since http requests get a 301 to https. Confirm the box is ticked in the repo's Settings → Pages so it stays that way.
- [ ] **DMARC reports mailbox.** DMARC sends reports to `dmarc@riotpet.com`. Make sure that address exists in Google Workspace (a group or alias is fine), otherwise the reports bounce. After a few weeks of clean reports, move the policy from `p=none` to `p=quarantine` before the launch email.
- [ ] **(Optional) IPv6 for GitHub Pages.** There are no AAAA records. You can add GitHub's four IPv6 addresses (`2606:50c0:8000::153`, `…8001::153`, `…8002::153`, `…8003::153`). This is a nice-to-have, not required.
- [ ] No DKIM fix needed. See Findings.

## After Search Console is set up

- [ ] **Submit the sitemap.** In Search Console → Sitemaps, submit `https://riotpet.com/sitemap.xml`. robots.txt also points crawlers to it.
- [ ] **Request indexing for the homepage.** Use URL Inspection on `https://riotpet.com/`, then "Request indexing". Do this once the code on this branch is live.
- [ ] Bump `<lastmod>` in `sitemap.xml` whenever the page content changes meaningfully.

## Off-site work

- [ ] **Secure the social handles.** Claim @riotpet, or @riotpetofficial if it's taken, on Instagram, TikTok, Facebook and Pinterest. Use the same name, logo and bio everywhere, with riotpet.com in each bio. Consistent profiles help Google tie them to the site. Then fill in the `sameAs` URLs above.
- [ ] **Earn a few real links.** Pitch local Indianapolis maker and small-business features, and pet communities (rescues, breed groups, dog-friendly spots). A handful of genuine links beats any paid "link package", which can get the domain penalised. Don't buy links.

## Before the Shopify move

- [ ] **Keep riotpet.com as the primary domain** in Shopify, and keep www redirecting to the apex as it does now, so search engines see no change of address.
- [ ] **Keep the same Search Console Domain property.** Don't create a new one, so history and verification carry over. Resubmit Shopify's `/sitemap.xml` after the switch.
- [ ] **301 any URL that changes.** If any page other than `/` gets indexed before launch, add a Shopify URL redirect for it.
- [ ] **Warm up sending from riotpet.com.** Before the launch email, send low, steady volume to the waitlist for a few weeks (e.g. a short update every week or two). If Shopify Email or another sender will send as riotpet.com, add its SPF include and DKIM record first.
- [ ] Carry over the meta description, Organization JSON-LD and favicon set to the Shopify theme.

## Smaller follow-ups

- [ ] **Low-contrast footer note.** "No spam. Just the signal when we're live." is `#3a3a3a` on near-black, about 1.6:1 contrast, well below the 4.5:1 accessibility minimum. Consider `#777` to match the description. I didn't change it because it's a design call.
- [ ] **Review the copy edit.** The visible tagline now leads with "Bold collars, tags and bandanas…" so the page text matches the new title and meta description. Adjust the wording if you prefer, but keep the product words.
- [ ] `og-image.svg` is no longer referenced anywhere. Delete it or keep it as source art.
- [ ] `favicon.png` (196 px) is no longer linked from the page. It's kept in case anything external points to it.

## Findings

**riotpet.com redirects: all good**

| Request | Result |
|---|---|
| `http://riotpet.com` | 301 → `https://riotpet.com/` (1 hop) |
| `http://www.riotpet.com` | 301 → `https://riotpet.com/` (1 hop) |
| `https://www.riotpet.com` | 301 → `https://riotpet.com/` (1 hop) |
| `https://riotpet.com/` | 200 |

**Secondary domains: no masking found**

All four sit on GoDaddy's forwarding service. Each body is a ~54-byte redirect stub with no `frameset`, `frame` or `iframe`, so none use "forwarding with masking". (HEAD requests return 405; GET returns the 301.)

| Domain | http | https | Verdict |
|---|---|---|---|
| riot.pet | 301 → `https://riotpet.com` | 301 → `https://riotpet.com` | OK |
| riotpet.co | 301 → `https://riotpet.com` | 301 → `https://riotpet.com` | OK |
| riotpet.org | 301 → `http://riotpet.com` | 301 → `http://riotpet.com` | Fix: target should be https (extra hop) |
| riotpet.net | 301 → `http://riotpet.com` | 301 → `http://riotpet.com` | Fix: target should be https (extra hop) |

**DNS for riotpet.com** (nameservers ns45/ns46.domaincontrol.com, i.e. GoDaddy)

- **A:** `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`. These are exactly GitHub Pages' four IPs. ✓
- **www:** CNAME → `sparrowsleeps.github.io`. ✓
- **AAAA:** none (optional, see above).
- **MX:** `aspmx.l.google.com` (1), `alt1`/`alt2.aspmx.l.google.com` (5), `alt3`/`alt4.aspmx.l.google.com` (10). This is the standard Google Workspace set. ✓
- **SPF:** `v=spf1 include:dc-aa8e722993._spfm.riotpet.com ~all`. That include is GoDaddy-managed and expands to `v=spf1 include:_spf.google.com ~all`, so Google is authorised. There is exactly one SPF record. ✓
- **DMARC** (`_dmarc.riotpet.com`): `v=DMARC1; p=none; rua=mailto:dmarc@riotpet.com; ruf=mailto:dmarc@riotpet.com; sp=none; aspf=r; adkim=r`. This is valid and monitoring-only.
- **Other TXT:** `google-site-verification=W48ro_qTRWt5YSJEwBH3wqtTd3qLtpYelCzFSM2OSgk`.

**DKIM (`google._domainkey.riotpet.com`): exists and is complete ✓**

- Starts with `v=DKIM1; k=rsa; p=…`.
- It's split into **2 strings of 255 + 155 characters**. That's correct: TXT strings max out at 255, and resolvers join them with no space.
- Joined, the `p=` value is 392 base64 characters, padded correctly. It decodes to a valid **2048-bit RSA public key**, so it isn't cut off. The earlier problem appears to be fixed.
- Still worth confirming in Google Admin → Apps → Gmail → Authenticate email that DKIM shows "Authenticating email". You can also send yourself a message and check the headers for `dkim=pass`.

**Other**

- `CNAME` file contains `riotpet.com` (apex). ✓
- The live site matched the repo's `main` before this branch. `robots.txt` and `sitemap.xml` currently 404 on the live site; this branch adds both.
- `og-image.jpeg` exists and is 1200×630. ✓
- Tooling note: `dig +short` on this machine printed empty answers for riotpet.com even when answers existed. The DNS results above come from Cloudflare DNS-over-HTTPS and were cross-checked with full `dig` output.
