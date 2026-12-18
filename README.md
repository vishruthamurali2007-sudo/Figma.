# Ex09 Event Registration Web Application
# Date:07/12/2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma
# CODE:
### `sportsday/myapp/models.py`
```python
from django.db import models


class Registration(models.Model):
    """Stores a student's Sports Day event registration."""

    EVENT_CHOICES = [
        ('CRICKET', 'Cricket'),
        ('VOLLEY BALL', 'Volley Ball'),
        ('BASKET BALL', 'Basket Ball'),
        ('FOOTBALL', 'Football'),
        ('RELAY', 'Relay'),
    ]

    name = models.CharField(max_length=120)
    reg_no = models.CharField(max_length=40)
    mobile_no = models.CharField(max_length=20)
    age = models.PositiveIntegerField()
    dept = models.CharField(max_length=50)
    event = models.CharField(max_length=40, choices=EVENT_CHOICES, default='CRICKET')
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['-created_at']

    def __str__(self) -> str:
        return f"{self.name} ({self.reg_no}) - {self.event}"
```

### `sportsday/myapp/views.py`
```python
import json
from django.http import JsonResponse
from django.shortcuts import render
from django.views.decorators.csrf import ensure_csrf_cookie
from django.views.decorators.http import require_GET, require_POST
from .models import Registration


@ensure_csrf_cookie
def index(request):
    """Render the Sports Day Event Registration Figma web prototype."""
    return render(request, 'myapp/index.html')


@require_POST
def register_event(request):
    """Validate and save a Sports Day event registration submission."""
    try:
        data = json.loads(request.body.decode('utf-8'))
    except (json.JSONDecodeError, UnicodeDecodeError):
        return JsonResponse({'ok': False, 'error': 'Invalid JSON payload.'}, status=400)

    name = str(data.get('name', '')).strip()
    reg_no = str(data.get('reg_no', '')).strip()
    mobile_no = str(data.get('mobile_no', '')).strip()
    dept = str(data.get('dept', '')).strip()
    event = str(data.get('event', 'CRICKET')).strip().upper() or 'CRICKET'

    try:
        age = int(data.get('age', 0))
    except (TypeError, ValueError):
        age = 0

    if not all([name, reg_no, mobile_no, dept]) or age < 15 or age > 60:
        return JsonResponse(
            {'ok': False, 'error': 'Please fill all fields with valid details (Age 15-60).'},
            status=400,
        )

    valid_events = {choice[0] for choice in Registration.EVENT_CHOICES}
    if event not in valid_events:
        event = 'CRICKET'

    entry = Registration.objects.create(
        name=name,
        reg_no=reg_no,
        mobile_no=mobile_no,
        age=age,
        dept=dept,
        event=event,
    )

    return JsonResponse(
        {
            'ok': True,
            'registration': {
                'id': entry.id,
                'name': entry.name,
                'reg_no': entry.reg_no,
                'mobile_no': entry.mobile_no,
                'age': entry.age,
                'dept': entry.dept,
                'event': entry.event,
            },
        },
        status=201,
    )


@require_GET
def list_registrations(request):
    """Return recent Sports Day registrations for the dashboard drawer."""
    entries = list(
        Registration.objects.values('id', 'name', 'reg_no', 'mobile_no', 'age', 'dept', 'event')[:25]
    )
    return JsonResponse({'ok': True, 'registrations': entries})
```

### `sportsday/myapp/urls.py`
```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.index, name='index'),
    path('api/register/', views.register_event, name='register_event'),
    path('api/registrations/', views.list_registrations, name='list_registrations'),
]
```

### `sportsday/sportsday/urls.py`
```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('myapp.urls')),
]
```

### `sportsday/myapp/templates/myapp/index.html`
- Interactive 4-screen Figma prototype (`Android Small - 1` Welcome/Login/Register, `Android Small - 2` Sports Day Events, `Android Small - 3` Event Registration Form, `Android Small - 4` Thank You) with both **Interactive Prototype** and **All 4 Screens (Figma Board)** views.

# OUTPUT:
<img width="1400" height="760" alt="image" src="https://github.com/user-attachments/assets/bacac656-225a-46cf-9240-2d917914ab6e" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
