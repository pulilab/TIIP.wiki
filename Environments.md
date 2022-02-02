Describe environments and environments specific configuration.

## DEV SERVER

### `settings_deployed.py`


```
DEBUG = False

ALLOWED_HOSTS = ['nginx:9010', 'nginx', 'dev.invent.pulilab.com']

REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_jwt.authentication.JSONWebTokenAuthentication',
    ),
    'DEFAULT_RENDERER_CLASSES': (
        'rest_framework.renderers.JSONRenderer',
    )
}

CACHES = {
    "default": {
        "BACKEND": "django_redis.cache.RedisCache",
        "LOCATION": "redis://{}:6379/1".format(REDIS_URL),
        "OPTIONS": {
            "CLIENT_CLASS": "django_redis.client.DefaultClient",
        }
    }
}

```



## QA SERVER

bla

## PRODUCTION

bla