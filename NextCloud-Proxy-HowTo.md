# NextCloud

Containers and volumes:

docker run -tid --name nextcloud -p 8888:80 -p 8443:443 -v config:/config -v data:/data linuxserver/nextcloud


## VER. A

### Docker-compose

Please change the `webmaster@mydomain.com` and `nextcloud.mydomain.com` values to your values!

`docker-compose.yml`:

```
version: '3'

services:
# Letsencrypt SSL
  letsencrypt:
    image: croc/letsencrypt
    environment:
      MAIL: webmaster@mydomain.com
      ROOTDOMAIN: 0
      DOMAIN: nextcloud.mydomain.com
#     ROOTDOMAIN: 1
#     DOMAIN: mynextcloud.com
    volumes:
      - './nginx/ssl:/etc/letsencrypt'
      - './nginx/web/:/srv/www/'
      - '/etc/localtime:/etc/localtime:ro'
    stdin_open: true
    tty: true
    restart: always
# Nginx Proxy
  nginx:
    image: nginx
    depends_on:
      - letsencrypt
    volumes:
      - './nginx/ssl:/etc/nginx/ssl'
      - './nginx/config/:/etc/nginx/conf.d'
      - './nginx/web/:/srv/www/'
      - './nginx/log:/var/log/nginx'
      - '/etc/localtime:/etc/localtime:ro'
    ports:
      - '80:80'
      - '443:443'
    restart: always
# Nextcloud
  nextcloud:
    image: linuxserver/nextcloud
    volumes:
      - './nextcloud/data:/data'
      - './nextcloud/config:/config'
      - '/etc/localtime:/etc/localtime:ro'
    restart: always
# DB
  db:
    image: mariadb
    environment:
      MYSQL_ROOT_PASSWORD: SuperSecret
      MYSQL_DATABASE: nextcloud
      MYSQL_USER: nextcloud
      MYSQL_PASSWORD: secret
    volumes:
      - './nextcloud/db:/var/lib/mysql'
      - '/etc/localtime:/etc/localtime:ro'
    restart: always

```

### Configure nginx proxy

Please change every `mydomain.com` values to your valid domain name!

Create directory for nginx config
```
mkdir -p ./nginx/config/
```

`vi nginx/config/nextcloud-http.conf`
```
server {
        listen 80;
        server_name nextcloud.mydomain.com;

        root /srv/www;
        index index.html index.htm;

        # letsencrypt
        location ~ /.well-known {
                allow all;
                root /srv/www;
        }

        location / {
                return 301 https://$host$request_uri;
        }
}
```

`vi nginx/config/nextcloud-http.disabled`
```
server {
    listen 443 ssl;
    server_name nextcloud.mydomain.com;

    ssl_certificate /etc/nginx/ssl/live/nextcloud.mydomain.com/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/live/nextcloud.mydomain.com/privkey.pem;

    root /srv/www;
    index index.php index.html;

    error_log  /var/log/nginx/nextcloud-error.log;
    access_log /var/log/nginx/nextcloud-access.log;

    proxy_buffering off;

    location / {
#      proxy_set_header Host $host;
       proxy_set_header Host $http_host;
       proxy_set_header X-Forwarded-Host $host;
       proxy_set_header X-Forwarded-Server $host;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       proxy_set_header X-Real-IP $remote_addr;
       proxy_set_header X-Forwarded-Proto "https";
       proxy_pass https://nextcloud:443/;
    }

}
```

### Start the nextcloud stack

```
docker-compose up -d
```

### First start

#### Generate SSL cert

...for nextcloud HTTPS URL.

```
docker-compose exec letsencrypt /opt/letsencrypt-gen.sh
```

### Enable HTTPS for nextcloud

Enable nginx config for HTTPS.

```
mv nginx/config/nextcloud-https.disabled nginx/config/nextcloud-https.conf
docker-compose restart nginx
```

### NextCloud config

You can access your nextcloud on https://nextcloud.mydomain.com URL.

You have to config the admin user and database access.

  - type an admin username (example: admin)
  - type a password for admin user (example: WhiteRabbit8 )

  - Choose `Mysql/MariaDB` option.
  - Use this values (if you use default config):
    - DB user: nextcloud
    - DB password: secret
    - DB: nextcloud
    - DB host: db

  - click finish






## VER. B

---- EXPERIMENTAL ----

---- EXPERIMENTAL ----

---- EXPERIMENTAL ----

