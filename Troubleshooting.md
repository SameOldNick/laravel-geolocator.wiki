## When a lookup throws

Lookups are file reads, and three things make them throw rather than return an empty result:

- **A missing database file.** The exception comes from `maxmind-db/reader` itself — an `\InvalidArgumentException` naming the file — so that is the type to catch; there is no package-specific exception. Run `php artisan geolocator:update-iplocationdb` once per environment, or bake the files into your image.
- **`lookup()` reads all three editions.** It opens the country, city _and_ ASN readers, so all three files have to exist even if you only ever read the country from the result. To depend on fewer files, call `lookupCountry()`, `lookupCity()` or `lookupAsn()`, which read one edition each.
- **IPv6 addresses read the `-IPv6` editions.** `lookup('2a00:1450:4009::200e')` resolves through `IPLOCATIONDB_*_PATH_V6`, so an IPv6 address throws on a machine where only the IPv4 editions were configured — while every IPv4 address keeps working.
- **The `ip` client locator has no address to work with.** `$request->geolocate()` and `ClientLocator::lookup()` resolve `$request->ip()`, and throw `RuntimeException: Unable to determine client IP address.` when the request carries none (a console command, a queued job, or a request built without `REMOTE_ADDR`). Look up an explicit address with `Geolocator::lookup($ip)` instead, or call them from a request.

A path that is **not configured at all** (`null`) throws
`Drivers\IPLocationDB\Exceptions\MissingDatabaseConfiguration` — `Missing database configuration for
edition 'city' and IP version '6'.` — which is a configuration error rather than a missing file. The
`headers` client locator never opens a database, so none of this applies to it.

Private, reserved and unparseable addresses are not on that list: they are filtered before the database is queried, so they return an empty result. What an empty result does not mean is that the database is absent — when the file cannot be opened, the lookup throws even for `192.168.1.1`.

## Symptoms

| Symptom                                                           | Cause                                                                                          | Fix                                                                                                              |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `InvalidArgumentException` naming a `.mmdb` file                  | the databases were never downloaded                                                            | `php artisan geolocator:update-iplocationdb`, or set `IPLOCATIONDB_*_PATH`                                       |
| `MissingDatabaseConfiguration`                                    | the edition's path is `null` in the config, so there is nothing to open                        | set `IPLOCATIONDB_*_PATH` / `_PATH_V6`, or re-publish the config                                                 |
| IPv6 addresses throw while IPv4 works                             | the `-IPv6` editions are not configured                                                        | set `IPLOCATIONDB_*_PATH_V6`, or install them                                                                    |
| `RuntimeException: Unable to determine client IP address.`        | `$request->geolocate()` / `ClientLocator::lookup()` ran with no request address                | call `Geolocator::lookup($ip)` with an address, or use it from a request                                         |
| Header lookups always return an empty result                      | the proxy is not sending the headers, or the prefix and mapping do not match its header names  | check `GEOLOCATOR_REQUEST_HEADERS_PREFIX` and the `GEOLOCATOR_REQUEST_HEADER_*` names; with the defaults the header is `X-IP2Location-Country-Code` |
| `$request->geolocate('127.0.0.1')` no longer uses that address    | the first argument is the edition now; there is no default-address argument                   | use `Geolocator::lookup('127.0.0.1')` for a specific address                                                     |
| `$location->country` is `null` but `$location->city` is populated | the country edition has no record for the address; each DTO is built from its own edition only | fall back to `$location->city->countryCode`, or call `lookupCountry()`                                           |
| `Driver [x] is not supported.`                                    | no creator is registered for that name, on the geolocator or client locator manager            | `Geolocator::extend('x', ...)` / `ClientLocator::extend('x', ...)` or a `createXDriver()` method; a container binding is not enough |
| Lookups serve the old database after an update                    | a reader opened before the update is still in use                                              | restart that process; workers and Octane drop it on the next job or request                                      |
| Fake lookups return empty results at random                       | `chanceOfEmpty` is set above 0                                                                 | pass `chanceOfEmpty: 0` — that is the default                                                                    |
| A fake result is not used by `$request->geolocate()`              | the macro resolves the manager directly, so `Geolocator::fake()` and `ClientLocator::fake()` do not reach it | register the driver the macro should call and point `geolocator.clients.ip.driver` at it, or set `geolocator.client` |
| A country code returns `null`                                     | it is not in the bundled country list                                                          | check the code; `CountryResult::create()` and `CityResult::create()` both normalise `UK`→`GB`, `EL`→`GR`, `AN`→`CW`, `CS`→`RS` before validating |

## Still stuck

- [Usage](Usage) for what a lookup returns and how an empty result is meant to look.
- [Configuration](Configuration) for the paths and the driver name.
- [Database updates](Database-Updates) for what the update command reports and emits.
