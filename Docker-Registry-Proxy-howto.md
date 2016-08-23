# Folders and connections

  - letsencrypt:
    - nginx's ssl
    - nginx's web
  - nginx:
    - ssl
    - web (for letsencrypt's temp files)
    - config
    - config-base (for the main nginx.conf file)
  - registry:
    - registry (docker image uploads)

# Start Base containers

## Registry

I have choosed the official "registry" image from the docker hub.

```
docker run -tid --name=registry -v /srv/registry:/registry -e STORAGE_PATH=/registry registry
```


If you would like to running Registry version 2.x or higher use the TAG at the run command.
https://hub.docker.com/r/library/registry/tags/

Example:

```
docker run -tid --name=registry -v /srv/registry:/registry -e STORAGE_PATH=/registry registry:2.4.1
```

But do not forget! The search function doesn't work well in the 2.x version yet! (2016.07.22)
I don't know why, but doesn't work :(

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
docker exec -ti letsencrypt /opt/letsencrypt-gen.sh myregistry.mydomain.com 0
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

You have to create the config file for the Nginx.

`/srv/nginx/config/registry.conf`:

```
server {
        listen 80;
        server_name myregistry.mydomain.com;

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

# HTTPS - proxy for myregistry
server {
        listen 443 ssl;
        server_name myregistry.mydomain.com;

        ssl_certificate /etc/nginx/ssl/live/myregistry.mydomain.com/fullchain.pem;
        ssl_certificate_key /etc/nginx/ssl/live/myregistry.mydomain.com/privkey.pem;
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
                proxy_pass http://registrysrv:5000/;
#               proxy_redirect default;
                proxy_cache off;

                # auth
                #auth_basic "Restricted Area";
                #auth_basic_user_file "/etc/nginx/conf.d/auth.pwd";
        }
}
```

### Authentication

If you would like to authenticate to the registry, You can enable the authentication in the `registry.conf` file with these two line:

```
...
                # auth
                auth_basic "Restricted Area";
                auth_basic_user_file "/etc/nginx/conf.d/auth.pwd";
...
```

But you have to create a password file with a `username:password` pair!

Example (on the docker host):

`/srv/nginx/config/auth.pwd` file:
```
test:$apr1$KMrjcwIX$sLCwzmJ3IG8CQp6siRA3H/
```

You can create content of the `auth.pwd` file with online htpasswd generator site, example:

  - http://www.htaccesstools.com/htpasswd-generator/
  - http://aspirine.org/htpasswd_en.html
  - http://www.htpasswdgenerator.net/

Or you can generate with `htpasswd` ot other commands:

  - https://coderwall.com/p/zvvgna/create-htpasswd-file-for-nginx-without-apache
  - http://www.tecmint.com/password-protect-web-directories-in-nginx/

I recommend online sites. Easier, faster and simpler :)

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


## Start SSL proxy for Docker Registry

```
docker run -tid --name=nginx -v /srv/nginx/config:/etc/nginx/conf.d -v /srv/nginx/config-base/nginx.conf:/etc/nginx/nginx.conf -v /srv/nginx/ssl:/etc/nginx/ssl -v /srv/nginx/web:/srv/www --link registry:registrysrv -p 80:80 -p 443:443 nginx
```


# Usage

## Login

If you enabled authentication in your nginx config, you have to authenticate to the registy first.

```
docker login myregistry.mydomain.com
```

## Select and/or Tag the image

```
docker tag croc/letsencrypt myregistry.mydomain.com/sandras/letsencrypt
```

## Push to the registry

```
docker push myregistry.mydomain.com/sandras/letsencrypt
```

## Search

You can search a short word or a small string, etc...

```
root@docker:/tmp# docker search myregistry.mydomain.com/lets
NAME                  DESCRIPTION   STARS     OFFICIAL   AUTOMATED
sandras/letsencrypt                 0
```

If You use Docker Registry 2.x version or higher, you hve to use `curl` for search yet (2016.07.22).

```
curl -X GET https://myregistry.mydomain.com/v2/_catalog
{"repositories":["sandras/letsencrypt"]}
```

## Pull

You can search for a docker image, and I You got the name, You can download from the registry.

```
root@docker:/tmp# docker pull myregistry.mydomain.com/sandras/letsencrypt
Using default tag: latest
Pulling repository myregistry.mydomain.com/sandras/letsencrypt
75e6c0ce20d5: Waiting
7f4734de8e3d: Pulling fs layer
6d31e1827ca8: Downloading 28.36 kB/34.37 kB
89e9f76552fd: Download complete
b159c847c5b9: Download complete
c04892adacea: Pulling fs layer
28c3a41294f8: Waiting
...
```


Happy Dockering! :)
