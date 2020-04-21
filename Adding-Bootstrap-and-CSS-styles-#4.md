**Bootstrap**

You'll need to insert this code in base.html file between de head tags:
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

<!-- Bootstrap CSS -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">

<link rel="stylesheet" type="text/css" href="{% static 'blog/main.css' %}">
Create a new folder 'static' in 'blog' folder app.

Create a new folder within blog, i.e. blog=>static=>blog

Create a new file 'main.css', i.e. blog=>static=>blog=>main.css

Add code block at the top of base.html
{% load static %}

This line of code will allow to load our CSS file.
NOTE: Be aware of href="{% static 'blog/main.css' %}" in order to route correctly.

Reload Server (if necessary).

NOTE WATCH THIS
DO NOT HARD CODE
For:
href="" => use href="{% url 'blog-home' %}

Lastly, insert this code right before

<!-- jQuery first, then Popper.js, then Bootstrap JS -->
<script src="https://code.jquery.com/jquery-3.2.1.slim.min.js" integrity="sha384-KJ3o2DKtIkvYIK3UENzmM7KCkRr/rE9/Qpg6aAZGJwFDMVNA/GpGFF93hXpG5KkN" crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.12.9/umd/popper.min.js" integrity="sha384-ApNbgh9B+Y1QKtv3Rn7W3mgPxhU9K/ScQsAP7hUibX39j7fakFPskvXusvfa0b4Q" crossorigin="anonymous"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/js/bootstrap.min.js" integ