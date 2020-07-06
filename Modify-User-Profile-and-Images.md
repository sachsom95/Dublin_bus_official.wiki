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