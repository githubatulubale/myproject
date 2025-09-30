# Django REST Framework Setup

This project demonstrates how to create a simple REST API using **Django** and **Django REST Framework (DRF)**.

---

## 🚀 Steps to Setup

### 1. Create a Folder
```bash
mkdir myproject
cd myproject
```

### 2. Install Django & DRF
```bash
pip install django djangorestframework
```

### 3. Create Django Project
```bash
django-admin startproject myproject
```

### 4. Create Django App
```bash
python manage.py startapp api
```

### 5. Add app to settings
Open `myproject/settings.py` and add:
```python
INSTALLED_APPS = [
    ...
    'rest_framework',
    'api',
]
```

### 6. Create Model
In `api/models.py`:
```python
from django.db import models

class Book(models.Model):
    title = models.CharField(max_length=100)
    author = models.CharField(max_length=100)

    def __str__(self):
        return self.title
```

Run migrations:
```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Create Serializer
Create `api/serializers.py`:
```python
from rest_framework import serializers
from .models import Book

class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = '__all__'
```

### 8. Create View
In `api/views.py`:
```python
from rest_framework import viewsets
from .models import Book
from .serializers import BookSerializer

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

### 9. Create App URLs
Create `api/urls.py`:
```python
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from .views import BookViewSet

router = DefaultRouter()
router.register(r'books', BookViewSet)

urlpatterns = [
    path('', include(router.urls)),
]
```

### 10. Update Project URLs
In `myproject/urls.py`:
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include('api.urls')),
]
```

### 11. Run the server
```bash
python manage.py runserver
```

========django restframework setup =======

1. create folder
2. pip install djangorestframework
3. create django project ( django-admin startproject myprojec
4. myproject/python manage.py startapp api
5. write and setup the app name in settings.py
6. create model in our app/model.py
7. create file for serilizer in serializers file
8. create view
9. create app url 
10. create myproject url
