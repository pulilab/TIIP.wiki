## DEV

### `docker-compose.dev.yml`

```
version: "3"

services:
  django:
    environment:
      - SITE_ID=2
    # Current DO instance has 2 cores so (2 Workers * CPU Cores) + 1 = 5
    command: /usr/local/bin/gunicorn tiip.wsgi:application -w 5 -b :8000 --timeout 120
    volumes:
      - ./django:/src
      - ./nginx/site/static:/usr/share/django/static:rw
      - ./django/media:/usr/share/django/media:rw
      - log_data:/var/log/django
      - media_data:/src/media

  celery:
    environment:
      - SITE_ID=2
    volumes:
      - ./django:/src
      - log_data:/var/log/django

  nuxt:
    restart: always
    build: ./frontend
    expose:
      - "3000"
    links:
      - django

  nginx:
    volumes:
      - ./nginx/site:/usr/share/nginx/html:rw
      - ./nginx/conf.d.dev:/etc/nginx/conf.d:ro
      - ./django/media:/usr/share/nginx/html/media:rw
      - ./data/certbot/conf:/etc/letsencrypt
      - ./data/certbot/www:/var/www/certbot
    command: "/bin/sh -c 'while :; do sleep 6h & wait $${!}; nginx -s reload; done & nginx -g \"daemon off;\"'"

  certbot:
    image: certbot/certbot
    volumes:
      - ./data/certbot/conf:/etc/letsencrypt
      - ./data/certbot/www:/var/www/certbot
    entrypoint: "/bin/sh -c 'trap exit TERM; while :; do certbot renew; sleep 12h & wait $${!}; done;'"

volumes:
  postgres_data:
  log_data:
  media_data:
```

## QA

### `docker-compose.qa.yml`

```
version: "3"

services:
  django:
    environment:
      - SITE_ID=3
    # Current DO instance has 2 cores so (2 Workers * CPU Cores) + 1 = 5
    command: /usr/local/bin/gunicorn tiip.wsgi:application -w 5 -b :8000 --timeout 120
    volumes:
      - ./django:/src
      - ./nginx/site/static:/usr/share/django/static:rw
      - ./django/media:/usr/share/django/media:rw
      - log_data:/var/log/django
      - media_data:/src/media

  celery:
    environment:
      - SITE_ID=3
    volumes:
      - ./django:/src
      - log_data:/var/log/django
  
  nuxt:
    restart: always
    build: ./frontend
    expose:
      - "3000"
    links:
      - django

  nginx:
    volumes:
      - ./nginx/site:/usr/share/nginx/html:rw
      - ./nginx/conf.d.qa:/etc/nginx/conf.d:ro
      - ./nginx/includes:/etc/nginx/includes:ro
      - ./django/media:/usr/share/nginx/html/media:rw
      - ./data/certbot/conf:/etc/letsencrypt
      - ./data/certbot/www:/var/www/certbot
    command: "/bin/sh -c 'while :; do sleep 6h & wait $${!}; nginx -s reload; done & nginx -g \"daemon off;\"'"

  certbot:
    image: certbot/certbot
    volumes:
      - ./data/certbot/conf:/etc/letsencrypt
      - ./data/certbot/www:/var/www/certbot
    entrypoint: "/bin/sh -c 'trap exit TERM; while :; do certbot renew; sleep 12h & wait $${!}; done;'"

volumes:
  postgres_data:
  log_data:
  media_data:
```

## E2E

### `docker-compose.e2e.yml`

```
version: "3"

services:
  nuxt:
    restart: always
    build: ./frontend
    expose:
      - "3000"
    links:
      - django

  nginx:
    restart: always
    image: nginx:1.15.6
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d.e2e:/etc/nginx/conf.d:ro
    links:
      - django
      - nuxt
```

## PROD

### `docker-compose.prod.yml`

```
version: "3"

services:
    django:
        environment:
            - SITE_ID=4
        # Current DO instance has 2 cores so (2 Workers * CPU Cores) + 1 = 5
        command: /usr/local/bin/gunicorn tiip.wsgi:application -w 5 -b :8000 --timeout 120
        volumes:
            - ./django:/src
            - ./nginx/site/static:/usr/share/django/static:rw
            - ./django/media:/usr/share/django/media:rw
            - log_data:/var/log/django
            - media_data:/src/media
            - ssh_data:/root/.ssh

    celery:
        environment:
            - SITE_ID=4
        volumes:
            - ./django:/src
            - log_data:/var/log/django
            - ssh_data:/root/.ssh
    
    nuxt:
        restart: always
        build: ./frontend
        expose:
        - "3000"
        links:
        - django

    nginx:
        volumes:
        - ./nginx/site:/usr/share/nginx/html:rw
        - ./nginx/conf.d_prod:/etc/nginx/conf.d:ro
        - ./nginx/ssl:/etc/nginx/ssl:ro
        - ./nginx/config/nginx.conf:/etc/nginx/nginx.conf:ro
        - ./django/media:/usr/share/nginx/html/media:rw
        - ./nginx/certs:/etc/letsencrypt:rw
        - ./nginx/certs-data:/data/letsencrypt:rw

volumes:
  postgres_data:
  log_data:
  media_data:
  ssh_data:
```