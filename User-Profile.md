Now that we implemented User registration, login, and logout Its time we worked on user profile specifically maybe add a profile picture, leap card information, retrieve balance info, etc. So we will start with the default users model. The default users model doesn't have a field for the profile pictures. So we will need to extend it and create a new profile model which will have a one to one relation with user model. So we will make the profile model in our users app in `models.py`. So first extend the users model into our models.py by importing it using.
`from django.contrib.auth.models import User`. Now make a 'Profile' class extending models and have a field called user which has a one to one relationship with User and delete option set to cascade so that if 'user' is deleted the profile is also deleted with it.

```py

from django.db import models
# user model
from django.contrib.auth.models import User

class Profile(models.Model):
    user = models.OneToOneField(User,on_delete=models.CASCADE)
    image = models.ImageField(default='default.jpg',upload_to='profile_pics')


    def __str__(self):
        return f'{self.user.username} Profile'


```

next we added a field called image with a default value and location where it will store. Now that we made the class lets Add in a __str__ method to see the objects. Now we made modifications to bd so we need to do migrations. So in terminal go to our projects and type `python manage.py makemigrations` This will create an error asking us to install pillow a library for images in python. so do a `conda install pillow`. And do a make migration. This will create a migrations file in users migration folder. We haven't actually done any migrations. To do that run `python manage.py migrate`. Now that we made the changes to DB we want to view them in our admin page for that we need to register it so go to the users `admin.py`

```py

from django.contrib import admin

# Register your models here.
from .models import Profile

admin.site.register(Profile)

```

