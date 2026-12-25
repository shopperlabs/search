# Changelog

All notable changes to `shopper/search` will be documented in this file.

## v1.1.1 - 2026-12-25

> Built for Shopper 3.0 (RC), PHP 8.3+, Laravel 12.x / 13.x.
>
### Changed

- The `illuminate/*` packages are now required at `^12.77|^13.46` (was `^12.71|^13.40`). The previous constraint allowed Laravel releases covered by advisories published between 2026-10-20 and 2026-12-09, the last of them GHSA-4829-mfp9-g3rr. Laravel 12.77.0 and 13.46.0 are the first releases without a known advisory, and the next Shopper release requires the same versions.

Nothing changes in the add-on's own code.

### Upgrading

```bash
composer update "shopper/*" -W
```
`-W` lets Composer move `laravel/framework` to 12.77 or 13.46: without it, Composer keeps the locked Laravel and stays on search 1.1.0 without an error.

The previous release notes left `-W` out because every OpenSpout 4.x release was covered by GHSA-84qc-g7hh-cwgg. OpenSpout 4.33.1 fixes it inside Filament's constraint, so `-W` now moves OpenSpout to a patched version. It also brings `kirschbaum-development/eloquent-power-joins` 4.4.1, required by Filament, which fixes an SQL injection (PKSA-tkkk-wfhx-zrgy), and `spomky-labs/pki-framework` 1.6.5 or later, used by Laravel Passkeys (PKSA-5fcg-ymjr-sx1z).

If the add-on stays on its previous version, `composer why-not shopper/search 1.1.1` names the locked package that holds it back: add that package to the update command.

## v1.1.0 - 2026-12-24

> Built for Shopper 3.0 (RC), PHP 8.3+, Laravel 12.x / 13.x.
>
### Changed

- Search installs next to Guzzle 8. `guzzlehttp/guzzle` is now required at `^7.19.1|^8.8.1` (was `^7.15.2`), and `http-interop/http-factory-guzzle` is no longer required: it only accepts `guzzlehttp/psr7` 1.x or 2.x, which kept search out of applications on Guzzle 8 (Laravel 13 allows it). The add-on never used that factory, and the Typesense client finds one on its own.
- The new Guzzle floor leaves out 6 advisories: GHSA-jxpx-53gf-mvvw (high, a `Proxy` request header used as the HTTP proxy on CLI application servers), CVE-2026-145603, CVE-2026-145047, CVE-2026-156108, CVE-2026-145096 and GHSA-q8xj-qg45-4pvq. Guzzle 8 is accepted from 8.8.1, the first 8.x release without a known advisory.
- `shopper/framework` and `shopper/http` are now required at `^3.0.0-rc.15` (was `^3.0.0-rc.9`), the release the add-on is tested against.
- `laravel/pint` is now required at `^1.32.2` (was `^1.29`). The previous constraint allowed Pint versions covered by GHSA-x3fj-vxgr-g763 (arbitrary file write outside the project). Pint is a development dependency of the add-on: it is not installed in your application.

### Upgrading

```bash
composer update "shopper/*" guzzlehttp/guzzle
```
`guzzlehttp/guzzle` is in the command because search now needs 7.19.1 or later: without it, Composer keeps an older locked Guzzle and stays on search 1.0.1 without an error. Guzzle stays on 7.x unless your `composer.json` allows `^8`. Applications on Guzzle 8, which could not install search before, run `composer require shopper/search` once Shopper is on rc.15.

This release requires Shopper 3.0.0-rc.15, so every `shopper/*` package moves together. Leave out `-W`: Filament still requires OpenSpout 4.x, every version of which is covered by GHSA-84qc-g7hh-cwgg, and Composer 2.9 or later refuses them once `-W` lets it update `openspout/openspout`. Without `-W` the locked OpenSpout stays. The advisory covers the OpenSpout readers; Filament only uses its XLSX writer.

If the add-on stays on its previous version, `composer why-not shopper/search 1.1.0` names the locked package that holds it back: add that package to the update command.

## v1.0.1 - 2026-12-01

> Built for Shopper 3.0 (RC), PHP 8.3+, Laravel 12.x / 13.x.
>
### Changed

