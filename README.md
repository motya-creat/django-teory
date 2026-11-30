### Окружение

```bash
py -m venv venv
venv\Scripts\activate
```

### Установка Django + Flask (если это нужно, Jinja2 уже в Flask, его не скачиваем отдельно)

```bash
py -m pip install Django
py -m pip install Flask
```

### Создание проекта

```bash
django-admin startproject название_вашего_сайта 
cd название_вашего_сайта 
```

### Создание приложения

```bash
py manage.py startapp название_вашего_сайта 
```

### Регистрация приложения

В `название_вашего_сайта/settings.py` добавить в `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    # ...
    'myapp',
]
```

### База и суперюзер

```bash
py manage.py migrate
py manage.py createsuperuser
```

### Запуск

```bash
py manage.py runserver