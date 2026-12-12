# Unused second route list in the production server bundle

Astro 7.5.1, `@astrojs/cloudflare` 15.0.0, `output: 'server'`, three routes.

```sh
npm install
npx astro build
```

Open `.cloudflare/output/v1/workers/default/bundle/entry.mjs`:

- Lines ~173-301: a bare `[ ...routes... ].map(deserializeRouteInfo);` statement. Its result is never assigned or read.
- Line ~314: `var _manifest = deserializeManifest({... "routes": [...] ...})`, the copy production actually uses (`var manifestRoutes = _manifest.routes;`).

The bare statement is `virtual:astro:routes`. `virtual:astro:manifest` imports it but only uses it in dev (`const manifestRoutes = isDev ? routes : _manifest.routes`), so the bundler drops the binding and keeps the `.map()` call.
