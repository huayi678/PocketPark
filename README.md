# PocketPark

The English website for PocketPark, a mobile puzzle game studio. The homepage introduces the team, plays a short brand animation, and links to the studio’s contact address.

[Visit PocketPark](https://pocketparkgames.com/)

## Preview

Open `index.html` in a recent browser. The page works directly from the project folder. No build step, package installation, or API keys are needed. To test through a web server, serve this directory as its document root.

## Project guide

- `index.html` contains the studio homepage, contact details, and social preview metadata.
- `privacy-policy/index.html` and `terms-of-service/index.html` are the public [Privacy Policy](https://pocketparkgames.com/privacy-policy/) and [Terms of Service](https://pocketparkgames.com/terms-of-service/). Both work without client-side rendering. Their shared reading layout lives in `styles/legal.css`.
- `styles/site.css` controls the responsive layout, colors, and motion. The fairground illustration is in `assets/art`.
- `scripts/navigation.js` handles the shared menu and offline links. `scripts/site.js` handles playback and email copying. `scripts/legal.js` highlights the current section and collapses the contents on small screens.
- `assets/brand` contains the PocketPark logo, browser and touch icons, a silent five-second intro, and a 1200 × 630 social preview.
- `assets/word-parade` holds the lake, illustrated cards, and in-game star texture used throughout the site.
- `assets/fonts` contains Fredoka and Nunito with their respective SIL Open Font Licenses.

## Before publishing

1. Confirm that the public contact address can receive mail from outside the domain.
2. Keep the publisher name and email current on all three pages. Update the revision date in each document when its terms change.
3. Before releasing a game or changing providers, check the privacy disclosures against actual data flows, advertising and analytics SDKs, intended audience, store disclosures, and regional requirements.
4. GitHub Pages serves the root of `main` from [huayi678/PocketPark](https://github.com/huayi678/PocketPark). Keep `CNAME`, the canonical URL, and the social preview URLs in sync. Point `pocketparkgames.com` to [GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) and set the `www` CNAME to `huayi678.github.io`. Check the HTTPS certificate and the redirect from `www` after DNS changes.

## Quick checks

- Follow the main navigation and return to the top from the footer.
- Open the studio intro from the header and from the postcard.
- Close the intro during playback. Reopen it and check that playback restarts from the beginning.
- Copy the contact address and check the email links. Open both footer documents, follow their section links, and switch between them.
- Check a narrow phone layout, landscape orientation, and reduced motion.
