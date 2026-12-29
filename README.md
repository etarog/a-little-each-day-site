# A Little Each Day website

Static HTML and one shared stylesheet. No build step, JavaScript, dependencies, or external assets.

## Pages

GitHub Pages serves [A Little Each Day](https://etarog.github.io/a-little-each-day-site/) from this repository.

- [Home](index.html)
- [Support](support.html)
- [Privacy Policy](privacy.html)
- [Accessibility](accessibility.html)

## Publishing checks

- Check all four pages at narrow and wide widths in light and dark mode. Verify the header and footer links and search the HTML for unresolved placeholders.
- Confirm the published policies, support address, and accessibility details match the release.
- Keep the App Store button in its coming-soon state until the listing is live. Then replace the disabled button in `index.html` with a link to the US listing using the `store-button` class and the text “Download on the App Store”. Remove the `store-note` paragraph and add `display: inline-block; text-decoration: none;` to `.store-button`.
- After pushing to `main`, check the live pages and navigation. Use the published support, privacy, and accessibility URLs in App Store Connect.
