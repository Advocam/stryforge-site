# stryforge-site

Public site for **StryForge** (product by **UTraning**): minimal landing page
and the Privacy Policy URL required by wearable provider developer programs
(Whoop, Oura, Withings, Strava, Garmin…).

## Layout

```
index.html     → landing
privacy.html   → privacy policy (the URL providers ask for)
```

## Publishing

GitHub Pages via the workflow in `.github/workflows/deploy.yml` — serves this
directory root over HTTPS:

- https://advocam.github.io/stryforge-site/ (landing)
- https://advocam.github.io/stryforge-site/privacy.html (policy)

To update the policy, edit `privacy.html` and push to `main` — the workflow
deploys automatically.

## Roadmap

When the custom domain exists, this site migrates to Cloudflare Pages and the
policy URL is updated in every developer program (all of them allow editing).
