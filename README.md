# Vaarta App — Site

Public-facing site for the [Vaarta](https://github.com/trystudios/Vaarta_App) Android app. Hosts the privacy policy and terms of service required by the Google Play Store listing.

## Pages

- `index.html` — landing page
- `privacy.html` — privacy policy
- `terms.html` — terms of service

## Hosting

This repo is published via GitHub Pages from the `main` branch root. Live URLs:

- https://trystudios.github.io/Vaarta_App_Site/
- https://trystudios.github.io/Vaarta_App_Site/privacy.html
- https://trystudios.github.io/Vaarta_App_Site/terms.html

The privacy policy URL above is what gets entered into the Play Console "App content > Privacy policy" field.

## Updating

Any change to the in-app `PolicyScreen.kt` (in the Vaarta app repo) should be mirrored here. Edit the relevant HTML file, commit, and push — GitHub Pages republishes within a minute.
