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

  1.step: start a template Nginx for first SSL generation

```
docker run -tid --name=nginx -v /srv/nginx/web:/usr/share/nginx/html -p 80:80 nginx
```

  2.step: Generate cert

```
docker exec -ti letsencrypt /opt/letsencrypt-gen.sh myblog.mydomain.com 0
```


  3.step: Copy base NGINX config

If the cert generation was success, you have to copy, the default Nginx main config for some fix.

```
mkdir /srv/nginx/config-base 
docker cp nginx:/etc/nginx/nginx.conf /srv/nginx/config-base/nginx.conf
```

  4.step: Remove template nginx

And you have to remove the template nginx container.

```
docker stop nginx
docker rm -v nginx
```

## Proxy config

`/srv/nginx/config/wp.conf`:

```
server {
        listen 80;
        server_name myblog.mydomain.com;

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
        server_name myblog.mydomain.com;

        ssl_certificate /etc/nginx/ssl/live/myblog.mydomain.com/fullchain.pem;
        ssl_certificate_key /etc/nginx/ssl/live/myblog.mydomain.com/privkey.pem;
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

## Main config fix for big file uploads

You have to modify the main `nginx.conf`, because You have to permit the big file uploads and change some default parameters in the `http { ... }` section.

vi `/srv/nginx/config-base/nginx.conf`:

```
http {
...
    client_max_body_size 2048m;
...
}
```

## Start SSL proxy for Wordpress

```
docker run -tid --name=nginx -v /srv/nginx/config:/etc/nginx/conf.d -v /srv/nginx/config-base/nginx.conf:/etc/nginx/nginx.conf -v /srv/nginx/ssl:/etc/nginx/ssl -v /srv/nginx/web:/srv/www --link blog-wp:mywpblog -p 80:80 -p 443:443 nginx
```


## End

You can access your Wordpress admin page on: https://myblog.mydomain.com/wp-admin


Happy blogging! :)
