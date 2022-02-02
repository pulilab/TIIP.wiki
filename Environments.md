Describe environments and environments specific configuration.

## DEV SERVER

### `django/tiip/settings_deployed.py`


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

### `django/.env`

```
SECRET_KEY=6R^&RTGYUHJDBKSAGFTfjhbsjhadfkgftrrYTFVGHM
DEBUG=False
PROJECT_NAME='UNICEF T4D & Innovation Inventory Portal'
DEFAULT_FROM_EMAIL='UNICEF T4D & Innovation Inventory Portal <noreply@invent.unicef.org>'
REDIS_URL=redis
AZURE_CLIENT_ID=
AZURE_SECRET=
AZURE_TENANT=
AZURE_CALLBACK_URL=
SENTRY_DSN=
EMAIL_SENDING_PRODUCTION=False
MIGRATE_PHASES=False
OSM_MAP_CLI_KEY='a9ea45b5-ab37-4323-8263-767aa5896113'
SIMPLE_FEEDBACK_SEND_TO='invent@unicef.org'
API_MAINTAINER=f@pulilab.com
EMAIL_VALIDATOR_REGEX='(unicef.org|pulilab.com)$'
DEPLOY_VERSION=
```

### `frontend/.env`

```
HOST=0.0.0.0
PORT=3000
NODE_ENV=production
```

## QA SERVER

### `django/tiip/settings_deployed.py`

```
# QA SETTINGS
import datetime
import sentry_sdk
from environs import Env
from sentry_sdk.integrations.django import DjangoIntegration

env = Env()
env.read_env()
sentry_sdk.init(
    dsn=env.str('SENTRY_DSN', default=''),
    integrations=[DjangoIntegration()],

    # Set traces_sample_rate to 1.0 to capture 100%
    # of transactions for performance monitoring.
    # We recommend adjusting this value in production.
    traces_sample_rate=0.1,

    # If you wish to associate users to errors (assuming you are using
    # django.contrib.auth) you may enable sending PII data.
    send_default_pii=True,

    # By default the SDK will try to use the SENTRY_RELEASE
    # environment variable, or infer a git commit
    # SHA as release, however you may want to set
    # something more human-readable.
    release=env.str('DEPLOY_VERSION', default='0.0.0')
)

# Mailgun settings
EMAIL_USE_TLS = True
EMAIL_HOST = "smtp.mailgun.org"
EMAIL_HOST_USER = "postmaster@whomaps.pulilab.com"
EMAIL_HOST_PASSWORD = "5ede15430fbf90989648a0fe12e379cc"
EMAIL_PORT = 587
EMAIL_BACKEND = 'core.middleware.TestCeleryEmailBackend'
TEST_FORCED_TO_ADDRESS = ["t@pulilab.com", "f@pulilab.com"]

CELERYBEAT_SCHEDULE = {
    "send_project_approval_digest": {
        "task": 'send_project_approval_digest',
        "schedule": datetime.timedelta(days=1),
    },
    "project_still_in_draft_notification": {
        "task": 'project_still_in_draft_notification',
        "schedule": datetime.timedelta(days=31),
    },
    "published_projects_updated_long_ago": {
        "task": 'published_projects_updated_long_ago',
        "schedule": datetime.timedelta(days=31),
    },
    "project_review_requested_monthly_notification": {
        "task": 'project_review_requested_monthly_notification',
        "schedule": datetime.timedelta(days=30),
    },
}

DEBUG = False

ALLOWED_HOSTS = ['nginx:9010', 'nginx', 'qa.invent.pulilab.com']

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

SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
CSRF_TRUSTED_ORIGINS = ['qa.invent.pulilab.com']

ENVIRONMENT_NAME = f"QA / STAGING - ({env.str('DEPLOY_VERSION', default='Unknown')})"
ENVIRONMENT_COLOR = "orange"

```

### `django/.env`

```
SECRET_KEY=dfadst67887&*^T&RFUYGJHBKHSAd
DEBUG=False
PROJECT_NAME='UNICEF T4D & Innovation Inventory Portal'
DEFAULT_FROM_EMAIL='UNICEF T4D & Innovation Inventory Portal <noreply@invent.unicef.org>'
REDIS_URL=redis
AZURE_CLIENT_ID=77b9a76e-130b-4847-8345-82841046150f
AZURE_SECRET=y8xZcOaZZkP2jYis:[ayoFvcWC.31fu.
AZURE_TENANT=77410195-14e1-4fb8-904b-ab1892023667
AZURE_CALLBACK_URL=http://localhost/accounts/azure/login/callback/
SENTRY_DSN=https://d42f9629dae6433c854e7499d7b2db31@o1060283.ingest.sentry.io/6051354
EMAIL_SENDING_PRODUCTION=False
MIGRATE_PHASES=False
OSM_MAP_CLI_KEY='a9ea45b5-ab37-4323-8263-767aa5896113'
SIMPLE_FEEDBACK_SEND_TO='invent@unicef.org'
API_MAINTAINER=f@pulilab.com
EMAIL_VALIDATOR_REGEX='(unicef.org|pulilab.com)$'
ENABLE_API_REGISTRATION=True
DEPLOY_VERSION=
```

