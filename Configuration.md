The `sw-bench` configuration allows to set various information on how a benchmark is setup to run.

The most important information being the ratio of guests to logged in users during browsing and checkout, as well as various other options to control the behavior of the simulated users.

A newly generated configuration file looks like this:

```
{
    "scenario": {
        "title": "Benchmarking https:\/\/shopware-demo.tideways.io",
        "duration": "60m",
        "host": "https:\/\/shopware-demo.tideways.io",
        "description": "",
        "concurrentThreads": 10,
        "userSpawnRate": 1,
        "browsingGuestRatio": 90,
        "browsingAccountsNewRatio": 0,
        "checkoutGuestRatio": 50,
        "checkoutAccountsNewRatio": 50,
        "conversionRatio": 5,
        "cartAbandonmentRatio": 5,
        "filtererMinFilters": 3,
        "filtererMaxFilters": 5,
        "filtererVisitProductRatio": 10,
        "maxPaginationSurfing": 3
    },
    "shopware": {
        "version": "",
        "phpVersion": "",
        "serverHardware": ""
    },
    "tideways": {
        "apiToken": "",
        "project": "",
        "apiKey": "",
        "environment": "production",
        "traceSampleRate": 0
    }
}
```

