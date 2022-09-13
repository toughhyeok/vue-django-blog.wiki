# Setup
## Check Python Version
```bash
❯ python --version
Python 3.8.9
```

<br>

## Git Clone
```bash
❯ git clone https://github.com/toughhyeok/vue-django-blog.git
```

<br>

## Create venv
```bash
❯ cd ./vue-django-blog
❯ python -m venv ./venv
```

<br>

## Activate venv
### For Mac, Linux
```bash
❯ source ./venv/bin/activate
```
### For Window
```bash
❯ .\venv\Scripts\activate.bat
```

<br>

## Upgrade pip
```bash
❯ python -m pip install --upgrade pip
```

<br>

## Install packages
```bash
❯ pip install -r ./requirements.txt && pip install -r ./requirements.dev.txt
```

<br>

## Run Django
```bash
❯ python manage.py runserver
```



