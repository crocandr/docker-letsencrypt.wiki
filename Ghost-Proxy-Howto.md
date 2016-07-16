# Letsencrypt for Nginx Ghost proxy

## Folders and connections

  - letsencrypt:
    - nginx's ssl
    - nginx's web
  - nginx:
    - ssl
    - web (for letsencrypt's temp files)
    - config
  - ghost:
    - web


## Start base Containers

Ghost:

```
docker run -tid --name myghost -v /srv/ghost/data:/var/lib/ghost ghost
```

letsencrypt:

```
docker run -tid --name=letsencrypt -v /srv/nginx/ssl:/etc/letsencrypt -v /srv/nginx/web:/srv/www croc/letsencrypt /opt/start.sh
```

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

`/srv/nginx/config/ghost.conf`:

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

# HTTPS - proxy for GHOST blog
server {
        listen 443 ssl;
        server_name myblog.mydomain.com;

        ssl_certificate /etc/nginx/ssl/live/myblog.mydomain.com/fullchain.pem;
        ssl_certificate_key /etc/nginx/ssl/live/myblog.mydomain.com/privkey.pem;
#       ssl_protocols TLSv1 TLSv1.1 TLSv1.2;

        proxy_buffering off;

        root /srv/www;
        index index.html index.htm;


        location / {
                proxy_set_header X-Forwarded-Host $host;
                proxy_set_header X-Forwarded-Server $host;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                #proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-Proto "https";
                proxy_pass http://myghostblog:2368;
        }

}
```

## Start SSL proxy for ghost

```
docker run -tid --name=nginx -v /srv/nginx/config:/etc/nginx/conf.d -v /srv/nginx/ssl:/etc/nginx/ssl -v /srv/nginx/web:/srv/www --link myghost:myghostblog -p 80:80 -p 443:443 nginx
```


## End

You can access your Ghost admin page on: https://myblog.mydomain.com/ghost

Happy blogging! :)