- `guzzlehttp/guzzle` is now required at `^7.15.2` (was `^7.8.2`). The previous constraint allowed Guzzle versions covered by 9 security advisories on cookie scoping, redirects and proxies: CVE-2026-69246, CVE-2026-69245, CVE-2026-67354, CVE-2026-67355, CVE-2026-67353, CVE-2026-59883, CVE-2026-67339, CVE-2026-55767 and CVE-2026-55568.
- `illuminate/*` packages are now required at `^12.71|^13.40` (was `^12.68|^13.27`). This leaves out the Laravel versions affected by CVE-2026-128083 (task output injection in the concurrency process driver) and CVE-2026-102279 (XSS in the debug page).
- `shopper/framework` and `shopper/http` are now required at `^3.0.0-rc.9` (was `^3.0.0-rc.4`), the release the add-on is tested against.

Nothing changes in the add-on's own code.

### Upgrading

```bash
composer update shopper/search shopper/framework shopper/http guzzlehttp/guzzle laravel/framework -W

```
## v1.0.0 - 2026-10-22

> \[!IMPORTANT\]
> First release of Search, a free add-on for Shopper 3. Faceted product search for your storefront through the Store API, powered by Laravel Scout and Typesense, with a database fallback.
>
### Installation

Shopper 3 is still a release candidate, so your application needs:

```json
"minimum-stability": "RC",
"prefer-stable": true


```
```bash
composer require shopper/search
php artisan shopper:search:install


```
The install command registers the add-on in `AppServiceProvider`. To register it by hand:

```php
use Shopper\Facades\Shopper;
use Shopper\Search\SearchAddon;

Shopper::addons([
    new SearchAddon,
]);


```
Point Scout at Typesense in your `.env`, then build the indexes:

```dotenv
SCOUT_DRIVER=typesense
TYPESENSE_API_KEY=xyz
TYPESENSE_HOST=localhost


```
```bash
php artisan scout:import "Shopper\Core\Models\Product"


```
A product is indexed when it is saved, visible and already published. Nothing saves it again when a future `published_at` comes due, so schedule `scout:import` if you plan publications ahead. Facets are declared per model in `config/shopper/search.php`, published by the core.

### New Features

- feat(api): `GET /store/search` searches products with facets, sorting (`sort=-created_at`) and JSON:API pagination (`page[number]`, `page[size]`). A malformed parameter returns a `422` JSON:API error document.
- feat(api): `GET /store/search/suggest` searches products, brands, categories and collections in one request, up to `page[size]` hits per type, with the number of matches per type in `meta.totals`
- feat(api): hits are JSON:API resources identified by their `public_id`, the same id the catalog endpoints return, with Typesense highlights in `meta.highlights`
- feat(api): both routes follow the sales channel the Store API resolves from the `X-Shopper-Channel` header, and products outside that channel are left out ([#3](https://github.com/shopperlabs/search/pull/3))
- feat(search): `Search` facade with a fluent builder (`query`, `setFacets`, `filter`, `sort`, `perPage`, `page`, `channel`), and `Search::model()` to search orders or any other indexed model
- feat(search): disjunctive faceting: each active facet is queried again without its own filter, so the counts of the other values stay visible
- feat(typesense): collection schemas and `query_by` built from the core indexers, with typed fields: `string`, `string[]` for categories, channels and SKUs, `int64` for sortable fields ([#3](https://github.com/shopperlabs/search/pull/3))
- feat(typesense): a model with no indexed document yet returns no results instead of an error, and an unreachable Typesense server is reported while the search returns empty results ([#3](https://github.com/shopperlabs/search/pull/3))
- feat(engines): `typesense` engine with facets, filtering, sorting and highlighting, and a `database` engine without facets built on the core search scope
- feat(console): `shopper:search:install` registers the add-on in `AppServiceProvider` and is safe to run twice

### Requirements

- PHP `8.3+`
- Laravel `12.68+` or `13.27+`
- Shopper `^3.0.0-rc.4`, which also matches `3.0.0` stable
- Laravel Scout `10.13+`
- A Typesense server for facets and highlights (the `database` engine works without one)

### Contributors

@mckenziearts

**Full Changelog**: https://github.com/shopperlabs/search/commits/v1.0.0
