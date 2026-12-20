# Snowflakes

Snowflakes is a [PHP](https://php.net/) and [Composer](https://getcomposer.org/) package that provides:
 * A simple 128-bit id generator.
 * Methods to convert snowflakes ID into string

Snowflakes produces 128-bit and time-ordered ids. They run one on each node in infrastructure and will generate conflict-free ids on-demand without coordination.

The project is inspired by [Twitter's Snowflake](https://github.com/twitter/snowflake) and [Go implementation of Discord](https://github.com/bwmarrin/snowflake) but extended to 128-bit and not compatible with Twitter's Snowflake. This library provides a basis for id generation but not a service for handing out ids nor node id coordination.

## Getting Started

### Installation

```sh
composer require progamesigner/snowflakes
```

### Usage

```php
use ProGameSigner\Snowflakes\Node;

$node = new Node($worker_id);

$some_id = $node->next()->toString();
```

If you are using [Laravel](https://laravel.com/), you can use `SnowflakesServiceProvider` shipped with this package. Configure `worker id` with `config('services.snowflakes.id', $worker_id)` and get snowflake with `resolve('snowflakes')->next()`.

### Format

Snowflakes ids are 128-bits wide described here from most significant to least significant bits:
* timestamp (64-bit) - milliseconds since the epoch (Jan 1 1970)
* node id(48-bit) - a configurable node id
* sequence (16-bit) - usually 0, increasing when more than one request in the same millisecond and reset to 0 when clock ticks forward

#### System Clock Dependency

You should use NTP to keep your system clock accurate. Snowflakes holds requests when non-monotonic clock detected. To run in a mode where NTP not move the clock backwards, see http://wiki.dovecot.org/TimeMovedBackwards#Time_synchronization for tips on how to do this.

## Related Projects

* [progamesigner/snowflakes-gem](https://github.com/progamesigner/snowflakes-gem)

## Maintainers

[@progamesigner](https://github.com/progamesigner).

## Contribute

 1. **Fork** the repo on GitHub
 2. **Clone** the project to your own machine
 3. **Commit** changes to your own branch
 4. **Push** your work back up to your fork
 5. Submit a **Pull request** so that I can review your changes

## License
[Apache License 2.0](LICENSE) © Yang Sheng Han

## Releases

Set the product version in `VERSION` (without the `v` prefix), then merge the change to `main`.
Checks test and package pull requests and pushes to `main`. After the same commit
has passed the `main` push checks, push its matching `v<version>` tag to create a
GitHub Release automatically. Deleted tags and commits without successful `main`
checks cannot release. Prerelease versions create prereleases.

Release reruns compare published assets with the rebuilt package and fail if they
differ. Draft assets can be replaced before publication. Packages are attached to
GitHub Releases; this workflow does not publish to external package registries.
