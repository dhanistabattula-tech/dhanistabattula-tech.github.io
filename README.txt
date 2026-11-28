DAK Healthcare Consultancy website (pre-launch build)

Deploy free on Netlify:
1. Sign in at app.netlify.com (free Starter plan).
2. Open app.netlify.com/drop and drag this whole "dakhealthcare" folder onto the page.
3. Site configuration > Change site name > "dakhealthcare" gives https://dakhealthcare.netlify.app
4. Updating later: Deploys > drag the new folder onto the deploy area.

Pre-launch: robots.txt, the X-Robots-Tag header and the robots meta tags tell search engines not to list the site.
At public launch: delete robots.txt (or allow all), remove the X-Robots-Tag line in netlify.toml and the
<meta name="robots"> line in each index.html, and bump the version name at the top of sw.js.

Install on phones: open the site in Chrome (Android) and tap Install, or in Safari (iPhone) tap Share > Add to Home Screen.
