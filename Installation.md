Follow these steps to install `swbench` on your own machine, a continuous integration server, or a dedicated load-testing generation server.

## Requirements

* PHP 8.1+ with at least the json, dom, zlib and curl extensions
* Docker or Locust directly installed via pip (See executionMode configuration)

## Steps

1. Checkout this repository

```
git clone git@github.com:tideways/shopware6-benchmarking.git swbench
```

2. Install Composer dependencies

```
cd swbench
composer install
```

Note: You need Composer v2 or higher installed. See [their documentation](https://getcomposer.org/download/).

3. Add bin folder to `$PATH`

Note: This step is optional, you can run sw-bench directly from the bin directory.

Either symlink `bin/sw-bench` into `/usr/local/bin` or add `bin/` directory to the `$PATH` environment variable:

```
ln -s /path/to/swbench/bin/sw-bench /usr/local/bin/sw-bench
```

4. Initialize your first benchmarking profile

sw-bench allows you to store multiple profiles for benchmarking, so that you can test different projects or the same project with different configuration. The configuration for a profile is stored in a JSON file and you can generate a new profile file with the `init` command:

```
php bin/sw-bench init -c my_site_50p_guests.json
```

See [Configuration](Configuration) on the various way to configure a benchmarking profile.

# Setup Worker machine

A worker machine that runs the benchmarks has the following requirements:

* Locust + locust-plugins (pip package)
* PHP 8.1 + optionally [hdrhistogram-php](https://github.com/beberlei/hdrhistogram-php) package
* wkhtmltopdf

Alternatively you can skip Locust requirements if you use Docker as execution mode.

To install these components on Ubuntu:

```
sudo pip3 install locust locust-plugins
sudo apt install wkhtmltopdf
sudo apt install php8.1-cli php8.1-zip php8.1-curl php8.1-xml
```

PDF generation may offer better results with [wkhtmltopdf built directly by the authors](https://wkhtmltopdf.org/) instead of a distribution.
