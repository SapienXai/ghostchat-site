# GhostChat website

The static landing page and privacy policy for [GhostChat](https://ghostchat.sapienx.app/).
The initial version was moved from `public/ghostchat` in `SapienXai/sapienx.app@5d16a89`.
Vercel serves the `public` directory and deploys from `main`.

The landing page reads the published extension download URLs from the
[GhostChat extension repository](https://github.com/SapienXai/GhostChat/blob/master/public/update.json).
Refresh the bundled fallback when the public extension release changes.
