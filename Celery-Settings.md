### Install Celery:  
`pip install celery`  

### Setting files:
/project/dashboard/celery.py:  

    from __future__ import absolute_import
    import os
    from celery import Celery
    from django.conf import settings

    # set the default Django settings module for the 'celery' program.
    os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'dashboard.settings')
    app = Celery('dashboard')

    # Using a string here means the worker will not have to
    # pickle the object when using Windows.
    app.config_from_object('django.conf:settings')
    app.autodiscover_tasks(lambda: settings.INSTALLED_APPS)


    @app.task(bind=True)
    def debug_task(self):
        print('Request: {0!r}'.format(self.request))  

To ensure that the Celery app is loaded when Django starts, add the following code into the __init__.py file that sits next to your settings.py file:  
 
/project/dashboard/__init__.py:  

    from __future__ import absolute_import

    # This will make sure the app is always imported when
    # Django starts so that shared_task will use this app.
    from .celery import app as celery_app

Celery uses “brokers” to pass messages between a Django Project and the Celery workers. Here we will use Rabbitmq as broker. After installing [Rabbitmq](https://www.rabbitmq.com/download.html), Add following block to your Django settings.  

/project/dashboard/settings.py:  

    # CELERY
    BROKER_URL = 'amqp://guest@localhost//'
    CELERY_RESULT_BACKEND = 'amqp'
    CELERY_ACCEPT_CONTENT = ['application/json']
    CELERY_TASK_SERIALIZER = 'json'
    CELERY_RESULT_SERIALIZER = 'json'
    CELERY_TIMEZONE = 'US/Eastern'  

Celery utilizes tasks, which can be thought of as regular Python functions that are called with Celery. Add tasks to your Django application.

/project/application/chart/tasks.py:  

    from celery.task.schedules import crontab
    from celery.decorators import periodic_task

    from application.chart.models.chart import TopPosts_MH ...
    ... ...

    @periodic_task(
        run_every=(crontab(minute='5-55/15', hour='5-23')),
        name="fetch google data",
        ignore_result=True
    )
    def fetch_google_data():
       	... ...

    @periodic_task(
        run_every=(crontab(minute='5-55/15', hour='5-23')),
        name="fetch fackbook data",
        ignore_result=True
    )
    def fetch_fb_data():
    	... ...  

Set how frequently you want to run your tasks using 'crontab(minute='5-55/15', hour='5-23')'. Here I set it run at minute 5, 20, 35, and 50 of every hour from 5 to 23. For more options, [check out this doc](http://docs.celeryproject.org/en/latest/userguide/periodic-tasks.html).  
