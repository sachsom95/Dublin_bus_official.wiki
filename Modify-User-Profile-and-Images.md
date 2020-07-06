Our next order of business is to make a form in our accounts page to update user profile and leap card info. Also, work on the profile image to resize. For this, we will again extend our user forms. So go to `forms.py` in users app. We already have a user registration form now we will make new forms here as well. We will be extending the form from `form.Modelform` this is a special form which is used to deal with specific models.

```py 

class UserUpdateForm(forms.ModelForm):
    email = forms.EmailField()

    class Meta:
        model = User
        fields = ['username', 'email']
```
So we make a class called UserUpdateForm and extend it from forms.ModelForm. Next have all the fields necessary fields for us we will have an email field. Then make a Meta class which will tell what model to use which will be here User. We didn't add a field for username as we are extending from the User model. Notice that we didn't modify the profile picture here this is because the profile picture is in Profile model. So in order to modify profile picture we need to create another form. So first import Profile model here then 

```py
from . models import Profile


class ProfileUpdateForm(forms.ModelForm):
    class Meta:
        model = Profile
        fields = ['image']

```

We will only work on one field and that is 'image'. So now we have 2 forms these will look like one when we render it in html. Now lets add the forms to our apps view. so go to user `views.py` import the forms `from .forms import UserRegisterForm , UserUpdateForm, ProfileUpdateForm
` . 
Now in our profile function, we will instantiate both the forms. After which we need to pass these forms for that lets make a context dictionary and pass it to the template.

```py

@login_required
def profile(request):
    u_form = UserUpdateForm()
    p_form = ProfileUpdateForm()

    context = {
        'u_form':u_form,
        'p_form':p_form
    }
   return render(request, 'users/profile.html',context)

```

Now in our profile page copy the form from registration.html and paste it in the appropriate places and make the modification.

```html

<form method="POST" enctype="multipart/form-data">
        {% csrf_token %}
        <fieldset class="form-group">
            <legend class="border-bottom mb-4"> Profile Info</legend>
            {{ u_form|crispy }}
            {{ p_form|crispy }}

        </fieldset>
        <div class = "form-group">
            <button class="btn btn-outline-info" type="submit">Update</button>
        </div>
        
    </form>

```

So in order for both the forms to appear together, we will do something as shown above. Now since we are passing in image data we need to add an `enctype` basically an encoding to our post else we won't be able to post pictures so remember to add this to our forms `<form method="POST" enctype="multipart/form-data">`  Now if you run the server we can see the profile page has been updated. If you look at it the fields are not filled with the current user information. So the forms are expected to work with the instances which they are trying to capture. We can pass in our current instances of it to and the form will be filled so our profile function will be updated as follows.

```py

@login_required
def profile(request):
    u_form = UserUpdateForm(instance=request.user)
    p_form = ProfileUpdateForm(instance=request.user.profile)

```

Now we need to create a conditional for the forms in that conditional we will pass in the request objects as well so to pass in data.

```py

    

    
@login_required
def profile(request):
    if request.method == 'POST':
        u_form = UserUpdateForm(request.POST,instance=request.user)
        p_form = ProfileUpdateForm(request.POST,
            request.FILES,instance = request.user.profile)
        if u_form.is_valid() and p_form.is_valid():
            u_form.save()
            p_form.save()
            messages.success(request, f"Your account updated")
            return redirect('profile')
    else:
        u_form = UserUpdateForm(instance=request.user)
        p_form = ProfileUpdateForm(instance=request.user.profile)

    context = {
        'u_form':u_form,
        'p_form':p_form
    }
    


    return render(request, 'users/profile.html',context)

```

in the p_form we have 2 request one from form and another one from file for the image after that we check if the forms are valid and we save them. Once that is done we can generate a message like the one we made for registration of user. After that we must redirect to avoid sending the POST request again. 

Now try running it. Update the user go back in the admin page and see if the changes are reflected. 

<h3> Resize Images </h3>
Our next task is to resize images as we don't need large images for our profile picture. We use pillow package for picture pre-processing. We will need to over-ride save method in user model. So make a function called save() in users `model.py` 

```py

from django.db import models
# user model
from django.contrib.auth.models import User
# the pillow stuff for images
from PIL import Image

class Profile(models.Model):
    user = models.OneToOneField(User,on_delete=models.CASCADE)
    image = models.ImageField(default='default.jpg',upload_to='profile_pics')


    def __str__(self):
        return f'{self.user.username} Profile'

    def save(self):
        super().save()

        img = Image.open(self.image.path)

        if img.height > 200 or img.width >200 :
            output_size =(200,200)
            img.thumbnail(output_size)
            img.save(self.image.path)

```
Here we inherit save() using super then open image using pillow, check the dimension and save using pillow

and its done!!!


