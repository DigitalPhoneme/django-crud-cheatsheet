# Django CRUD + Auth Cheat Sheet  
( Based on Cat Collector )


## Quick Command Reference

```bash
# Project & environment
pipenv install django
django-admin startproject projectname .
pipenv install psycopg2-binary
createdb projectname

# App
python manage.py startapp main_app
# → add 'main_app' to INSTALLED_APPS

# Database & migrations
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver

# Shell / testing ORM
python manage.py shell
```

## Project Structure (typical layout)
```bash
projectname/
├── manage.py
├── projectname/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── main_app/
    ├── migrations/
    ├── static/
    │   ├── css/
    │   └── images/
    ├── templates/
    │   ├── main_app/
    │   │   ├── cat_form.html
    │   │   ├── cat_confirm_delete.html
    │   │   └── ...
    │   ├── base.html
    │   ├── home.html
    │   ├── about.html
    │   └── cats/
    │       ├── index.html
    │       └── detail.html
    ├── admin.py
    ├── apps.py
    ├── forms.py
    ├── models.py
    ├── urls.py
    └── views.py 
```

## Core Files – Quick Setup
 settings.py (important snippets)

```bash
INSTALLED_APPS = [
    'main_app',
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'yourdbname',
    }
}

STATIC_URL = '/static/'

LOGIN_REDIRECT_URL = '/cats/'           # or name='cat-index'
LOGOUT_REDIRECT_URL = '/'               # or name='home'
LOGIN_URL = '/accounts/login/'          # redirect when @login_required triggers
```
## main_app/urls.py (example full CRUD + auth)

```bash
from django.urls import path
from . import views

urlpatterns = [
    # Function-based
    path('', views.home, name='home'),
    path('about/', views.about, name='about'),
    path('cats/', views.cat_index, name='cat-index'),
    path('cats/<int:cat_id>/', views.cat_detail, name='cat-detail'),

    # Class-based CRUD
    path('cats/create/', views.CatCreate.as_view(), name='cat-create'),
    path('cats/<int:pk>/update/', views.CatUpdate.as_view(), name='cat-update'),
    path('cats/<int:pk>/delete/', views.CatDelete.as_view(), name='cat-delete'),

    # Custom actions
    path('cats/<int:cat_id>/add-feeding/', views.add_feeding, name='add-feeding'),
    path('cats/<int:cat_id>/associate-toy/<int:toy_id>/', views.associate_toy, name='associate-toy'),
]
```

## models.py ( Cat + related models example)

```bash
from django.db import models
from django.urls import reverse
from django.contrib.auth.models import User

MEALS = (('B', 'Breakfast'), ('L', 'Lunch'), ('D', 'Dinner'))

class Cat(models.Model):
    name = models.CharField(max_length=100)
    breed = models.CharField(max_length=100)
    description = models.TextField(max_length=250)
    age = models.IntegerField()
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    toys = models.ManyToManyField('Toy', blank=True)

    def __str__(self):
        return self.name

    def get_absolute_url(self):
        return reverse('cat-detail', kwargs={'cat_id': self.id})

class Feeding(models.Model):
    date = models.DateField('Feeding date')
    meal = models.CharField(max_length=1, choices=MEALS, default='B')
    cat = models.ForeignKey(Cat, on_delete=models.CASCADE)

    class Meta:
        ordering = ['-date']

    def __str__(self):
        return f"{self.get_meal_display()} on {self.date}"

class Toy(models.Model):
    name = models.CharField(max_length=50)
    color = models.CharField(max_length=20)

    def __str__(self):
        return self.name

    def get_absolute_url(self):
        return reverse('toy-detail', kwargs={'pk': self.id})
```
## Protecting Views
```bash

# Function-based
from django.contrib.auth.decorators import login_required

@login_required
def cat_detail(request, cat_id):
    ...

# Class-based
from django.contrib.auth.mixins import LoginRequiredMixin

class CatCreate(LoginRequiredMixin, CreateView):
    ...
```

## Template Inheritance (base.html snippet)

```bash
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>{% block title %}Cat Collector{% endblock %}</title>
  <link rel="stylesheet" href="{% static 'css/base.css' %}">
  {% block head %}{% endblock %}
</head>
<body>
  <header>
    <nav>
      <ul>
        {% if user.is_authenticated %}
          <li><a href="{% url 'cat-index' %}">My Cats</a></li>
          <li><a href="{% url 'cat-create' %}">Add Cat</a></li>
          <li>
            <form method="post" action="{% url 'logout' %}">
              {% csrf_token %}
              <button type="submit">Log out</button>
            </form>
          </li>
        {% else %}
          <li><a href="{% url 'login' %}">Log in</a></li>
          <li><a href="{% url 'signup' %}">Sign up</a></li>
        {% endif %}
      </ul>
    </nav>
  </header>

  <main>
    {% block content %}{% endblock %}
  </main>
</body>
</html>
```
# Most Common Gotchas
- Forgot **{% load static %}** → static files 404
- Forgot **{% csrf_token %}** in POST forms → 403
- Forgot to migrate after model change → table missing / field errors
- Using **.get()** without handling DoesNotExist → crash
- Hard-coding URLs instead of **{% url %}** → breaks when you rename routes
- Not restarting server after adding new static files
**LoginRequiredMixin** must come before other view classes

# One-page mental map

```bash
URL → urls.py ─┬─ function view (@login_required)
               └─ class-based view (LoginRequiredMixin + CreateView/UpdateView/etc)

View → gets data (ORM: .filter(), .get(), .all(), .exclude())
     → passes context dict to render(template, context)
     OR redirects

Model → defines fields + relationships
     → makemigrations → migrate

Template → extends base.html
         → uses {% block %}, {{ var }}, {% for %}, {% if %}, {% url %}

Auth → @login_required / LoginRequiredMixin
     → request.user
     → user.is_authenticated in templates
```