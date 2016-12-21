Here's a summary of what needs to be done in order to deploy the website:

1.  Open Port 8000 of ec2 instance

2. installations for ec2 instance:
    * sudo yum install git python35 python35-pip postgresql postgresql-server gcc python35-devel postgresql-devel
    * sudo pip-3.5 install django djangorestframework psycopg2 requests django-allauth djangorestframework-bulk drfdocs

3. set up psql server:
    * sudo service postgresql initdb
    * sudo service postgresql start
    * sudo su - postgres
    * psql

4. psql commands:
    * CREATE DATABASE cocomap;
    * CREATE USER cocouser WITH PASSWORD 'xxxx';
    * GRANT ALL PRIVILEGES ON DATABASE cocomap TO cocouser;
    * ALTER USER cocouser CREATEDB;

5. in /var/lib/pgsql9/data/pg_hba.conf
    * change METHOD to md5 for all settings

6. git clone repo

7. in settings.py:
    * ALLOWED_HOSTS = ['xxx.compute.amazonaws.com']

8. run:
    * python3 manage.py makemigrations
    * python3 manage.py migrate
    * python3 manage.py runserver 0.0.0.0:8000