Now that we implemented User registration, login, and logout Its time we worked on user profile specifically maybe add a profile picture, leap card information, retrieve balance info, etc. SO we will start with the default users model. The default users model doesn't have a field for the profile pictures. So we will need to extend it and create a new profile model which will have a one to one relation with user model. So we will make the profile model in our users app in `models.py`. So first extend the users model into our models.py by importing it using.
`from django.contrib.auth.models import User`. Now make a 'Profile' class extending models and have a field called user which has a one to one relationship with User and delete option set to cascade so that if 'user' is deleted the profile is also deleted with it.

```py

class Profile(models.Model):
    user = models.OneToOneField(User,on_delete=models.CASCADE)
    image = models.ImageField(default='default.jpg',upload_to='profile_pics')

```