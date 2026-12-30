ARG PHP_VERSION=7.4
# Base for the builder and final stages. Set it to use an image built by build-base.yml.
ARG BASE_IMAGE=php:${PHP_VERSION}-fpm-alpine

# Stage for Composer
FROM php:${PHP_VERSION}-cli-alpine AS composer_builder
RUN apk add --no-cache curl \
    && curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer \
    && rm -rf /var/cache/apk/*

# Stage for WP-CLI
# A pinned release, not the nightly build. The nightly build changed how `wp plugin` runs
# (WordPress admin context) on sites that already ran, with no test (flywp/flywp-client-issues#191).
# 3.0.x has the fix for `wp core download` on WordPress 7 (https://github.com/wp-cli/wp-cli/issues/6396).
# Change WP_CLI_VERSION here, in openlitespeed/Dockerfile and in both *-structure-test.yaml files together.
FROM php:${PHP_VERSION}-cli-alpine AS wpcli_builder
ARG WP_CLI_VERSION=3.0.1
COPY wp-cli-packages.json /root/.wp-cli/packages/composer.json
RUN apk add --no-cache curl unzip \
    && curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer \
    && curl -fsSLo wp-cli.phar "https://github.com/wp-cli/wp-cli/releases/download/v${WP_CLI_VERSION}/wp-cli-${WP_CLI_VERSION}.phar" \
    && echo "$(curl -fsSL "https://github.com/wp-cli/wp-cli/releases/download/v${WP_CLI_VERSION}/wp-cli-${WP_CLI_VERSION}.phar.sha512")  wp-cli.phar" | sha512sum -c - \
    && chmod +x wp-cli.phar \
    && mv wp-cli.phar /usr/local/bin/wp \
    && cd /root/.wp-cli/packages \
    && composer require wp-cli/doctor-command:^3 --prefer-dist --no-interaction \
    && mkdir -p /home/www-data/.wp-cli \
    && mv /root/.wp-cli/packages /home/www-data/.wp-cli/ \
    && chown -R www-data:www-data /home/www-data/.wp-cli \
    && rm -rf /var/cache/apk/*

# Main build stage
FROM ${BASE_IMAGE} AS builder

LABEL maintainer="Tareq Hasan <tareq@wedevs.com>"

# Install build dependencies
RUN set -e && \
    apk add --no-cache --virtual .build-deps \
    autoconf g++ make bash sed ghostscript mysql-client imagemagick shadow msmtp unzip linux-headers \
    freetype-dev icu-dev openssl-dev imagemagick-dev libjpeg-turbo-dev libwebp-dev libpng-dev libzip-dev libssh2-dev git lz4-dev libxpm-dev

# Install the Microsoft ODBC driver for SQL Server (Linux)
RUN apk add --no-cache ca-certificates wget gnupg && \
    ARCH=$(uname -m) && \
    case $ARCH in x86_64) ARCH="amd64";; aarch64|arm64) ARCH="arm64";; *) echo "Unsupported architecture: $ARCH" && exit 1;; esac && \
    wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --import - && \
    wget "https://download.microsoft.com/download/9dcab408-e0d4-4571-a81a-5a0951e3445f/msodbcsql18_18.6.1.1-1_${ARCH}.apk" && \
    wget "https://download.microsoft.com/download/9dcab408-e0d4-4571-a81a-5a0951e3445f/msodbcsql18_18.6.1.1-1_${ARCH}.sig" && \
    wget "https://download.microsoft.com/download/b60bb8b6-d398-4819-9950-2e30cf725fb0/mssql-tools18_18.6.1.1-1_${ARCH}.apk" && \
    wget "https://download.microsoft.com/download/b60bb8b6-d398-4819-9950-2e30cf725fb0/mssql-tools18_18.6.1.1-1_${ARCH}.sig" && \
    gpg --verify msodbcsql18_18.6.1.1-1_${ARCH}.sig msodbcsql18_18.6.1.1-1_${ARCH}.apk && \
    gpg --verify mssql-tools18_18.6.1.1-1_${ARCH}.sig mssql-tools18_18.6.1.1-1_${ARCH}.apk && \
    apk add --allow-untrusted msodbcsql18_18.6.1.1-1_${ARCH}.apk mssql-tools18_18.6.1.1-1_${ARCH}.apk && \
    rm -f msodbcsql18_18.6.1.1-1_${ARCH}.apk msodbcsql18_18.6.1.1-1_${ARCH}.sig mssql-tools18_18.6.1.1-1_${ARCH}.apk mssql-tools18_18.6.1.1-1_${ARCH}.sig

# Retry wrapper for network installs. In /usr/local/sbin, so the final stage does not copy it.
COPY retry.sh /usr/local/sbin/retry

# Install PHP extensions using php-extension-installer
# MongoDB 2.6 needs PHP 8.2+, so PHP 8.1 stays on 2.5.11. PHP_VERSION is the base image's env (e.g. 8.1.34).
RUN case "$PHP_VERSION" in 8.1.*) MONGODB=mongodb-2.5.11 ;; *) MONGODB=mongodb ;; esac \
    && apk add --no-cache --virtual .phpize-deps $PHPIZE_DEPS \
    && retry curl -fsSL -o /usr/local/bin/install-php-extensions https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions \
    && chmod +x /usr/local/bin/install-php-extensions \
    && retry install-php-extensions bcmath curl dom exif fileinfo gd hash igbinary intl json mbstring mysqli opcache openssl pcre pdo_mysql pdo_sqlite redis shmop simplexml sodium soap sockets ssh2 tokenizer xml xmlreader xmlwriter zip zlib apcu ftp pspell pcntl $MONGODB ldap imap gmp gettext excimer ev calendar xsl sqlsrv pdo_sqlsrv pdo_pgsql

# Install imagick from its PECL release. A build from the git repository reports its
# version as "@PACKAGE_VERSION@", and WordPress then uses GD (flywp/flywp-client-issues#128).
RUN retry install-php-extensions imagick

# Install relay last; it can't load under QEMU arm64 emulation, so skip its check there
RUN if [ "$(uname -m)" = "aarch64" ]; then \
        IPE_SKIP_CHECK=1 retry install-php-extensions relay; \
    else \
        retry install-php-extensions relay; \
    fi

# Add the ionCube Loader, but do not enable it: FlyWP enables it for each site (flywp/flywp-client-issues#197).
# ionCube has no loader for Alpine on arm64, and none for PHP 8.0. Those images do not get the file.
# The license of ionCube permits distribution only together with its license file, so both go in one directory.
# ionCube answers with a web page and status 200 for a missing file, so the checksum is part of the retry.
# Change IONCUBE_VERSION here and in php-structure-test.yaml together.
ARG IONCUBE_VERSION=15.5.1
ARG IONCUBE_SHA256=5c7d7913ceca745253d4bf99df3e7d11b16db34fca4fd6dc16feccd642ecdf8b
RUN case "$(uname -m) $PHP_VERSION" in \
        aarch64*|*" 8.0."*) echo "No ionCube Loader for PHP $PHP_VERSION on $(uname -m)" ;; \
        *) set -e; \
            EXTENSION_DIR=$(php-config --extension-dir); \
            retry sh -c 'curl -fsSL --max-time 300 -o /tmp/ioncube.tar.gz "https://downloads.ioncube.com/loader_downloads/ioncube_loaders_lin-musl_x86-64_${IONCUBE_VERSION}.tar.gz" \
                && echo "${IONCUBE_SHA256}  /tmp/ioncube.tar.gz" | sha256sum -c -'; \
            tar xzf /tmp/ioncube.tar.gz -C /tmp; \
            install -m 755 "/tmp/ioncube/ioncube_loader_lin-musl_${PHP_VERSION%.*}.so" "$EXTENSION_DIR/ioncube_loader.so"; \
            install -m 644 /tmp/ioncube/LICENSE.txt "$EXTENSION_DIR/ioncube_loader.LICENSE.txt" ;; \
    esac

# Clean up build dependencies
RUN apk del .build-deps .phpize-deps \
    && rm -rf /tmp/* /var/cache/apk/*

# Set recommended PHP.ini settings and configure error logging
COPY error-logging.ini expose.ini /usr/local/etc/php/conf.d/
COPY security.ini /usr/local/etc/php/conf.d/zz-security.ini

# Configure sendmail path for MSMTP
RUN echo "sendmail_path = '/usr/bin/msmtp -t'" > /usr/local/etc/php/conf.d/mail.ini

# Copy Composer and WP-CLI from their respective stages
COPY --from=composer_builder /usr/local/bin/composer /usr/local/bin/composer
COPY --from=wpcli_builder /usr/local/bin/wp /usr/local/bin/wp
COPY --from=wpcli_builder /home/www-data/.wp-cli /home/www-data/.wp-cli

# Final stage
FROM ${BASE_IMAGE}

# Install runtime dependencies (including libraries for PHP extensions)
RUN apk add --no-cache \
    bash sed ghostscript mysql-client imagemagick shadow msmtp unzip linux-headers \
    freetype icu openssl imagemagick libjpeg-turbo libwebp libpng libzip libssh2 git libgomp \
    libssh2-dev lz4 libavif libxpm lz4-libs \
    unixodbc libpq libldap c-client snappy aspell-libs libxslt gmp && \
    rm -rf /var/cache/apk/*

# Copy built extensions and configs from the builder stage
COPY --from=builder /usr/local/etc/php /usr/local/etc/php
COPY zz-security.conf /usr/local/etc/php-fpm.d/zz-security.conf
COPY --from=builder /usr/local/lib/php/extensions /usr/local/lib/php/extensions
COPY --from=builder /usr/local/bin /usr/local/bin
COPY --from=builder /home/www-data/.wp-cli /home/www-data/.wp-cli

# Copy Microsoft ODBC driver and tools for SQL Server
COPY --from=builder /opt/microsoft /opt/microsoft
COPY --from=builder /etc/odbcinst.ini /etc/odbcinst.ini

# Ensure the entrypoint script is copied and has executable permissions
COPY docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh
RUN chmod +x /usr/local/bin/docker-entrypoint.sh

# Set pager for WP-CLI
ENV PAGER=less

# Writable home for WP-CLI and Composer, for any uid
RUN mkdir -p /home/www-data/.wp-cli /home/www-data/.composer \
    && chmod 1777 /home/www-data \
    && chmod -R a+rwX /home/www-data/.wp-cli /home/www-data/.composer
ENV HOME=/home/www-data

# Volume and User settings
VOLUME /var/www/html

USER www-data

ENTRYPOINT ["/usr/local/bin/docker-entrypoint.sh"]
CMD ["php-fpm"]