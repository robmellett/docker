# Docker Versions

You can use the following docker images

## Base

These images are based on [Baseimage-docker](https://github.com/phusion/baseimage-docker) which only consumes 8.3 MB RAM and is much more powerful than Busybox or Alpine. See why below.

Baseimage-docker is a special Docker image that is configured for correct use within Docker containers. It is Ubuntu, plus:

- Modifications for Docker-friendliness.
- Administration tools that are especially useful in the context of Docker.
- Mechanisms for easily running multiple processes, without violating the Docker philosophy.
- You can use it as a base for your own Docker images.
- [So you're building a Docker image. What might be wrong with it?
  ](https://phusion.github.io/baseimage-docker)

You can use the image with:

- `robmellett/base`

## PHP

These are based on the [Laravel Sail ](https://laravel.com/docs/8.x/sail) images provided by Taylor Otwell.

You can use the image with:

- `robmellett/php-84`
- `robmellett/php-83`
- `robmellett/php-82`
- `robmellett/php-81`
- `robmellett/php-80` (No Longer maintained)
- `robmellett/php-74` (No Longer maintained)

### How these images stay up to date

The PHP images are kept in sync with upstream [Laravel Sail](https://github.com/laravel/sail) automatically — there's no need to bump them by hand:

1. **Weekly Sail sync (Wednesdays).** `.github/workflows/automatic-upgrades.yml` runs every Wednesday at 00:00 UTC (`0 0 * * 3`). It checks out `laravel/sail`, copies each `runtimes/8.x/*` directory over the matching `src/php8x/` folder in this repo, and opens a PR titled *"[Weekly] Laravel Sail Docker Image Update"* via [`peter-evans/create-pull-request`](https://github.com/peter-evans/create-pull-request). Review the diff and merge if it looks sane.
2. **Image rebuild on merge.** Merging that PR into `master` triggers `.github/workflows/build-php.yml`, which builds the `php-81`…`php-85` images in a matrix and pushes them to Docker Hub as `robmellett/php-<version>:latest`.
3. **Weekly rebuild safety net (Sundays).** `build-php.yml` also runs on its own schedule (`0 0 * * 0`) every Sunday, so the published images get a fresh rebuild against the latest base layers even if no Sail PR landed that week.

If you ever need to run the sync manually — e.g. to test a Sail change locally before the Wednesday cron — there's a script that mirrors what the workflow does:

```shell
sh src/scripts/update-sail.sh
```

If you need to install a Laravel project's dependencies without php / composer on your machine. The following command will assist you.

```shell
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v $(pwd):/var/www/html \
    -w /var/www/html \
    laravelsail/php84-composer:latest \
    composer install --ignore-platform-reqs
```    

## PHP CLI

A lightweight `php:8.5-cli` image bundled with Composer, the Laravel installer and Node, intended for running `php`, `composer` and `laravel new` against a project directory without installing PHP or Node on the host.

- **No host PHP install.** No Homebrew/apt PHP, no `php.ini` tweaking, no PECL extensions to compile. Uninstall by deleting the image.
- **Per-project PHP versions.** Swap `robmellett/php-85-cli` for a different tag per project — no `phpenv`/`asdf` juggling.
- **Reproducible across machines.** The image is identical on your laptop, a colleague's machine, and CI. "Works on my machine" stops being a PHP-version problem.
- **Composer included.** No separate Composer install or signature-verification ritual on every host.
- **`laravel new` included.** The Laravel installer plus Node 24 (npm, pnpm, bun and yarn) can scaffold an app and build a starter kit's frontend, e.g. `laravel new example-app --react`.
- **Cheap and disposable.** `--rm` means each invocation is ephemeral — nothing leaks onto the host.
- **Matches CI.** The same image you run locally is what runs in GitHub Actions, so local passes mean CI passes (for PHP-version reasons, at least).

The aliases below hide the `docker run` ceremony so it feels exactly like a native install.

You can use the image with:

- `robmellett/php-85-cli`


### Usage

Run a one-off command by mounting the project into `/app`:

```shell
docker run --rm -it \
    --user "$(id -u):$(id -g)" \
    -v "$(pwd)":/app \
    robmellett/php-85-cli:latest composer install
```

### Shell aliases

To make the container feel like a locally-installed PHP toolchain, add a wrapper function and aliases to your `~/.zshrc` (or `~/.bashrc`):

```shell
phpcli() {
  docker run --rm -it \
    --user "$(id -u):$(id -g)" \
    -v "$(pwd)":/app \
    -w /app \
    robmellett/php-85-cli:latest "$@"
}

alias php='phpcli php'
alias composer='phpcli composer'
alias laravel='phpcli laravel'
alias phpunit='phpcli php vendor/bin/phpunit'
alias pest='phpcli php vendor/bin/pest'
```

Reload your shell (`source ~/.zshrc`) and then `php -v`, `composer install`, `phpunit`, `laravel new example-app`, etc. all run inside the container against the current working directory. Matching the container user to your host UID/GID keeps file ownership correct and avoids Git's "dubious ownership" warnings.

`laravel new` also needs a writable home directory for npm and git. With `--user` set to a UID the image doesn't know, `$HOME` falls back to `/`, which isn't writable. Add `--tmpfs "$HOME:exec,uid=$(id -u),gid=$(id -g)" -e HOME="$HOME"` to the function for a throwaway home owned by you. For `--git`, also mount your git config read-only, e.g. `-v ~/.config/git/config:/etc/phpcli/gitconfig:ro -e GIT_CONFIG_GLOBAL=/etc/phpcli/gitconfig`.

## PHP CI

Minimal Alpine-based images for running test suites and static analysis in CI. Where `php-85-cli` is a local developer toolchain (Node, the Laravel installer, an interactive shell), these strip back to just what a build needs: PHP, Composer and a coverage driver.

- `robmellett/php-84-ci`
- `robmellett/php-85-ci`

### What's in them

Built on `php:<version>-cli-alpine` with Composer 2 copied from the official `composer` image, plus:

- **Extensions:** `bcmath`, `intl`, `pcntl`, `pdo_mysql`, `pdo_pgsql`, `zip`, `redis`, and the built-in `pdo_sqlite` / `sqlite3`.
- **Postgres client:** `psql` (from Alpine's `postgresql-client`), so jobs can create/seed databases or wait for a Postgres service container to come up.
- **Coverage:** `pcov`, installed but disabled (`pcov.enabled = 0`). Turn it on per-run rather than paying for it on every test — see below.
- **`memory_limit = -1`,** so PHPStan/Larastan and Composer don't fall over on large projects.
- **`git config --global --add safe.directory '*'`,** because CI checkouts usually aren't owned by the container user.
- **`git` plus `openssh-client`,** so Composer can pull private packages over SSH remotes. Alpine's `git` doesn't bring an SSH client with it.

Deliberately *not* included: Node, Xdebug, the MySQL client, `gd`/`imagick`, a web server, or a supervisor. If a job needs those, use `robmellett/php-84` instead.

> **Note:** these are musl (Alpine) builds, so they're not byte-for-byte the same runtime as the Ubuntu-based `robmellett/php-8x` production images. That's the trade for the smaller image; for the vast majority of test suites it makes no difference.

### Usage in GitHub Actions

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    container: robmellett/php-85-ci:latest
    steps:
      - uses: actions/checkout@v6
      - run: composer install --prefer-dist --no-progress
      - run: php vendor/bin/pest
```

To collect coverage, enable `pcov` for that step only:

```yaml
      - run: php -d pcov.enabled=1 vendor/bin/pest --coverage
```

### Usage locally

```shell
docker run --rm -it \
    --user "$(id -u):$(id -g)" \
    -v "$(pwd)":/app \
    robmellett/php-85-ci:latest php vendor/bin/phpunit
```

Both images are built and pushed by `.github/workflows/build-php-ci.yml` on every push to `master`, and rebuilt weekly on Sundays (`0 0 * * 0`) so they pick up upstream base-image patches.

## Hasura CLI

You can use the image with:

This will download and install the [Hasura CLI](https://hasura.io/docs/2.0/hasura-cli/overview/).

- `robmellett/hasura-cli`

## Docker

You can build docker images locally by running the following.

```
docker build -t robmellett/<name-of-container>:latest .
```
