Here's a summary of what needs to be done in order to deploy the website:

0) Open Port 8000 of ec2 instance

1) installations for ec2 instance:
    sudo yum install git python35 python35-pip postgresql postgresql-server gcc python35-devel postgresql-devel
    sudo pip-3.5 install django djangorestframework psycopg2 requests

2) set up psql server:
    sudo service postgresql initdb
    sudo service postgresql start
    sudo su - postgres
    psql

3) psql commands:
    CREATE DATABASE cmpe451;
    CREATE USER devuser WITH PASSWORD '1234';
    GRANT ALL PRIVILEGES ON DATABASE cmpe451 TO devuser;

4) in /var/lib/pgsql9/data/pg_hba.conf
    change METHOD to md5 for all settings

5) git clone <repo>

6) in settings.py:
    ALLOWED_HOSTS = ['xxx.compute.amazonaws.com']

7) run:
    python3 manage.py makemigrations
    python3 manage.py migrate
    python3 manage.py runserver 0.0.0.0:8000