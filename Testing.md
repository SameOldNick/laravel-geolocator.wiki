`Geolocator::fake()` swaps the facade root for an in-memory fake, so lookups never touch a database:

```php
use SameOldNick\Geolocator\Drivers\Fake\FakeGeolocator;
use SameOldNick\Geolocator\DTOs\AsnResult;
use SameOldNick\Geolocator\DTOs\LocationResult;
use SameOldNick\Geolocator\Facades\Geolocator;

/** @var FakeGeolocator $driver */
$driver = Geolocator::fake();

Geolocator::lookup('8.8.8.8'); // generated result, no database access

$result = new LocationResult(
    ipAddress: '8.8.8.8',
    country: null,
    city: null,
    asn: AsnResult::create(15169, 'Google LLC'),
);

// An exact address takes precedence over a glob, which takes precedence over the wildcard.
$driver->mock('8.8.8.8', $result); // one address
$driver->mock('8.8.8.*', $result); // any address matching the pattern
$driver->mock('1.1.1.1');          // null: this address resolves to nothing
$driver->mock('*', $result);       // anything else
```

`mock()` returns the fake so it can be chained, and the same results can be passed to `fake()` up front:

```php
$driver = Geolocator::fake(
    mockedResults: [
        '8.8.8.8' => $result,
        '1.1.1.1' => null,
    ],
    chanceOfEmpty: 0,
);
```

A mocked value is a `LocationResult`, a closure, or `null` for an empty result. A closure receives the address and the name of the method that was called, so one mock can answer the edition-specific lookups differently:

```php
$driver->mock('8.8.*', fn (string $ip, string $method) => $method === 'lookupAsn'
    ? new LocationResult(
        ipAddress: $ip,
        country: null,
        city: null,
        asn: AsnResult::create(15169, 'Google LLC'),
    )
    : null);
```

Addresses you have not mocked get generated data, except private, reserved and malformed addresses, which resolve to an empty result. A mock overrides that: a `'*'` wildcard answers private addresses too, so reach for it deliberately.

`chanceOfEmpty` is the percentage chance of an empty result for an unmocked public address. It defaults
to `0`, which keeps tests deterministic, and it is passed by name:

```php
Geolocator::fake(chanceOfEmpty: 100);
```

The fake stays installed for the rest of the test, which is usually what you want since every test gets a fresh container. To hand the facade back to the configured driver mid-test, swap its real root back in:

```php
Geolocator::swap(app(\SameOldNick\Geolocator\GeolocatorManager::class));
```

## Faking the client locator

`Geolocator::fake()` replaces the address lookup. A client locator decides *which* address (or which
headers) to look up, so faking it is a separate step:

```php
use SameOldNick\Geolocator\DTOs\CountryResult;
use SameOldNick\Geolocator\DTOs\LocationResult;
use SameOldNick\Geolocator\Facades\ClientLocator;

ClientLocator::fake(new LocationResult(
    ipAddress: '8.8.8.8',
    country: CountryResult::create('US'),
    city: null,
    asn: null,
));

ClientLocator::lookup()->country?->countryCode;        // 'US'
ClientLocator::lookupCountry()->city;                  // null — other editions are cleared
app(\SameOldNick\Geolocator\Contracts\ClientLocator::class)->lookup(); // the same fake
```

- `lookup()` returns the pinned result as-is; `lookupCountry()`, `lookupCity()` and `lookupAsn()` return
  it with the editions that were not requested cleared, as the real locators do.
- `ClientLocator::fake()` with no argument answers every lookup with an empty result for `0.0.0.0`.
- The fake implements Laravel's `Fake` marker, so `ClientLocator::isFake()` reports it, and
  `ClientLocator::swap(app(ClientLocatorManager::class))` hands the facade back to the real manager.
- The fake rebinds the contract only. The concrete `ClientLocatorManager` — and therefore the
  `geolocate` request macro, which resolves the manager directly — keeps using the configured locator.
  To cover the macro, register the driver it should call and point the config at it:

```php
Geolocator::extend('recording', fn () => $recordingDriver);
config()->set('geolocator.clients.ip.driver', 'recording');
Geolocator::forgetDrivers();
```

To exercise the `headers` locator for real, switch the config and send the headers — no fake and no
database needed:

```php
config()->set('geolocator.client', 'headers');
ClientLocator::forgetDrivers();

$response = $this->get('/where-am-i', [
    'X-IP2Location-Country-Code' => 'US',
]);
```

## Faking a database reader

The fake above replaces the geolocator. To exercise the real ip-location-db driver instead, replace the
reader it opens:

- `SameOldNick\Geolocator\Drivers\Fake\FakeReader` implements the same `Contracts\Reader` interface as the real reader, returns generated records, and supports `mock()` with the same glob and wildcard matching rules as the fake geolocator.
- The driver resolves each edition's reader from a `Contracts\ReaderProvider`. The shipped providers extend `AbstractReaderProvider`, so binding one of them to a subclass that returns a `FakeReader` is the seam to replace.
- Do not mock the concrete reader: it is a `readonly` class, so Mockery cannot subclass it. Bind the provider to return a `FakeReader` or another `Contracts\Reader` implementation instead.

## But a fake is not a fixture

A mocked lookup never opens a `.mmdb` file, so nothing in the suite proves the driver reads a real database correctly. Keep at least one lookup against a real database — in a staging environment, or in a test gated on the file being present.
