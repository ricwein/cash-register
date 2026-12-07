ARG PHP_VERSION=8.6
ARG APP_ENV

##############################
###        PHP BASE        ###
##############################
FROM php:${PHP_VERSION}-fpm-alpine AS php-base

ADD --chmod=0755 https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions /usr/local/bin/
RUN install-php-extensions bcmath ctype iconv intl opcache pdo_mysql zip gd @composer

ARG TZ=${TZ:-UTC}
ENV TZ=${TZ}
RUN echo "date.timezone = ${TZ}" > $PHP_INI_DIR/conf.d/tzone.ini

WORKDIR /app

COPY composer.json composer.lock ./
COPY .env ./.env
COPY bin ./bin
COPY config ./config
COPY migrations ./migrations
COPY public ./public
COPY src ./src
COPY templates ./templates
COPY tests ./tests
COPY translations ./translations

ENV COMPOSER_ALLOW_SUPERUSER=1

COPY docker/php-fpm/php-fpm.conf /usr/local/etc/php-fpm.d/zz-docker.conf
COPY docker/php-fpm/php.ini $PHP_INI_DIR/conf.d/symfony.ini
COPY docker/php-fpm/opcache.ini $PHP_INI_DIR/conf.d/

RUN if [ "$APP_ENV" = "prod" ] ;  \
    then ln -sf "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini" ; \
    else ln -sf "$PHP_INI_DIR/php.ini-development" "$PHP_INI_DIR/php.ini" ; fi
RUN if [ "$APP_ENV" = "prod" ] ;  \
    then composer install --prefer-dist --no-progress --no-interaction --optimize-autoloader --no-scripts --no-dev ; \
    else composer install --prefer-dist --no-progress --no-interaction --optimize-autoloader --no-scripts ; fi
RUN if [ "$APP_ENV" = "prod" ] ; then composer dump-autoload --classmap-authoritative --no-dev ; fi
RUN php bin/console --no-debug --no-ansi --no-cleanup assets:install public


#############################
###     ASSETS BASE       ###
#############################
FROM node AS encore-base

WORKDIR /app
COPY ./assets ./assets
COPY --from=php-base /app/vendor ./vendor
COPY --from=php-base /app/public/bundles ./public/bundles
COPY .npmrc package.json package-lock.json tsconfig.json webpack.config.mjs postcss.config.js composer.json composer.lock ./

RUN npm install --force --frozen-lockfile --ignore-scripts


#############################
###        ASSETS         ###
#############################
FROM encore-base AS encore

ARG APP_ENV
ENV APP_ENV=${APP_ENV}

RUN npm audit --audit-level=high
RUN npm run $([ "${APP_ENV}" = "test" ] || [ "${APP_ENV}" = "dev" ] && echo "dev" || echo "build")


###################################
###      ENCORE DEV (watch)     ###
###################################
FROM encore-base AS encore-dev

CMD ["npm", "run", "watch"]


############################
###        NGINX         ###
############################
FROM nginx AS cash-register_nginx

WORKDIR /app
COPY public ./public
COPY --from=encore /app/public/build ./public/build
COPY --from=encore /app/public/bundles ./public/bundles
COPY docker/nginx/nginx.conf /etc/nginx/conf.d/default.conf


#############################
###        PHP-FPM        ###
#############################
FROM php-base AS cash-register_php-fpm

ARG APP_ENV
ENV APP_ENV=${APP_ENV}
ARG APP_SECRET
ENV APP_SECRET=${APP_SECRET}

USER root
RUN apk add --update --no-cache \
    acl fcgi file gd gettext gnu-libiconv

COPY docker/php-fpm/docker-entrypoint.sh /usr/local/bin/docker-entrypoint
RUN chmod +x /usr/local/bin/docker-entrypoint && sync

COPY docker/php-fpm/docker-healthcheck.sh /usr/local/bin/docker-healthcheck
RUN chmod +x /usr/local/bin/docker-healthcheck
HEALTHCHECK --interval=10s --timeout=3s --retries=3 CMD ["docker-healthcheck"]

COPY --from=encore /app/public/build ./public/build

RUN mkdir -p var/cache var/log public/uploads && chmod -R 777 var/cache var/log public/uploads && sync

RUN sed -i -e "s/APP_SECRET=.*/APP_SECRET=${APP_SECRET}/g" ./.env

ENTRYPOINT ["docker-entrypoint"]
CMD [ "php-fpm" ]


###################################
###        PHP-FPM-DEBUG        ###
###################################
FROM cash-register_php-fpm AS cash-register_php-fpm-debug

RUN install-php-extensions xdebug
COPY docker/php-fpm/xdebug.ini $PHP_INI_DIR/conf.d/