---- EXPERIMENTAL ----

---- EXPERIMENTAL ----

---- EXPERIMENTAL ----

---- EXPERIMENTAL ----

---- EXPERIMENTAL ----

---- EXPERIMENTAL ----

---- EXPERIMENTAL ----

---- EXPERIMENTAL ----

KNOWN ISSUES:
  - Chrome browser says "invalid mime type" for javascripts

### Docker-compose

Please change the `webmaster@mydomain.com` and `nextcloud.mydomain.com` values to your values!

`docker-compose.yml`:

```
version: '3'

services:
# Letsencrypt SSL
  letsencrypt:
    image: croc/letsencrypt
    environment:
      MAIL: webmaster@mydomain.com
      ROOTDOMAIN: 0
      DOMAIN: nextcloud.mydomain.com
#     ROOTDOMAIN: 1
#     DOMAIN: mynextcloud.com
    volumes:
      - './nginx/ssl:/etc/letsencrypt'
      - './nginx/web/.well-known:/srv/www/.well-known'
      - '/etc/localtime:/etc/localtime:ro'
    stdin_open: true
    tty: true
    restart: always
# Nginx Proxy
  nginx:
    image: nginx
    depends_on:
      - letsencrypt
    volumes:
      - './nginx/ssl:/etc/nginx/ssl'
      - './nginx/config/:/etc/nginx/conf.d'
      - 'nextcloud:/var/www/html'
      - './nginx/web/.well-known:/var/www/html/.well-known'
      - './nginx/log:/var/log/nginx'
      - '/etc/localtime:/etc/localtime:ro'
    ports:
      - '80:80'
      - '443:443'
    restart: always
# Nextcloud
  nextcloud:
    image: nextcloud:fpm
    volumes:
      - '/var/www/html'
      - './nextcloud/apps:/var/www/html/apps'
      - './nextcloud/config:/var/www/html/config'
      - './nextcloud/data:/var/www/html/data'
      - '/etc/localtime:/etc/localtime:ro'
      - nextcloud:/var/www/html
# DB
  db:
    image: mariadb
    environment:
      MYSQL_ROOT_PASSWORD: SuperSecret
      MYSQL_DATABASE: nextcloud
      MYSQL_USER: nextcloud
      MYSQL_PASSWORD: secret
    volumes:
      - './nextcloud/db:/var/lib/mysql'
      - '/etc/localtime:/etc/localtime:ro'
    restart: always

volumes:
  nextcloud:

```

### Configure nginx proxy for nextcloud

Please change every `mydomain.com` values to your valid domain name!

Create directory for nginx config
```
mkdir -p ./nginx/config/
```

`vi nginx/config/nextcloud-http.conf`
```
server {
        listen 80;
        server_name nextcloud.mydomain.com;

        root /var/www/html;
        index index.html index.htm;

        # letsencrypt
        location ~ /.well-known {
                allow all;
                root /var/www/html;
        }

        location / {
                return 301 https://$host$request_uri;
        }
}
```

`vi nginx/config/nextcloud-http.disabled`
```
server {
    listen 443 ssl;
    server_name nextcloud.mydomain.com;

    ssl_certificate /etc/nginx/ssl/live/nextcloud.mydomain.com/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/live/nextcloud.mydomain.com/privkey.pem;

    root /var/www/html;
    index index.php index.html;

    error_log  /var/log/nginx/nextcloud-error.log;
    access_log /var/log/nginx/nextcloud-access.log;

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        # use php-fpm in nextcloud container
        fastcgi_pass nextcloud:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }

}
```

### Start the nextcloud stack

```
docker-compose up -d
```

### First start

#### Generate SSL cert

...for nextcloud HTTPS URL.

```
docker-compose exec letsencrypt /opt/letsencrypt-gen.sh
```

### Enable HTTPS for nextcloud

Enable nginx config for HTTPS.

```
mv nginx/config/nextcloud-https.disabled nginx/config/nextcloud-https.conf
docker-compose restart nginx
```

### NextCloud config

You can access your nextcloud on https://nextcloud.mydomain.com URL.

You have to config the admin user and database access.

  - type an admin username (example: admin)
  - type a password for admin user (example: WhiteRabbit8 )

  - Choose `Mysql/MariaDB` option.
  - Use this values (if you use default config):
    - DB user: nextcloud
    - DB password: secret
    - DB: nextcloud
    - DB host: db

  - click finish