# Mafia Moderator

An installable, offline-capable Mafia moderator for iPhone. The app stores the current game on the device running it; it does not sync game state between players.

## Install on iPhone

1. Open the published site in **Safari**.
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. Start Mafia Moderator from its new Home Screen icon.

The site must be published over HTTPS for service-worker offline support.

## Publish with GitHub Pages

The included Actions workflow publishes the root of `main`. In the repository, open **Settings → Pages**, select **GitHub Actions** as the build and deployment source, then push these files to `main`. The first workflow run publishes the site.
