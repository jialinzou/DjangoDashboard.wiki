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

### Run Celery tasks locally. 
Run Django server:  
`python dashboard/manage.py runserver`  
Open another terminal, type:  
`sudo rabbitmq-server`  
open another terminal, type:  
`celery -A dashboard worker -l info`  
open another terminal, type:  
`celery -A dashboard beat -l info`  

### Run Celery tasks on AWS 
This is tricky. Since we deploy this project using Elastic Beanstalk. EB installs all softwares in '/project/.ebextensions/01_package.config' and all python libs in '/project/requirements.txt', **while deployment**. However it seems like we don't have an option [here](https://www.rabbitmq.com/download.html) to install 'rabbitmq' this way. So first problem is how to install Rabbitmq on AWS.  
I wrote a shell script in '/project/.ebextensions/04_post_deploy.config':  

    # install rabbit if not installed
    if ! type "rabbitmq-server" > /dev/null
    then
      # Add and enable relevant application repositories:
      # Note: We are also enabling third party remi package repositories.
      wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
      wget http://rpms.famillecollet.com/enterprise/remi-release-6.rpm
      sudo rpm -Uvh remi-release-6*.rpm epel-release-6*.rpm

      # Finally, download and install Erlang:
      y | yum install -y erlang
      # Download the latest RabbitMQ package using wget:
      wget http://www.rabbitmq.com/releases/rabbitmq-server/v3.2.2/rabbitmq-server-3.2.2-1.noarch.rpm

      # Add the necessary keys for verification:
      rpm --import http://www.rabbitmq.com/rabbitmq-signing-key-public.asc

      # Install the .RPM package using YUM:
      while true; do echo y; done | yum install rabbitmq-server-3.2.2-1.noarch.rpm || true
    fi

Another problem is when to start celery tasks. EB gives users an option to run custom commands like what I did in '/project/.ebextensions/02_python.config':  

  container_commands:
    01_migrate:
      command: "source /opt/python/run/venv/bin/activate && python dashboard/manage.py migrate --noinput"
      leader_only: true
    02_collectstatic:
      command: "source /opt/python/run/venv/bin/activate && python dashboard/manage.py collectstatic --noinput"

But again, this is run ***while deployment***. We can't put 'celery -A dashboard worker -l info' here, since at this point Django project haven't even been deployed. EB can't execute '/project/dashboard/application/chart/tasks.py' yet. The solution is to find a way to run shell script ***after deployment***. While there is no official documents from Elastic Beanstalk to explain how can we do that.

Hack it.

Check eb's log files, you will find every time after deployment it run scripts in '/opt/elasticbeanstalk/hooks/appdeploy/post/'. So we create a shell script named '99_post_delayed_job.sh' there. 
The script creating such a file is here:  
/project/.ebextensions/04_post_deploy.config:  

    files:
      "/opt/elasticbeanstalk/hooks/appdeploy/post/99_post_delayed_job.sh":
        mode: "000755"
        owner: root
        group: root
        content: |
          # kill rabbit
          kill -9 `ps -ef | grep "rabbit" | awk {'print$2'}`

          # kill supervisord
          kill `ps -ef | grep "supervisord -c" | awk {'print$2'}`

          # kill celery
          kill -9 `ps -ef | grep "celery" | awk {'print$2'}`

          # install rabbit if not installed
          if ! type "rabbitmq-server" > /dev/null
          then
            # Add and enable relevant application repositories:
            # Note: We are also enabling third party remi package repositories.
            wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
            wget http://rpms.famillecollet.com/enterprise/remi-release-6.rpm
            sudo rpm -Uvh remi-release-6*.rpm epel-release-6*.rpm

            # Finally, download and install Erlang:
            y | yum install -y erlang
            # Download the latest RabbitMQ package using wget:
            wget http://www.rabbitmq.com/releases/rabbitmq-server/v3.2.2/rabbitmq-server-3.2.2-1.noarch.rpm

            # Add the necessary keys for verification:
            rpm --import http://www.rabbitmq.com/rabbitmq-signing-key-public.asc

            # Install the .RPM package using YUM:
            while true; do echo y; done | yum install rabbitmq-server-3.2.2-1.noarch.rpm || true
          fi

          supervisord -c "/opt/python/etc/abcd.conf"  

The last line 'supervisord -c "/opt/python/etc/abcd.conf" ' start a supervisor process which run the celery worker and beat. Config supervisor in /project/.ebextensions/03_supervisor.config:  


    files:
     "/opt/python/etc/supervisord.conf":
        mode: "000755"
        owner: root
        group: root
        content: |
          [unix_http_server]
          file=/opt/python/run/supervisor.sock   ; (the path to the socket file)
          ;chmod=0700                 ; socket file mode (default 0700)
          ;chown=nobody:nogroup       ; socket file uid:gid owner

          [supervisord]
          nodaemon=false
          logfile=/opt/python/log/supervisord.log ; (main log file;default $CWD/supervisord.log)
          logfile_maxbytes=10MB        ; (max main logfile bytes b4 rotation;default 50MB)
          logfile_backups=10           ; (num of main logfile rotation backups;default 10)
          loglevel=debug                ; (log level;default info; others: debug,warn,trace)
          pidfile=/opt/python/run/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
          minfds=1024                  ; (min. avail startup file descriptors;default 1024)
          minprocs=200                 ; (min. avail process descriptors;default 200)
          directory=/opt/python/current/app    ; (default is not to cd during start)
          ;nocleanup=true              ; (don't clean up tempfiles at start;default false)

          [rpcinterface:supervisor]
          supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface
    
          [supervisorctl]
          serverurl=unix:///opt/python/run/supervisor.sock

          [program:httpd]
          command=/opt/python/bin/httpdlaunch
          numprocs=1
          directory=/opt/python/current/app
          autostart=true
          autorestart=unexpected
          startsecs=1                   ; number of secs prog must stay running (def. 1)
          startretries=3                ; max # of serial start failures (default 3)
          exitcodes=0,2                 ; 'expected' exit codes for process (default 0,2)
          killasgroup=false             ; SIGKILL the UNIX process group (def false)
          redirect_stderr=false

      "/opt/python/etc/abcd.conf":
        mode: "000755"
        owner: root
        group: root
        content: |
          [supervisord]
          nodaemon=false
          logfile=/opt/python/log/supervisord_user.log ; (main log file;default $CWD/supervisord.log)
          logfile_maxbytes=10MB        ; (max main logfile bytes b4 rotation;default 50MB)
          loglevel=debug                ; (log level;default info; others: debug,warn,trace)
      
          [program:rabbitmq]
          command=/bin/bash -c "rabbitmq-server"

          [program:dashboard]
          ; Set full path to celery program if using virtualenv
          command=/bin/bash -c "export C_FORCE_ROOT=true && cd /opt/python/current/app/dashboard && /opt/python/run/venv/bin/celery worker -A dashboard --loglevel=INFO"

          ; the name of your supervisord program
          [program:dashboardbeat]
          ; Set full path to celery program if using virtualenv
          command=/bin/bash -c "export C_FORCE_ROOT=true && cd /opt/python/current/app/dashboard && /opt/python/run/venv/bin/celery beat -A dashboard --loglevel=INFO"
 