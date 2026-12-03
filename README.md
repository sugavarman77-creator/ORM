# Food Delivery ORM

A Django application for managing an online food delivery platform using Django ORM.

## DATE

03 December 2026

## REG NO

26016351

## AIM

To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).

## DESIGN STEPS

### STEP 1:
Use the `FoodHub` Django project and its `foodapp` application.

### STEP 2:
Define the `Customer`, `Restaurant`, `MenuItem`, `Order`, and `OrderItem` database models with Django ORM fields and relationships.

### STEP 3:
Register the models in Django admin and configure list columns, search, and filters for managing records.

### STEP 4:
Apply migrations, create an administrator account, and add or manage food delivery records in the admin site.

## PROGRAM

The model definitions are in [models.py](FoodHub/foodapp/models.py), and their Django admin configuration is in [admin.py](FoodHub/foodapp/admin.py).

- `Customer` stores customer contact and address details.
- `Restaurant` stores restaurant contact and address details.
- `MenuItem` belongs to a restaurant and stores its name, price, and description.
- `Order` belongs to a customer and stores its date and status.
- `OrderItem` connects an order to a menu item and stores the quantity.

The relationships between these models are shown in the entity relationship diagram below.

To run the project from the VS Code terminal:

```powershell
cd FoodHub
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 127.0.0.1:8000
```

Open `http://127.0.0.1:8000/admin/` to manage the records.

### Complete project source code

The following code blocks contain the current Python source files used by the project.

#### FoodHub/manage.py

```python
#!/usr/bin/env python
import os
import sys

if __name__ == "__main__":
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "FoodHub.settings")
    from django.core.management import execute_from_command_line
    execute_from_command_line(sys.argv)
```

#### FoodHub/FoodHub/settings.py

```python
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent
SECRET_KEY = "django-insecure-food-app-local-development-key"
DEBUG = True
ALLOWED_HOSTS = ["127.0.0.1", "localhost"]

INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "foodapp.apps.FoodappConfig",
]

MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]

ROOT_URLCONF = "FoodHub.urls"

TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [],
        "APP_DIRS": True,
        "OPTIONS": {
            "context_processors": [
                "django.template.context_processors.request",
                "django.contrib.auth.context_processors.auth",
                "django.contrib.messages.context_processors.messages",
            ],
        },
    },
]

WSGI_APPLICATION = "FoodHub.wsgi.application"
ASGI_APPLICATION = "FoodHub.asgi.application"

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}

AUTH_PASSWORD_VALIDATORS = []
LANGUAGE_CODE = "en-us"
TIME_ZONE = "Asia/Kolkata"
USE_I18N = True
USE_TZ = True
STATIC_URL = "static/"
DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"
```

#### FoodHub/FoodHub/urls.py

```python
from django.contrib import admin
from django.urls import path

urlpatterns = [
    path("admin/", admin.site.urls),
]
```

#### FoodHub/FoodHub/asgi.py

```python
"""ASGI config for FoodHub project."""
import os
from django.core.asgi import get_asgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "FoodHub.settings")
application = get_asgi_application()
```

#### FoodHub/FoodHub/wsgi.py

```python
"""WSGI config for FoodHub project."""
import os
from django.core.wsgi import get_wsgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "FoodHub.settings")
application = get_wsgi_application()
```

#### FoodHub/foodapp/apps.py

```python
from django.apps import AppConfig


class FoodappConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "foodapp"
    verbose_name = "Food app"
```

#### FoodHub/foodapp/models.py

```python
from django.db import models


class Customer(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)
    phone = models.CharField(max_length=15)
    address = models.TextField()

    def __str__(self):
        return self.name


class Restaurant(models.Model):
    name = models.CharField(max_length=100)
    address = models.TextField()
    phone = models.CharField(max_length=15)

    def __str__(self):
        return self.name


class MenuItem(models.Model):
    restaurant = models.ForeignKey(Restaurant, on_delete=models.CASCADE)
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=8, decimal_places=2)
    description = models.TextField()

    def __str__(self):
        return self.name


class Order(models.Model):
    customer = models.ForeignKey(Customer, on_delete=models.CASCADE)
    order_date = models.DateTimeField(auto_now_add=True)
    status = models.CharField(max_length=30, default="Pending")

    def __str__(self):
        return f"Order {self.id} - {self.customer.name}"


class OrderItem(models.Model):
    order = models.ForeignKey(Order, on_delete=models.CASCADE)
    menu_item = models.ForeignKey(MenuItem, on_delete=models.CASCADE)
    quantity = models.PositiveIntegerField(default=1)

    def __str__(self):
        return self.menu_item.name
```

