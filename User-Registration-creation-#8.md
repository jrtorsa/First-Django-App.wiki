This register app will enable us to register users, give a user a user name and password.
Also, this will enable the user to add posts, comments, etc.

User Registration

First, we will have to create an app that will handle the logic of the user's log in.

In terminal
=> python manage.py startapp users

Go to settings.py

=>add
=>under INSTALLED_APPS => 'users.apps.UserConfig',

Go to views.py (under users folder)

=>add

from django.shortcuts import render**, redirect** (add it)
from django.contrib import messages
from .forms import UserRegisterForm

def register(request):
if request.method == 'POST':
form = UserRegisterForm(request.POST)
if form.is_valid():
form.save()
username = form.cleaned_data.get('username')
messages.success(request, f'Account created for {username}!')
return redirect('blog-home')

Note: Methods for messages:
=> messages.debug
=> messages.info
=> messages.success
=> messages.warning
=> messages.error

=>You have to create a folder named users on the root of app. Then create a sub folder named templates. Then create a subfolder within the recently created folders, named users. Create a file called register.html

root => users => template => users => register.html

In register.html

=> add the next block of code

{% extends "blog/base.html" %}
{% load crispy_forms_tags %}
{% block content %}


{% csrf_token %}

Join Today
{{ form|crispy }}


Sign Up




Already Have an Account? Sign In



{% endblock content %}
Note: Crispy forms was installed during the procedure of creating a form template.
=> pip install django-crispy-forms

Within urls.oy on project folder
=> add the next block of code:
=> from users import views as user_views
=> path('register/', user_views.register, name='register')