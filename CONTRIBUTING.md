# Adding or updating an app

## An app fits when

- it is free and open source, self-hosted, and useful on a home server;
- it publishes an official image on a public registry;
- it runs without a paid plan, an account with a third party or tracking.

## Adding one

1. Create `apps/<id>/manifest.json`, where `<id>` is lowercase letters, digits and dashes. Start from a similar app. The format is `schema/app-manifest.schema.json`; the main fields:
   - `image`: pinned to an exact tag (never `latest`) or a `@sha256:` digest;
   - `added`: today's date, `YYYY-MM-DD` (the App Store marks the app New for a while, never by popularity);
   - `ports`, `env` (mark passwords `"secret": true`), `volumes` (`"suggest": "place"` for the user's files);
   - `services`: a database or cache that runs beside the app, if it needs one;
   - `license`, `source`, `docs` and a few `postInstall` first steps;
   - `minHsiVersion`: only when the app uses a manifest field older HSI releases do not know.
2. Add `apps/<id>/icon.svg`: the app's logo, a plain SVG under 64 KB, with no scripts, event handlers or `foreignObject`.
3. Optionally, add `apps/<id>/widgets.json`: ready-made dashboard widgets for the app's own API (see below).
4. Run `npm ci && npm run check`.
5. Open a pull request. The checks validate every app and that every image exists on its registry.

## Dashboard widgets

`apps/<id>/widgets.json` lists up to five widgets an HSI dashboard can show from the app's API. The format is `schema/app-widgets.schema.json`:

- `id`, `name` and `hint` (what to set up in the app first, such as an API key);
- `port`: the container port of the API, when it is not the app's web port; `path`: the API address;
- `header`: the header the API key goes in, with a `prefix` such as `Bearer `;
- `intervalSec`, `trackPath` (a value to keep as a history) and `widget`: how to show the reply (display, value expression, format, caption, list);
- `translations`: the `name` and `hint` in other languages, by language code (`fr`).

They are published beside the apps, at the top of `catalog.json`, so an HSI release that does not know them still reads every app.

## Updating an image

Renovate proposes the image bumps as pull requests. To bump one by hand, change the tag in `image` (and in `services` when they must move together) and mention the upstream release notes in the pull request.

## Changing the format

The manifest format belongs to HSI (`packages/app-catalog/src/manifest.ts`). A new field lands in HSI first, then `schema/` is exported again from it (`pnpm --filter @app/app-catalog schema`), and the apps that use the field set `minHsiVersion` to the first HSI release that reads it.
