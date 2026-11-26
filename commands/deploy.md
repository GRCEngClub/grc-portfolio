---
description: Build the React/Vite site, sync to S3, and invalidate the CloudFront cache. Your portfolio goes live.
---

# Deploy Site

Runs the full deployment pipeline in three steps:

1. `npm run build` — builds the React/Vite project to `dist/`
2. `aws s3 sync` — uploads files to your S3 bucket
3. `aws cloudfront create-invalidation` — clears the CDN cache

Your live URL is printed at the end.

## Arguments

- Argument 1 — Project directory containing `site-config.json` (optional; defaults to current directory)

## Prerequisites

- `/portfolio:build` must have run (`status.buildComplete === true`)
- `/portfolio:infra` must have run (`status.infraDeployed === true`)

## Example

```
/portfolio:deploy ~/Desktop/repos/my-grc-portfolio
/portfolio:deploy
```

## Next Steps

- Run `/portfolio:repo` to push code to GitHub
- Run `/portfolio:cicd` to set up automatic deploys on every push to `main`
