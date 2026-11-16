Offline IP geolocation for Laravel — country, city and ASN — backed by local MaxMind databases.
Lookups are file reads, so nothing touches the network; only the update command downloads anything.

The package is [`sameoldnick/laravel-geolocator`](https://github.com/SameOldNick/laravel-geolocator).
Start with the [README](https://github.com/SameOldNick/laravel-geolocator#readme) for the requirements,
the installation and a quick start, then come back here for the detail.

## Pages

| Page                                 | What it covers                                                                         |
| ------------------------------------ | -------------------------------------------------------------------------------------- |
| [Installation](Installation)         | Requirements, publishing the config, downloading the databases, deployment notes       |
| [Configuration](Configuration)       | Every environment variable, and the licensing of the redistributed data                |
| [Usage](Usage)                       | Entry points, the four lookups, reading a result and empty results                     |
| [Client location](Client-Location)   | The `ClientLocator` facade, the `ip` and `headers` locators, and the `geolocate` macro |
| [Testing](Testing)                   | `Geolocator::fake()`, `ClientLocator::fake()`, mocks and glob patterns, faking a reader |
| [Custom drivers](Custom-Drivers)     | Implementing a geolocator or client locator and registering it with the manager        |
| [Database updates](Database-Updates) | The update command, the schedule, the events and the progress callback                 |
| [Troubleshooting](Troubleshooting)   | What throws, what returns an empty result, and the symptoms in between                 |
| [AI guidelines](AI-Guidelines)       | The Laravel Boost guideline and skill the package ships                                |