### `frontend/.env`
```
HOST=0.0.0.0
PORT=3000
NODE_ENV=production
SENTRY_DSN="https://f6daa1508ee84ef28c20e5d9ba13118a@o1060283.ingest.sentry.io/6054319"
AZURE_CLIENT_ID=77b9a76e-130b-4847-8345-82841046150f
AZURE_REDIRECT_URI=https://tipp.pulilab.com/accounts/azure/login/callback/
AZURE_TENANT=77410195-14e1-4fb8-904b-ab1892023667
MATOMO_URL=https://unisitetracker.unicef.io/
MATOMO_SITEID=37
MATOMO_DEBUG=false
```

## PRODUCTION

### `django/tiip/settings_deployed.py`

```
# PRODUCTION SETTINGS
import datetime
import sentry_sdk
from environs import Env
from sentry_sdk.integrations.django import DjangoIntegration

env = Env()
env.read_env()
sentry_sdk.init(
    dsn=env.str('SENTRY_DSN', default=''),
    integrations=[DjangoIntegration()],

    # Set traces_sample_rate to 1.0 to capture 100%
    # of transactions for performance monitoring.
    # We recommend adjusting this value in production.
    traces_sample_rate=0.1,

    # If you wish to associate users to errors (assuming you are using
    # django.contrib.auth) you may enable sending PII data.
    send_default_pii=True,

    # By default the SDK will try to use the SENTRY_RELEASE
    # environment variable, or infer a git commit
    # SHA as release, however you may want to set
    # something more human-readable.
    release=env.str('DEPLOY_VERSION', default='0.0.0')
)

EMAIL_HOST = "extmail01.unicef.org"
EMAIL_BACKEND = 'djcelery_email.backends.CeleryEmailBackend'

CELERYBEAT_SCHEDULE = {
    "send_project_approval_digest": {
        "task": 'send_project_approval_digest',
        "schedule": datetime.timedelta(days=1),
    },
    "project_still_in_draft_notification": {
        "task": 'project_still_in_draft_notification',
        "schedule": datetime.timedelta(days=31),
    },
    "published_projects_updated_long_ago": {
        "task": 'published_projects_updated_long_ago',
        "schedule": datetime.timedelta(days=31),
    },
    "project_review_requested_monthly_notification": {
        "task": 'project_review_requested_monthly_notification',
        "schedule": datetime.timedelta(days=30),
    },
}

DEBUG = False

ALLOWED_HOSTS = ['uni-tiip-dev', '40.113.114.39', 'tiip.unitst.org', 'invent.unicef.org',
                 'nginx:9010', 'nginx']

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

SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True

CSRF_TRUSTED_ORIGINS = ['uni-tiip-dev', '40.113.114.39', 'tiip.unitst.org', 'invent.unicef.org']

ENVIRONMENT_NAME = f"PRODUCTION - ({env.str('DEPLOY_VERSION', default='Unknown')})"
ENVIRONMENT_COLOR = "red"

```

### `django/.env`

```
SECRET_KEY=6R^&RTGYUH@$87^@&!Tfjhbsj!hadfkgftrrYTFVGHM
DEBUG=False
PROJECT_NAME='UNICEF T4D & Innovation Inventory Portal'
DEFAULT_FROM_EMAIL='UNICEF T4D & Innovation Inventory Portal <noreply@invent.unicef.org>'
REDIS_URL=redis
AZURE_CLIENT_ID=77b9a76e-130b-4847-8345-82841046150f
AZURE_SECRET=y8xZcOaZZkP2jYis:[ayoFvcWC.31fu.
AZURE_TENANT=77410195-14e1-4fb8-904b-ab1892023667
AZURE_CALLBACK_URL=https://invent.unicef.org/accounts/azure/login/callback/
SENTRY_DSN=https://d016e11238a940f99624fae19b3738ec@o1060283.ingest.sentry.io/6056127
EMAIL_SENDING_PRODUCTION=True
MIGRATE_PHASES=False
OSM_MAP_CLI_KEY='a9ea45b5-ab37-4323-8263-767aa5896113'
SIMPLE_FEEDBACK_SEND_TO='invent@unicef.org'
API_MAINTAINER=f@pulilab.com
EMAIL_VALIDATOR_REGEX='unicef.org$'
ENABLE_API_REGISTRATION=False
DEPLOY_VERSION=
```

### `frontend/.env`

```
HOST=0.0.0.0
PORT=3000
NODE_ENV="production"
SENTRY_DSN="https://80f0c6c0f0524966b7d8f0888b8b1ddd@o1060283.ingest.sentry.io/6056128"
AZURE_CLIENT_ID="77b9a76e-130b-4847-8345-82841046150f"
AZURE_REDIRECT_URI="https://invent.unicef.org/accounts/azure/login/callback/"
AZURE_TENANT="77410195-14e1-4fb8-904b-ab1892023667"
MATOMO_URL="https://unisitetracker.unicef.io/"
MATOMO_SITEID=36
MATOMO_DEBUG=false
```