#### v2026.2.2
- The compiled Studio frontend is no longer committed as an expanded `src/Resources/public/studio/build/`
  directory. It now ships as a single archive (`build-dist/build-<id>.zip`) that is extracted into
  `src/Resources/public/studio/build/` automatically during cache warmup.
- `pimcore/studio-ui-bundle` `^2026.2.1` is now required, as it provides the archive extraction.
- Read-only filesystem deployments must run `bin/console cache:warmup` (or `cache:clear`) during the
  build/deploy phase while the bundle directory (usually under `vendor/`) is still writable. Standard
  Pimcore deployments already do this. When `assets:install` runs in copy mode, run `cache:warmup`
  before it, otherwise no frontend assets are copied.

#### v2026.1.0
- Added support to `PHP` `8.5`.
- Removed support to `PHP` `8.3` and Symfony `v6`.

#### v5.2.2
 - [Security] Merging into a published object without the `publish` permission now stores the merged data as a new version instead of overwriting the published object (same behaviour as Admin UI Classic)

#### v4.1.0
 - Dropped support `pimcore/pimcore` `10.6`, bumped minimum requirement to `11.2`
