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

# All Settings

These are the configuration settings:

| Setting | Description |
| --- | --- |
| scenario.title | The title is used in the generated HTML/PDF reports in large letters to describe what the scenario is about
| scenario.description | The description can be used to explain in more detail how the scenario is setup, for example Shopware, configuration or hardware specific details are interesting here, so that readers of the report will know the context of the results.
| scenario.duration | The duration of the load test is specified here, it is recommended to keep it at `60m` (60 minutes).
| scenario.host | The HTTP domain of the Shopware 6 shop that is tested. This is required and used for accessing the shop during the benchmark.
| scenario.concurrentThreads | Maximum number of potentially concurrent requests against the shop during the benchmark. The higher this number, the higher the number of requests/minute will be during the benchmark. There is no 1:1 relation between concurrent threads and resulting requests, since it depends on the share of different kinds of users as well. For a small shop 10-20 is good, for a medium sized shop 20-50 and for larger shops you need to experiement to arrive at a number that simulates your own traffic well.
| scenario.userSpawnRate | A benchmark does not begin with 100% of all concurrent threads running, instead the spawn rate defines in seconds at which time a new user will be created until the limit is arrived.
| scenario.browsingGuestRatio | The percentage of users that are only browsing the shop and stay a guest user by not logging in or registering a new account. These guests often get served cached pages with great performance. The percentage of non guest users is assumed to either log into an existing user or register a new account based on the next config variable.
| scenario.browsingAccountsNewRatio | Percentage of the non-guest users how register a new account during browsing. All other non-guest users are logging into an existing user from the benchmark profiles `users.csv` file.

# Fixtures

## users.csv - Users to log into during benchmark