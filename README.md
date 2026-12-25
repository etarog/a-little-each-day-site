# A Little Each Day website

Static HTML and one shared stylesheet. No build step, JavaScript, dependencies, or external assets.

## Current status

- The site files are committed in the private GitHub repository [`etarog/a-little-each-day-site`](https://github.com/etarog/a-little-each-day-site).
- GitHub Pages is disabled. The public site URL currently returns 404.
- The temporary local preview server has been stopped.
- Before public launch, confirm the public provider name, create and monitor a support email, choose the privacy policy effective date, and replace those placeholders in the pages. Keep the App Store button in its coming-soon state until the listing URL is live.
- Making this repository public to enable GitHub Pages would expose the files. Decide when to publish after the policy and contact details are complete.


1. Replace `[PROVIDER_NAME]`, `[SUPPORT_EMAIL]`, and `[EFFECTIVE_DATE]` in the HTML with the public provider name, monitored support address, and policy effective date. Replace the email in both link destinations and visible text. Confirm the published policy matches the release.
2. Once the app is live, replace the disabled button in `index.html` with `<a class="store-button" href="[APP_STORE_URL]">Download on the App Store</a>`, substitute the real US App Store URL, and remove the `store-note` paragraph. Until then, leave the clearly marked coming-soon placeholder. Add `display: inline-block; text-decoration: none;` to `.store-button` for the live link.
3. The five files are already in the separate private GitHub repository. When ready to launch, check all three pages at narrow and wide widths and in light and dark mode. Search the HTML for `[` to confirm all launch placeholders are resolved, then make the repository public.
4. In that repository, open **Settings → Pages → Deploy from branch**. Select your publishing branch (usually `main`) and **/ (root)**, then Save. After deployment, use the published `/support.html` and `/privacy.html` URLs in App Store Connect and check navigation on the live site.
