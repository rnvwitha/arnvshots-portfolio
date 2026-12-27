# ARNVSHOTS V5 — Discoverability upgrade

Keep the existing GitHub Pages settings. Upload these files at the repository root, replacing index.html and README.md. Keep assets/ intact. No new repository required.

## Google Search Console
Add a URL-prefix property for https://rnvwitha.github.io/arnvshots-portfolio/ . Choose HTML file verification, download the Google-provided file, upload it at the repo root unchanged, then verify after deployment. Submit sitemap.xml in Sitemaps and request indexing for the homepage using URL Inspection. Indexing is not guaranteed. Keep the verification file in place.

## Add photographs
1. Export a web-size image (WebP or JPEG) with GPS/location metadata removed. Keep the full-resolution original privately.
2. Upload it in assets/.
3. Edit photos.js in GitHub. Duplicate one existing object, change its file, title, category, alt, and ratio (width/height), and append it to the list, with commas separating objects. Existing first eight entries are used by featured-photo navigation, so keep their order unless you also update the featured array in index.html.
4. Optionally add exif: {camera:"...", focalLength:"...", aperture:"...", shutter:"...", iso:"..."} to the object, filling only verified fields. The eight original photos lack EXIF in the supplied files, so the viewer states capture details not available. Never publish GPS or serial numbers.

## Custom domain
If you register a domain later, verify it in GitHub account Pages settings, then use repository Settings > Pages > Custom domain and configure DNS per GitHub's official instructions. Update the canonical, og:url, og:image, twitter:image and sitemap URLs in index.html and sitemap.xml to the new domain. Enable HTTPS. No custom domain configured in this package.

## Preview
Open index.html locally, or publish using GitHub Pages. Social preview image is assets/social-preview.jpg; social apps may cache link previews. The favicon is the aperture in the browser tab only; the V4 equipment loader and wordmark are unchanged.
