# Michael Ainomugisha

Edit public/index.html on GitHub and commit to main. Open the file in a browser for a local preview.

## Cloudflare Workers

Live site: https://michael-ainomugisha12.ainomugishamichael64.workers.dev/

In Workers & Pages, select michael-ainomugisha12, then Settings → Builds. Connect ainomugishamichael/Michael-Ainomugisha if needed.

- Production branch: main
- Root directory: repository root
- Build command: leave blank
- Deploy command: npx wrangler deploy
- Enable automatic production deployments on pushes to main.

The root wrangler.jsonc publishes only public/. Check the latest build commit against GitHub after pushing. For local validation run npx wrangler deploy --dry-run.
