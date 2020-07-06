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
    u_form = UserRegisterForm()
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
    u_form = UserRegisterForm(instance=request.user)
    p_form = ProfileUpdateForm(instance=request.user.profile)

```
