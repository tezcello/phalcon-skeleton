ARG NGINX_VERSION=stable

FROM nginx:${NGINX_VERSION}

ENV TZ=Asia/Tokyo

RUN mkdir -p /var/www/html/logs && \
    touch /var/www/html/logs/access.log && \
    touch /var/www/html/logs/error.log && \
    chmod 777 /var/www/html/logs && \
    chmod 666 /var/www/html/logs/access.log && \
    chmod 666 /var/www/html/logs/error.log \
    
# nginx コンテナ内では特に追加の設定は不要
# 設定ファイルは docker-compose でマウント
