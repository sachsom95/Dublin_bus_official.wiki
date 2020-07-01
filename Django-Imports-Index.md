This page will be used as an index for all the imports we will use or know about. Because multiple users may use different libraries and will be hard to debug

***
1. `from django.urls import path,include`<br>
   used in urls.py to do tell where Django to look for modules when we go to a path

2. `from django.http import HttpResponse`<br>
   used in making HttpResponse in views.py\

3. `from django.shortcuts import render` <br>
    used to serve the template using the render command

4. `from django.db import models`<br>
    used in `models.py` for creation of model classes for db

5. `from django.contrib.auth.forms import UserCreationForm`<br>
    used to import the user registration forms which can make registration forms

6. `from django.contrib import messages`<br>
    used to create messages in webpage similar to a toast but not like a toast

7. `from django.contrib.auth.decorators import login_required`<br>
    used to enable login required decorator




