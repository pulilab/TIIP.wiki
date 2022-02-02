Describe environments and environments specific configuration.

## DEV SERVER

### `settings_deployed.py`


```
# DEV SETTINGS
from environs import Env

env = Env()
env.read_env()

DEBUG = False

ALLOWED_HOSTS = ['nginx:9010', 'nginx', 'qa.invent.pulilab.com', 'dev.invent.pulilab.com']

REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_jwt.authentication.JSONWebTokenAuthentication',
    ),
    'DEFAULT_RENDERER_CLASSES': (
        'rest_framework.renderers.JSONRenderer',
    )
}
REDIS_URL = env.str('REDIS_URL', default='redis')
CACHES = {
    "default": {
        "BACKEND": "django_redis.cache.RedisCache",
        "LOCATION": "redis://{}:6379/1".format(REDIS_URL),
        "OPTIONS": {
            "CLIENT_CLASS": "django_redis.client.DefaultClient",
        }
    }
}

CSRF_TRUSTED_ORIGINS = ['dev.invent.pulilab.com']

```



## QA SERVER

bla

## PRODUCTION

bla