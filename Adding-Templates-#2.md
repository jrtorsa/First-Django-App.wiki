**Create a templates Folder**

Create a subdirectory within 'templates', you should call it like the name of your app. ('blog')
Create a new file 'home.html' and 'about.html' within app folder name; ie. ('blog')
Once templates>blog(app name)
Go to settings.py

Find INSTALLED_APPS=[
add=> 'blog.apps.BlogConfig',
**NOTE:**You should get used to adding applications to this list in order Django to search for modules and apps (DB included).
Go to views.py

def home(request):
return render(request, 'blog/home.html')
NOTE: We do not add our application into the INSTALLED_APPS list; that has been done with 'blog.apps.BlogConfig'

add: You may add as many pages your project may have.

def about(request):
return render(request, 'about/home.html')

NOTE: You may erase from django.httpresponse import httpresponse