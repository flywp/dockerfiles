ARG PHP_VERSION=8.3

# Build image: the production PHP image (Composer, WP-CLI, full extension set)
# with Node.js + package managers layered on top. Used to run application build
# steps — composer install, npm/yarn/pnpm install, and asset builds (Vite, etc.)
# — in a single ephemeral container during deployment. Runtime containers
# (php-fpm, nginx) stay lean; this image is build-time only.
#
# Because it is FROM meghsh/php:${PHP_VERSION}, the PHP version and the full set
# of PHP extensions match runtime exactly, so `composer install` platform checks
# pass without --ignore-platform-reqs.
# Set PHP_IMAGE to build on a test tag of the PHP image.
ARG PHP_IMAGE=meghsh/php:${PHP_VERSION}
FROM ${PHP_IMAGE}

LABEL maintainer="Tareq Hasan <tareq@wedevs.com>"

# Switch to root to install system + global packages.
USER root

# Node.js, npm, and the common package managers (yarn, pnpm).
# pnpm is pinned to 11: pnpm 12 installs a shim with no shebang that its install script must
# replace with a native binary. In this image the shim stays, so `pnpm` fails with "exec format error".
# pnpm 11 needs Node.js 22.13+. The PHP 7.4 and 8.0 images (Alpine 3.16) have Node.js 16, so they get pnpm 8.
# Installed globally under /usr/local so they are runnable by any UID — deploys
# run this image as the site's uid:gid (--user) so build artifacts (vendor/,
# node_modules/, public/build) are written into the bind-mounted release with
# correct ownership.
RUN apk add --no-cache nodejs npm \
    && PNPM=$(node -e 'const [a, b] = process.versions.node.split(".").map(Number); console.log(a > 22 || (a === 22 && b >= 13) ? "pnpm@11" : "pnpm@8")') \
    && npm install -g --force yarn "$PNPM" \
    && npm cache clean --force \
    && rm -rf /var/cache/apk/* /root/.npm /home/www-data/.npm

# Plain tool image: drop the inherited php-fpm entrypoint so the image just runs
# the command it is given (composer / npm / bash -c '...').
ENTRYPOINT []
USER www-data
WORKDIR /var/www/html
CMD ["bash"]
