# Folders and connections

  - letsencrypt:
    - nginx's ssl
    - nginx's web
  - nginx:
    - ssl
    - web (for letsencrypt's temp files)
    - config
  - wordpress:
    - web uploads

# Start Base containers

## Database

I have choosed the official "mariadb" docker image for the database of the Wordpress. But you can choose mysql too.

```
docker run -tid --name=blog-db -v /srv/blog-db/data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=myblog -e MYSQL_USER=myblog -e MYSQL_PASSWORD=supersecret mariadb
```

  - `blog-db` - is the name of the container
  - `/srv/blog-db/data` - stores the mysql database file on the host
  - `myblog` - is the name of the Wordpress Database, and the authentication is 'myblog / supersecret'


## Wordpress

```
docker run -tid --name=blog-wp --link blog-db:sqlsrv -v /srv/blog-wp/uploads:/var/www/html/wp-content/uploads/ -e WORDPRESS_DB_HOST=sqlsrv:3306 -e WORDPRESS_DB_NAME=myblog -e WORDPRESS_DB_USER=myblog -e WORDPRESS_DB_PASSWORD=supersecret wordpress
```

And you have to change the folder permission on the host:
```
chmod 777 -R /srv/blog-wp/uploads
```
If you don't change this permission, the wordpress's upload doesn't work!

## Letsencrypt

```
docker run -tid --name=letsencrypt -v /srv/nginx/ssl:/etc/letsencrypt -v /srv/nginx/web:/srv/www croc/letsencrypt /opt/start.sh
```

# Start proxy

## Create proxy SSL cert

  1. start a template Nginx for first SSL generation

```
docker run -tid --name=nginx -v /srv/nginx/web:/usr/share/nginx/html -p 80:80 nginx
```

  2. Generate cert

```
docker exec -ti letsencrypt /opt/letsencrypt-gen.sh myblog.mydomain.com 0
```

  3. Remote template nginx

If the cert generation was success, remove the template nginx.

```
docker stop nginx
docker rm -v nginx
```

## Proxy config

`/srv/nginx/config/wp.conf`:

```
server {
        listen 80;
        server_name hamster.sandrasweb.eu;

        root /srv/www;
        index index.html index.htm;

        # letsencrypt
        location ~ /.well-known {
                allow all;
                root /srv/www/;
        }

        location /.well-know/ {
                root /srv/www/;
        }

        location / {
                return 301 https://$host$request_uri;
        }
}

# HTTPS - proxy for myblog
server {
        listen 443 ssl;
        server_name hamster.sandrasweb.eu;

        ssl_certificate /etc/nginx/ssl/live/hamster.sandrasweb.eu/fullchain.pem;
        ssl_certificate_key /etc/nginx/ssl/live/hamster.sandrasweb.eu/privkey.pem;
#       ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
        proxy_buffering off;

        location / {
#               proxy_set_header Host $host;
                proxy_set_header Host $http_host;
                proxy_set_header X-Forwarded-Host $host;
                proxy_set_header X-Forwarded-Server $host;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-Proto "https";
                proxy_pass http://mywpblog:80/;
#               proxy_redirect default;
        }
}
```

## Start SSL proxy for Wordpress

```
docker run -tid --name=nginx -v /srv/nginx/config:/etc/nginx/conf.d -v /srv/nginx/ssl:/etc/nginx/ssl -v /srv/nginx/web:/srv/www --link blog-wp:mywpblog -p 80:80 -p 443:443 nginx
```


## End

You can access your Wordpress admin page on: https://myblog.mydomain.com/wp-admin


Happy blogging! :)
