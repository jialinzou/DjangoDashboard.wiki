## Pre-requirements
1. python 3.4 [download](https://www.python.org/ftp/python/3.4.5/Python-3.4.5.tgz)
2. virtualenv: `sudo pip install virtualenv`
3. postgres: [download](http://www.enterprisedb.com/postgresql-953-installers-osx&ls=Crossover&type=Crossover)
4. rabbitmq: `sudo brew install rabbitmq`  
_For more about brew, go to_ [brew](http://brew.sh/)

## Get it running
### Setting up environment
1. Create and start a virtual environment named 'venv', open your terminal and type:    
`virtualenv -p python3.4 venv`  
`source venv/bin/activate`  
_For more about virtualenv, go to_ [virtualenv](https://virtualenv.pypa.io/en/stable/).

2. Make a folder named 'project' and cd into it:   
`mkdir project`  
`cd project` 

3. Clone this git repo:     
`git clone https://github.com/jialinzou/DjangoDashboard.git`  
rename folder 'DjangoDashboard' to 'dashboard'
4. Install python packages:  
create a file named 'requirements.txt', fill it into following content:  
`Django==1.9.7`  
`django-extensions==1.6.7`  
`google-api-python-client==1.5.1`  
`pyopenssl==16.0.0`  
`psycopg2==2.6.1`  
`celery==3.1.23`  
in terminal type:  
`pip install -r requirements.txt`
5. Change Databases settings:
open /project/dashboard/dashboard/settings.py  
`DATABASES = {`  
 `    'default': {`  
 `        'ENGINE': 'django.db.backends.postgresql',`  
 `        'NAME': 'ebdb',`  
 `        'USER': 'username',`  
 `        'PASSWORD': 'password',`  
 `        'HOST': '127.0.0.1',`  
 `        'PORT': '5432',`  
 `        }`  
 `} `  

### Start local server
1. In your terminal, type:  
`python dashboard/manage.py runserver`  
in your browser, type 'http://127.0.0.1:8000/chart/', you should see a site running, but no data.

2. Run celery to fetch data  
Open another terminal, type:  
`sudo rabbitmq-server`  
open another terminal, type:  
`celery -A dashboard worker -l info`  
open another terminal, type:  
`celery -A dashboard beat -l info`   