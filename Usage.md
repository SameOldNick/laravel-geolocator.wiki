## Resolving the geolocator

```php
use SameOldNick\Geolocator\Contracts\Geolocator as GeolocatorContract;
use SameOldNick\Geolocator\Facades\Geolocator;

Geolocator::lookup('8.8.8.8');                     // facade
app(GeolocatorContract::class)->lookup('8.8.8.8'); // contract
app('geolocator')->lookup('8.8.8.8');              // container alias
```

All three resolve the same manager instance. The contract is imported under an `as` alias because the facade and the contract share their short name. The package also registers a global `Geolocator` facade alias through `extra.laravel.aliases`, so the shortest entry point needs no import:

```php
\Geolocator::lookup('8.8.8.8');
```

## Looking up an address

```php
$location = Geolocator::lookup('8.8.8.8');        // country, city and ASN
$country = Geolocator::lookupCountry('8.8.8.8');  // country only
$city = Geolocator::lookupCity('8.8.8.8');        // city only
$asn = Geolocator::lookupAsn('8.8.8.8');          // ASN only
```

Each returns a `LocationResult`, with the editions you did not ask for left as `null`:

```php
$location->ipAddress;                  // '8.8.8.8'
$location->country?->countryCode;      // e.g. 'US'
$location->country?->countryName;      // e.g. 'United States'
$location->country?->getCoordinates(); // e.g. ['latitude' => 37.09, 'longitude' => -95.71]
$location->city?->city;                // e.g. 'Ashburn'
$location->city?->state1;              // e.g. 'Virginia'
$location->city?->timezone;            // e.g. 'America/New_York'
$location->asn?->asn;                  // e.g. 15169
$location->asn?->organization;         // e.g. 'Google LLC'

$location->hasResults();               // true when any edition returned data
$location->toArray();
```

`lookup()` reads all three editions, so it needs the country, city and ASN files to exist even when you only read the country from the result. The edition-specific methods read one file each; see [Installation](Installation) for where those files come from and [Troubleshooting](Troubleshooting) for what a missing one does.

## Empty results

Private, reserved and unparseable addresses return no records, so the result is empty:

```php
Geolocator::lookup('192.168.1.1')->hasResults(); // false
(string) Geolocator::lookup('192.168.1.1');      // 'Unknown Location'
```

An empty result is a normal answer, not an error — check `hasResults()` rather than wrapping the call in a try/catch. Note that it does **not** mean the database is absent: when the file cannot be opened, the lookup throws even for `192.168.1.1`.

## Resolving the client locator

Locating the current request is a separate entry point from locating an address you already have: a
client locator takes no address and reads the request instead. It has the same shape — a facade, a
contract, a container alias and a global alias — and lives on its own scoped manager:

```php
use SameOldNick\Geolocator\Facades\ClientLocator;

ClientLocator::lookup();        // country, city and ASN of the caller
ClientLocator::lookupCountry(); // country only
ClientLocator::lookupCity();    // city only
ClientLocator::lookupAsn();     // ASN only
```

`app('client-locator')`, `app(SameOldNick\Geolocator\Contracts\ClientLocator::class)` and
`\ClientLocator` resolve the same manager. Which implementation runs — the request's IP looked up in the
databases, or headers injected by a proxy — is set by `GEOLOCATOR_CLIENT`. See
[Client location](Client-Location) for both, and for the `geolocate` macro.

## Resolving the current request

The package registers a `geolocate` macro on the request, which delegates to the configured client
locator:

```php
Route::get('/location', function (Illuminate\Http\Request $request) {
    return $request->geolocate()->toArray();
});
```

The first argument is the edition, and the second is the client locator to use. With the default `ip`
client locator, the address comes from `$request->ip()`; with the `headers` client locator, the result
comes from headers the proxy injected:

```php
$request->geolocate('country');         // one edition: all (default), country, city or asn
$request->geolocate(driver: 'headers'); // a client locator other than the configured default
```

An unrecognised edition performs the full lookup. There is no default-address argument: to look up a
specific address, call `Geolocator::lookup($ip)`.

> `X-Forwarded-For` is only consulted when the request comes from a trusted proxy. Configure this with Laravel's `TrustProxies` middleware, otherwise the header is ignored and the proxy's own address is used — and the driver resolves a private address to an empty result.