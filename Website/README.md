<!-- Modified for Glidra by @haar09. See NOTICE. -->
# Glidra website

Static Firebase Hosting site for the iPhone beta. Run `bash Website/verify.sh` from the repository root. It checks local links, the rules the content security policy sets and the total size, and restores the hash-pinned legacy update for already installed desktop clients. The site does not advertise desktop downloads. Both old download URLs redirect to setup.

The pages are written by hand with Tailwind classes. The phone and its demo are in `src/site.css`. After changing a page or that file, build the stylesheet:

```sh
cd Website
npm ci
npm run css
```

Preview with `python3 -m http.server 8916 --directory Website/public --bind 127.0.0.1`. Use the hosting emulator for clean URLs and redirects.

`public/site.js` plays the demo as the page scrolls. Without JavaScript the first example shows its result, and with Reduce Motion every example does. The app pages come from the isolated simulator suite. The phones and landscapes are original 3D renders. Apple devices use their system font, others load Instrument Sans, included under the SIL Open Font License.

The beta page at `/waitlist` links to the GitHub README for the TestFlight invitation. Glidra collects no waitlist entries or analytics. The upstream scripts and signed Mac feed remain for historical checks and are excluded from hosting. Set up a separate hosting project and canonical URLs before deploying. Keep the site privacy page and [app privacy notice](../Docs/Privacy.md) in sync.
