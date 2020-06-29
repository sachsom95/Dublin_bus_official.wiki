We made a user registration but we are not able to log them in. Currently, we can only log in to the admin page. But this page is restricted to just admins. We need a login page for the general public. Most of the stuff is already taken care of by Django in the backend. We can use Djangos default login views. So first import the login and logout modules into our PROJECTS `url.py` not apps `url.py`.
so go to our projects `url.py` and import the following

```py
from django.contrib.auth import views as auth_views
```
The reason for using 'as' is because we have in the same module imported different views so we need an alias. Now we add the paths views so we will use django views for login and logout as follows.

```py
    path('login/', auth_views.LoginView.as_view(),name='login'),
    path('login/', auth_views.LogoutView.as_view(),name='logout'),
```

Notice the views it's different from what we used to do. These are class-based views. These views will handle all the logic except the templates. So if we go and run the server and go to login we get an error screen. with the following errors

```py
Exception Type:TemplateDoesNotExist 
Exception Value:registration/login.html
```
here Django is looking for a template called login.html in registration. However, for us it makes sense to have a login template in user app along with register.html and we can have django look there instead.
To do that we modify the paths in our project `url.py`

```py
path('login/', auth_views.LoginView.as_view(template_name='users/login.html'),name='login'),
path('logout/', auth_views.LogoutView.as_view(template_name='users/logout.html'),name='logout')
```

By providing a parameter `template_name = LOCATION_TO_SEARCH/TEMPLATE.html`. Now if check out the error it shows that Django is looking at user/login.html. So now we go to `users/templates/users` and make a login.html. So in our login.html we will copy all stuff from register.html and modify some parts like. The small link to Sign up and and url to redirect like this

```html

{% extends "blog/base.html" %}
{% load crispy_forms_tags %}
{% block content %}

<div class = "content-section">
    <form method="POST">
        {% csrf_token %}
        <fieldset class="form-group">
            <legend class="border-bottom mb-4"> Login</legend>
            {{ form|crispy }}
        </fieldset>
        <div class = "form-group">
            <button class="btn btn-outline-info" type="submit">Login</button>
        </div>
        <div class="border-top pt-3">
            <small class="text-muted">Need an Account?
                <a class = "ml-2" href="{% url 'register' %}">Sign Up Now</a>
            </small>
        </div>
    </form>
    
</div>


{% endblock content%}
```

Now run the Django server to see a functional login page. If we type wrong credentials we see that the form actually tells its wrong. But if we type correct credentials we see that we are redirected and we get an error page.

```py
Request Method:	GET
Request URL:	http://127.0.0.1:8000/accounts/profile/
```

we see that when we login we are trying to access a view called profile in accounts but we don't want that. We want to redirect to front page on login. This happens because Django set it this way. We can change it by doing the following.

Go to our PROJECTS settings.py file and at the end type

```py

LOGIN_REDIRECT_URL = 'NAME OF URL REDIRECT'

```
example
```py

LOGIN_REDIRECT_URL = 'blog-home'

```
With this setting, if we go and login we can see that we will be redirected to the home page. Now if we try login again we are redirected to our home page but we dont have any feedback on whether we are logged in or not. But since we logged in with the admin account if we simply redirect ourself to admin page we have automatic access to the site admin page. Now in admin page, if we logout from there and try to login again we will be redirected to the Django admin login page and not our login page. Now let's do some modification to our registration view. Currently, after registration the site redirects to the home page but we would like it to be redirected to login page. For that we can modify our register View to login and also change the message a bit like this.

```py
from django.shortcuts import render, redirect
from django.contrib import messages
from .forms import UserRegisterForm 
# Create your views here.
def register(request):
    if request.method == 'POST':
        form = UserRegisterForm(request.POST)
        if form.is_valid():
            form.save()
            username = form.cleaned_data.get('username')
            messages.success(request,f"Account created for{username} you can now login")
            return redirect('login')

    else:
        form = UserRegisterForm()
    return render(request,'users/register.html',{'form':form})
```