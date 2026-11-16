Everything lives under the `geolocator` config key; the values below can be set in `config/geolocator.php` or through the environment.

| Environment variable              | Default                                              | Description                                                  |
| --------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------ |
| `GEOLOCATOR_DRIVER`               | `iplocationdb`                                       | Driver used by the manager                                   |
| `IPLOCATIONDB_COUNTRY_DB_PATH`    | `storage/app/geolocation/GeoLite2-Country.mmdb`      | Country edition, IPv4                                        |
| `IPLOCATIONDB_COUNTRY_DB_PATH_V6` | `storage/app/geolocation/GeoLite2-Country-IPv6.mmdb` | Country edition, IPv6                                        |
| `IPLOCATIONDB_CITY_DB_PATH`       | `storage/app/geolocation/GeoLite2-City.mmdb`         | City edition, IPv4                                           |
| `IPLOCATIONDB_CITY_DB_PATH_V6`    | `storage/app/geolocation/GeoLite2-City-IPv6.mmdb`    | City edition, IPv6                                           |
| `IPLOCATIONDB_ASN_DB_PATH`        | `storage/app/geolocation/GeoLite2-ASN.mmdb`          | ASN edition, IPv4                                            |
| `IPLOCATIONDB_ASN_DB_PATH_V6`     | `storage/app/geolocation/GeoLite2-ASN-IPv6.mmdb`     | ASN edition, IPv6                                            |
| `MAXMIND_AUTO_UPDATE`             | `true`                                               | Register the update command on the schedule                  |
| `MAXMIND_UPDATE_FREQUENCY`        | `weekly`                                             | `hourly`, `daily`, `weekly`, `monthly`, or a cron expression |
| `GEOLOCATOR_CLIENT`               | `ip`                                                 | Client locator behind the `geolocate` macro: `ip` or `headers` |
| `GEOLOCATOR_CLIENT_IP_DRIVER`     | `iplocationdb`                                       | Geolocator driver the `ip` client locator uses               |
| `GEOLOCATOR_REQUEST_HEADERS_PREFIX` | `X_IP2LOCATION_`                                   | Prefix prepended to every mapped header name                 |
| `GEOLOCATOR_REQUEST_HEADERS_FALLBACK_IP` | `0.0.0.0`                                     | Address reported when the request carries none               |
| `GEOLOCATOR_REQUEST_HEADER_COUNTRY_CODE` | `COUNTRY_CODE`                                | Header carrying the ISO country code                         |
| `GEOLOCATOR_REQUEST_HEADER_COUNTRY_NAME` | `COUNTRY_NAME`                                | Header carrying the full country name                        |
| `GEOLOCATOR_REQUEST_HEADER_CITY`  | `CITY`                                               | Header carrying the city name                                |
| `GEOLOCATOR_REQUEST_HEADER_STATE1` | `REGION`                                            | Header carrying the first-level subdivision                  |
| `GEOLOCATOR_REQUEST_HEADER_STATE2` | `STATE2`                                            | Header carrying the second-level subdivision                 |
| `GEOLOCATOR_REQUEST_HEADER_LATITUDE` | `LATITUDE`                                        | Header carrying the latitude                                 |
| `GEOLOCATOR_REQUEST_HEADER_LONGITUDE` | `LONGITUDE`                                      | Header carrying the longitude                                |
| `GEOLOCATOR_REQUEST_HEADER_TIMEZONE` | `TIME_ZONE`                                       | Header carrying the timezone identifier                      |
| `GEOLOCATOR_REQUEST_HEADER_ASN`   | `ASN`                                                | Header carrying the autonomous system number                 |
| `GEOLOCATOR_REQUEST_HEADER_ORGANIZATION` | `AS`                                          | Header carrying the autonomous system organization           |

Two things are worth knowing about the paths:

- Each edition has a separate IPv4 and IPv6 file, and the driver picks between them from the address it was given. An IPv6 address therefore needs the `*_PATH_V6` file even if every IPv4 lookup works.
- The defaults sit under `storage/app/geolocation`, which the update command also writes to. If that path is read-only in production, point these variables somewhere writable — see [Installation](Installation#deployment-notes).

## Client locators

The `geolocator.client` key selects how `$request->geolocate()` — and `ClientLocator::lookup()` —
finds the caller:

```php
'client' => env('GEOLOCATOR_CLIENT', 'ip'),

'clients' => [
    'ip' => [
        'driver' => env('GEOLOCATOR_CLIENT_IP_DRIVER', 'iplocationdb'),
    ],

    'headers' => [
        'prefix' => env('GEOLOCATOR_REQUEST_HEADERS_PREFIX', 'X_IP2LOCATION_'),
        'fallback_ip' => env('GEOLOCATOR_REQUEST_HEADERS_FALLBACK_IP', '0.0.0.0'),
        'mappings' => [/* country, city and asn header names */],
    ],
],
```

- **`ip`** (the default) resolves `$request->ip()` and passes it to the geolocator driver named by
  `clients.ip.driver`. That name is independent of `geolocator.driver`, so client lookups can use a
  different driver; set it to `null` (or leave it empty) to inherit `geolocator.driver`.
- **`headers`** reads the answer from request headers instead, with no database access. A header name is
  `clients.headers.prefix` + the mapping value, normalised to lowercase with `_` replaced by `-`: the
  defaults turn `COUNTRY_CODE` into the header `X-IP2Location-Country-Code`. When the proxy does not use
  a shared prefix, set the prefix to an empty string and put the full header name in the mapping.
  `clients.headers.fallback_ip` is the address reported when the request carries none. The defaults
  match the `X-IP2Location-*` headers the
  [IP2Location Caddy Middleware](https://github.com/ip2location/ip2location-caddy) injects, so
  `GEOLOCATOR_CLIENT=headers` is all that middleware needs — see [Client location](Client-Location).

An application that published the config before these keys existed will not have them in its published
file, but the package defaults are still merged in, so both keys work without publishing anything.
Re-publish with `php artisan vendor:publish --tag=geolocator-config --force` if you want to edit them in
place, or set the environment variables. See [Client location](Client-Location) for what each locator
returns and how to test them.

## Licensing

The databases are GeoLite2 data redistributed by the [ip-location-db](https://github.com/sapics/ip-location-db) project; review that project's licensing and attribution terms before redistributing the files yourself.

The package itself is MIT licensed.