#### FoodHub/foodapp/admin.py

```python
from django.contrib import admin
from .models import Customer, Restaurant, MenuItem, Order, OrderItem


@admin.register(Customer)
class CustomerAdmin(admin.ModelAdmin):
    list_display = ("id", "name", "email", "phone")
    search_fields = ("name", "email", "phone")


@admin.register(Restaurant)
class RestaurantAdmin(admin.ModelAdmin):
    list_display = ("id", "name", "phone", "address")
    search_fields = ("name", "phone", "address")


@admin.register(MenuItem)
class MenuItemAdmin(admin.ModelAdmin):
    list_display = ("id", "name", "restaurant", "price")
    list_filter = ("restaurant",)
    search_fields = ("name", "restaurant__name")


@admin.register(Order)
class OrderAdmin(admin.ModelAdmin):
    list_display = ("id", "customer", "order_date", "status")
    list_filter = ("status", "order_date")
    search_fields = ("customer__name", "status")


@admin.register(OrderItem)
class OrderItemAdmin(admin.ModelAdmin):
    list_display = ("id", "order", "menu_item", "quantity")
    search_fields = ("menu_item__name", "order__customer__name")


admin.site.site_header = "Food app administration"
admin.site.site_title = "Food app admin"
admin.site.index_title = "Manage food delivery records"
```

#### FoodHub/foodapp/migrations/0001_initial.py

```python
# Generated by Django 6.1.3 on 2026-12-03 06:01

import django.db.models.deletion
from django.db import migrations, models


class Migration(migrations.Migration):

    initial = True

    dependencies = [
    ]

    operations = [
        migrations.CreateModel(
            name='Customer',
            fields=[
                ('id', models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name='ID')),
                ('name', models.CharField(max_length=100)),
                ('email', models.EmailField(max_length=254, unique=True)),
                ('phone', models.CharField(max_length=15)),
                ('address', models.TextField()),
            ],
        ),
        migrations.CreateModel(
            name='MenuItem',
            fields=[
                ('id', models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name='ID')),
                ('name', models.CharField(max_length=100)),
                ('price', models.DecimalField(decimal_places=2, max_digits=8)),
                ('description', models.TextField()),
            ],
        ),
        migrations.CreateModel(
            name='Restaurant',
            fields=[
                ('id', models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name='ID')),
                ('name', models.CharField(max_length=100)),
                ('address', models.TextField()),
                ('phone', models.CharField(max_length=15)),
            ],
        ),
        migrations.CreateModel(
            name='Order',
            fields=[
                ('id', models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name='ID')),
                ('order_date', models.DateTimeField(auto_now_add=True)),
                ('status', models.CharField(default='Pending', max_length=30)),
                ('customer', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, to='foodapp.customer')),
            ],
        ),
        migrations.CreateModel(
            name='OrderItem',
            fields=[
                ('id', models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name='ID')),
                ('quantity', models.PositiveIntegerField(default=1)),
                ('menu_item', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, to='foodapp.menuitem')),
                ('order', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, to='foodapp.order')),
            ],
        ),
        migrations.AddField(
            model_name='menuitem',
            name='restaurant',
            field=models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, to='foodapp.restaurant'),
        ),
    ]
```

## ENTITY RELATIONSHIP DIAGRAM

```mermaid
erDiagram
    CUSTOMER ||--o{ FOOD_ORDER : places
    RESTAURANT ||--o{ MENU_ITEM : offers
    FOOD_ORDER ||--o{ ORDER_ITEM : contains
    MENU_ITEM ||--o{ ORDER_ITEM : appears_in

    CUSTOMER {
        int id PK
        string name
        string email
        string phone
        text address
    }
    RESTAURANT {
        int id PK
        string name
        text address
        string phone
    }
    MENU_ITEM {
        int id PK
        int restaurant_id FK
        string name
        decimal price
        text description
    }
    FOOD_ORDER {
        int id PK
        int customer_id FK
        datetime order_date
        string status
    }
    ORDER_ITEM {
        int id PK
        int order_id FK
        int menu_item_id FK
        int quantity
    }
```

## OUTPUT

### Admin login

![Food app admin login](FoodHub/output/admin-login.png)

### Orders

![Food app orders in Django admin](FoodHub/output/orders.png)

### Restaurants

![Food app restaurants in Django admin](FoodHub/output/restaurants.png)

## RESULT

The FoodHub ORM application was run successfully, and its food delivery records can be managed through the Django admin site.