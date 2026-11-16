Implement `SameOldNick\Geolocator\Contracts\Geolocator` and register it with `extend()`:

```php
use SameOldNick\Geolocator\Contracts\Geolocator as GeolocatorContract;
use SameOldNick\Geolocator\DTOs\LocationResult;
use SameOldNick\Geolocator\Facades\Geolocator;

class MyGeolocator implements GeolocatorContract
{
    public function lookup(string $ip): LocationResult { /* ... */ }

    public function lookupCountry(string $ip): LocationResult { /* ... */ }

    public function lookupCity(string $ip): LocationResult { /* ... */ }

    public function lookupAsn(string $ip): LocationResult { /* ... */ }
}

Geolocator::extend('my-driver', fn ($app) => new MyGeolocator());
```

Select it with `GEOLOCATOR_DRIVER=my-driver`, or by setting `geolocator.driver` in the config file. The
`geolocate` request macro does **not** use it: the macro goes through a client locator, which resolves
its own driver from `geolocator.clients.ip.driver`. To have client lookups use `my-driver`, set that key
too, or select a client locator that delegates to the geolocator you want. See
[Client location](Client-Location).

## Custom client locators

A client locator locates the caller, so it takes no address: it reads the request. It has its own
contract, its own manager and its own facade:

```php
use SameOldNick\Geolocator\Contracts\ClientLocator as ClientLocatorContract;
use SameOldNick\Geolocator\DTOs\LocationResult;
use SameOldNick\Geolocator\Facades\ClientLocator;

class TenantClientLocator implements ClientLocatorContract
{
    public function lookup(): LocationResult { /* ... */ }

    public function lookupCountry(): LocationResult { /* ... */ }

    public function lookupCity(): LocationResult { /* ... */ }

    public function lookupAsn(): LocationResult { /* ... */ }
}

ClientLocator::extend('tenant', fn ($app) => new TenantClientLocator());
```

Select it with `GEOLOCATOR_CLIENT=tenant`, or per call: `$request->geolocate(driver: 'tenant')`.

A name resolves through a registered creator or a `createXDriver()` method on
`SameOldNick\Geolocator\ClientLocatorManager` — the shipped names are `ip` and `headers` — and anything
else throws `InvalidArgumentException: Driver [x] not supported.`; the container is not consulted.

The manager is a **scoped** binding, so one instance is reused for the request and discarded afterwards.
Read the request lazily inside the lookup methods (`request()->ip()`, `request()->headers`) rather than
capturing it in the constructor, or an Octane process or queue worker will serve the previous request's
data.

## How a driver name is resolved

A name is resolved either by a registered creator (as above) or by a `createXDriver()` method on the
manager. Any other name throws `InvalidArgumentException: Driver [x] not supported.` — the container is
not consulted, so a container binding alone will not register a driver. Both managers behave this way:
`GeolocatorManager` for the four address lookups, `ClientLocatorManager` for the client lookups.

## Replace, don't fork

Before writing a driver, check whether the shipped one can be extended instead: the reader providers in
`SameOldNick\Geolocator\Drivers\IPLocationDB\Providers` are the seam for changing how a database file is
opened, and the `Support` helpers (`CountryHelper`, `IPAddressHelper`) cover the country-code and
address handling. See [Testing](Testing) for swapping either of them in a test.

Each provider takes its two database paths through the constructor (`#[Config]` attributes on the
shipped ones), and throws `Drivers\IPLocationDB\Exceptions\MissingDatabaseConfiguration` when a path is
not configured at all. A subclass that adds an edition or overrides `getDatabasePath()`/`createReader()`
is bound in place of the shipped provider; see [Testing](Testing#faking-a-database-reader).
