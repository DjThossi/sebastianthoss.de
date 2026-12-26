FROM php:7.4

RUN mv "$PHP_INI_DIR/php.ini-development" "$PHP_INI_DIR/php.ini" && \
    echo 'date.timezone = Europe/Berlin' >> "$PHP_INI_DIR/php.ini"

# Debian 11 (Bullseye) is archived, so point apt to archive.debian.org
RUN for f in /etc/apt/sources.list /etc/apt/sources.list.d/*; do \
        [ -f "$f" ] && sed -i -E 's#https?://(deb|security)\.debian\.org#http://archive.debian.org#g' "$f"; \
    done; \
    echo 'Acquire::Check-Valid-Until "false";' > /etc/apt/apt.conf.d/99archive

RUN apt-get update && apt-get install -my \
    git \
    imagemagick \
    zip \
    && rm -rf /var/lib/apt/lists/*

COPY ./_docker/php/composer-installer.sh /tmp/
RUN /tmp/composer-installer.sh && rm /tmp/composer-installer.sh

WORKDIR /var/www

CMD bash