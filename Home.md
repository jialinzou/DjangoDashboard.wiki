Welcome to the DjangoDashboard wiki!

## Pre-requirements
1. AWS account
2. CLI for AWS elastic beanstalk:  
`pip install awsebcli`

## Get it running
1. Make a folder named 'project' and cd into it:   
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