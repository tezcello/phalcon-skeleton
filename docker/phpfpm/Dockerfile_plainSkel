ARG PHP_VERSION=8.4

FROM debian:trixie
ARG PHP_VERSION

ENV TZ=Asia/Tokyo \
    PHP_INI_SCAN_DIR=:/etc/php.extra.d \
    DEBIAN_FRONTEND=noninteractive

# 1. basic packages
RUN set -eux; \
    apt-get update; \
    apt-get upgrade -y; \
    mkdir -p -m 777 /etc/php.extra.d; \
    apt-get install -y \
        curl \
        git \
        unzip \
        procps \
        lsof; \
    rm -rf /var/lib/apt/lists/*; \
    apt-get clean

# 2. PHP & ext
RUN set -eux; \
    apt-get update; \
    apt-get install -y \
        php${PHP_VERSION}-fpm \
        php${PHP_VERSION}-cli \
        php${PHP_VERSION}-mbstring \
        php${PHP_VERSION}-gd \
        php${PHP_VERSION}-curl \
        php${PHP_VERSION}-mysql \
        php${PHP_VERSION}-xml \
        php${PHP_VERSION}-intl \
        php${PHP_VERSION}-zip \
        php${PHP_VERSION}-bcmath \
        php${PHP_VERSION}-gettext \
        php${PHP_VERSION}-opcache; \
    rm -rf /var/lib/apt/lists/*; \
    apt-get clean

#RUN sed -i 's|listen = /run/php/php${PHP_VERSION}-fpm.sock|listen = 9000|' /etc/php/{PHP_VERSION}/fpm/pool.d/www.conf
RUN sed -i "s|listen = /run/php/php${PHP_VERSION}-fpm.sock|listen = 9000|" /etc/php/${PHP_VERSION}/fpm/pool.d/www.conf
    
# 3. build packages
RUN set -eux; \
    apt-get update; \
    apt-get install -y \
        php${PHP_VERSION}-dev \
        build-essential; \
    rm -rf /var/lib/apt/lists/*; \
    apt-get clean

# 4. PIE
RUN set -eux; \
    curl -L -O https://github.com/php/pie/releases/download/1.4.2/pie.phar; \
    chmod +x pie.phar; \
    mv pie.phar /usr/local/bin/pie

# 6. Composer
RUN set -eux; \
    mkdir /root/composer; cd /root/composer; \
    php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"; \
    php composer-setup.php --install-dir=/usr/local/bin --filename=composer; \
    chmod +x /usr/local/bin/composer; \
    cd /root; rm -rf composer; \
    cd /

# 7. msmtp
RUN set -eux; \
    apt-get update; \
    apt-get install -y msmtp msmtp-mta; \
    mkdir -p /var/www/html/logs; \
    touch /var/www/html/logs/msmtp.log; \
    chmod 666 /var/www/html/logs/msmtp.log; \
    rm -rf /var/lib/apt/lists/*; \
    apt-get clean

COPY ./msmtprc.txt /etc/msmtprc

# 5. PIE
RUN set -eux; \
    export CFLAGS="-Wno-incompatible-pointer-types"; \
    pie install xdebug/xdebug;
    


CMD ["sh", "-c", "exec php-fpm8.4 -F"]

# Swap
# fallocate -l 4G /swapfile
# chmod 600 /swapfile
# mkswap /swapfile
# swapon /swapfile