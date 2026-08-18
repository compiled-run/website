# compiled.run

This repository owns the `compiled.run` domain. It serves a small landing page
and proxies each project's documentation from that project's own Vercel
deployment. No project's build runs here; each project deploys its docs to its
own Vercel project and adds one rewrite pair to `vercel.json` in this repo.

## Projects

| Path | Proxied from |
| --- | --- |
| `/markless` | `https://markless-docs.vercel.app/markless` |
| `/oxc-tsrx` | `https://oxc-tsrx-docs.vercel.app/oxc-tsrx` |
| `/guessless` | `https://guessless-docs.vercel.app/guessless` |
| `/yuku-tsrx` | `https://yuku-tsrx-docs.vercel.app/yuku-tsrx` |

## Adding a project

1. Deploy the project's docs to its own Vercel project, built under a base path
   that matches the path you want on compiled.run (for example `/my-tool/`).
2. Open a pull request here that adds two rewrite entries to `vercel.json`, one
   for the bare path and one for `/:path*` under it (`:path*` does not match the
   bare path on its own):

   ```json
   { "source": "/my-tool", "destination": "https://my-tool-docs.vercel.app/my-tool" },
   { "source": "/my-tool/:path*", "destination": "https://my-tool-docs.vercel.app/my-tool/:path*" }
   ```

3. If, and only if, the project needs cross-origin isolation (for example a
   WebAssembly engine that uses threads), add a `headers` entry for its paths
   setting `Cross-Origin-Opener-Policy: same-origin` and
   `Cross-Origin-Embedder-Policy: require-corp`. Do not add these for projects
   that load cross-origin fonts or icons without CORP headers.
4. Add a link to the project in `index.html`.

Merging to `main` deploys to production.

## Deploying

`.github/workflows/deploy.yml` runs on every push to `main` and on manual
dispatch. It deploys this directory as a static site with `vercel@57.0.0` and
then checks that `/`, `/markless`, `/oxc-tsrx`, `/guessless`, and `/yuku-tsrx` return 200 on
`https://compiled.run`.

It needs one repository secret, `VERCEL_TOKEN` (a Vercel token with access to
the `jack-shelton` team). `VERCEL_ORG_ID` and `VERCEL_PROJECT_ID` are recorded
in the workflow as plain values; they are identifiers, not secrets.

## Running locally

There is nothing to build. Open `index.html` in a browser, or run
`npx vercel dev` to exercise the rewrites against the live upstreams.
