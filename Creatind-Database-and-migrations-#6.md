Database and Migrations

ORM = Object Relational Mapper
This programming technique allows us to access Databases.

In order to create DB, we will have to follow this steps (everything within models.py, otherwise will be indicated).

1. Create our Post Class
class Post(models.Model)

Add lines of code:
title = models.CharField(max_length=100)
content = models.TextField()
date_posted = models.DateTimeField(default=timezone.now)

Import => django.utils import timezone

Import => django.contrib.auth.models import User
author = models.ForeignKey(User, on_delete=models.CASCADE)

In terminal:

=> python manage.py makemigrations
=> python manage.py sqlmigrate blog 0001
=> python manage.py migrate
=> python manage.py shell (this commands runs Django shell)

Run within Shell
Querys used in Django Shell

=> from blog.models import Post
=> from django.contrib.auth.models import User

=> user.objects.all()
=> user.objects.fisrt()
=> user.objects.filter(username=' ')
=> user.objects.filter(username=' ').first()
=> user = user.objects.filter(username=' ').first()
=> user.id
=> user.pk (primary key)
=> user = user.objects.get(id=1)
=> Post.objects.all()
=> post_1 = Post(title = 'Blog 1', content = 'First Post Content!', autthor = 'user')
=> post_1.save()
<QuerySet [<Post : Postobject(1)>]
=> exit()

Note
Every time you exit the Shell, whenever you return you have to start all over again. In other words, everything is lost, except for the objects you may have saved.
If you want to do some modifications, make sure you save!

=> You have to create a dunder ¨str¨ method. (This is done within models.py)
def str(self):
return self.title

** Within views.py**
=> Import
from .models import Post

To modify Date
Within home.html:
=> add
|date:"F d, Y" (line 9)
This will give a format to our date method.

Finally

Within admin.py
=> add:
from .models import Post

admin.site.register(Post)