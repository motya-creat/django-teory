## Окружение 
py -m venv venv

venv\Scripts\activate

## Установка 
py -m pip 
install Django

## Создание проекта
django-admin startproject mysite

cd mysite

## my_app/settings.py 
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'myapp',
]
```

## База и суперюзер
py manage.py migrate

py manage.py createsuperuser

## Запуск
py manage.py runserver