# A Little Each Day website

Static HTML and one shared stylesheet. No build step, JavaScript, dependencies, or external assets.

1. Replace `[PROVIDER_NAME]`, `[SUPPORT_EMAIL]`, and `[EFFECTIVE_DATE]` in the HTML with the public provider name, monitored support address, and policy effective date. Replace the email in both link destinations and visible text. Confirm the published policy matches the release.
2. Once the app is live, replace the disabled button in `index.html` with `<a class="store-button" href="[APP_STORE_URL]">Download on the App Store</a>`, substitute the real US App Store URL, and remove the `store-note` paragraph. Until then, leave the clearly marked coming-soon placeholder. Add `display: inline-block; text-decoration: none;` to `.store-button` for the live link.
3. Put these five files at the root of a separate public GitHub repository and push them when ready. Check all three pages at narrow and wide widths and in light and dark mode. Search the HTML for `[` to confirm all launch placeholders are resolved.
4. In that repository, open **Settings → Pages → Deploy from branch**. Select your publishing branch (usually `main`) and **/ (root)**, then Save. After deployment, use the published `/support.html` and `/privacy.html` URLs in App Store Connect and check navigation on the live site.
