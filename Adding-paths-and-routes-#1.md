**Add function that handles logic for the page**

def home(request):
return HttpResponse('<>Blog Home<>')

**Add path to urls.py**

from . import views

urlpatterns = [
path('', views.home, name='blog-home'),
path('about', views.about, name='blog-about')

**Add path to urls.py on projects module**

from django.urls import path, include

urlpatterns = [
path('admin/', admin.site.urls),
path('blog/', include('blog.urls')),
]

***By leaving 'blog/ '' will return Blog as Root of the page.**