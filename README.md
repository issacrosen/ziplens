# Ziplens Website

Static site for [ziplens.com](https://ziplens.com) — hosted on GitHub Pages.

Ziplens is a retail optical/eyewear store based in Brooklyn, NY, offering eyeglasses, contact lenses, and eye care products with fast delivery.

## Setup

1. Push this repository to GitHub (repo name can be anything, e.g. `ziplens-website`)
2. Go to **Settings → Pages**
3. Set **Source** to: `Deploy from a branch` → `main` → `/ (root)`
4. Add a `CNAME` file in the root with content `ziplens.com` (already included)
5. Configure DNS at your domain registrar:
   - Add a `CNAME` record: `www` → `[your-github-username].github.io`
   - For the apex domain (`ziplens.com`), add `A` records pointing to GitHub Pages IPs:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```

GitHub Pages will automatically provision an SSL certificate via Let's Encrypt once DNS propagates (usually within 24 hours).

## Files

| File | Description |
|------|-------------|
| `index.html` | Landing page — hero, services, reviews, SMS opt-in, CTA |
| `contact.html` | Contact page — form and contact info |
| `privacy-policy.html` | Privacy Policy including SMS data clauses |
| `terms.html` | Terms of Service including full SMS disclosures |
| `style.css` | Shared stylesheet (all pages) |
| `CNAME` | Custom domain configuration for GitHub Pages |

## SMS Compliance Notes

The SMS opt-in section on the landing page includes full TCPA-compliant consent language.
The Privacy Policy includes the required clause:
> "Mobile opt-in information will not be shared with third parties or affiliates for marketing or promotional purposes."

The Terms of Service includes a complete SMS Messaging Terms section covering program description, message frequency, costs, opt-out, help, carrier liability, consent, and privacy.

## Contact

- **Address:** 90 Lawrence Ave #3, Brooklyn, NY 11230
- **Phone:** (718) 666-1396
- **Email:** support@ziplens.com
