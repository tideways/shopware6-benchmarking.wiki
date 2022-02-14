You can run locust in two different execution modes: docker or local. By default the locust command is run through a Docker container to provide isolation and greatest possible support accross Linux and Mac platforms.

Recommendations:
- On Linux based systems, run sw-bench in "local" mode
- On Max/Windows systems, run sw-bench in "docker" mode

Change the execution mode:

```
php8.1 bin/sw-bench global-config executionMode local
php8.1 bin/sw-bench global-config executionMode docker
```