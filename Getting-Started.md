This document demos how to host this system. 

# Prerequisites

* Python 3.4+

# Installation

## Clone Source Code

```sh
git clone https://github.com/nctuwinlab/lms
cd lms
```

## Create Virtual Environment & Install Requirement Package

```sh
# Create Virtualenv & Switch into it
virtualenv venv --python=python3
. venv/bin/activate
pip install -r requirements.txt
```

## Setting & Make Database

```sh
# Set Django Setting module: production or local usage
# production just copy from local.py, change SECRET_KEY and Database Configuration
export DJANGO_SETTINGS_MODULE=lms.settings.local
python manage.py migrate --run-syncdb
```

## Create SuperUser & RunServer

```
python manage.py createsuperuser
python manage.py runserver
```