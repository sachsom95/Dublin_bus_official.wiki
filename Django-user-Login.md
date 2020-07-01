We made a user registration but we are not able to log them in. Currently, we can only log in to the admin page. But this page is restricted to just admins. We need a login page for the general public. Most of the stuff is already taken care of by Django in the backend. We can use Djangos default login views. So first import the login and logout modules into our PROJECTS `url.py` not apps `url.py`.
so go to our projects `url.py` and import the following

```py
from django.contrib.auth import views as auth_views
```
The reason for using 'as' is because we have in the same module imported different views so we need an alias. Now we add the paths views so we will use Django views for login and logout as follows.

```py
    path('login/', auth_views.LoginView.as_view(),name='login'),
    path('login/', auth_views.LogoutView.as_view(),name='logout'),
```

Notice the views it's different from what we used to do. These are class-based views. These views will handle all the logic except the templates. So if we go and run the server and go to login we get an error screen. with the following errors

```py
Exception Type:TemplateDoesNotExist 
Exception Value:registration/login.html
```
here Django is looking for a template called login.html in registration. However, for us it makes sense to have a login template in the user app along with register.html and we can have Django look there instead.
To do that we modify the paths in our project `url.py`

```py
path('login/', auth_views.LoginView.as_view(template_name='users/login.html'),name='login'),
path('logout/', auth_views.LogoutView.as_view(template_name='users/logout.html'),name='logout')
```

By providing a parameter `template_name = LOCATION_TO_SEARCH/TEMPLATE.html`. Now if check out the error it shows that Django is looking at user/login.html. So now we go to `users/templates/users` and make a login.html. So in our login.html we will copy all stuff from register.html and modify some parts like. The small link to Sign up and URL to redirect like this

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
With this setting, if we go and login we can see that we will be redirected to the home page. Now if we try login again we are redirected to our home page but we don't have any feedback on whether we are logged in or not. But since we logged in with the admin account if we simply redirect ourselves to the admin page we have automatic access to the site admin page. Now in the admin page, if we logout from there and try to login again we will be redirected to the Django admin login page and not our login page. Now let's do some modification to our registration view. Currently, after registration the site redirects to the home page but we would like it to be redirected to the login page. For that, we can modify our register View to login and also change the message a bit like this.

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

Now let's work on our logout. If we go back to our PROJECTS `url.py` we have the logout view redirected to our custom template. But let's say we didn't put our own custom view and go to '/logout'. Then we see that we will be redirected to the admin logout page. And if we press the login button there we expose the admin login page. So we don't want that we should only redirect to our logout page which is accessible to the general public.

So let's make a logout.html same way we made login.html and modify it like this:

```html
{% extends "blog/base.html" %}
{% block content %}

<div class = "content-section">
 <h2>You have been Logged out</h2>
        <div class="border-top pt-3">
            <small class="text-muted">Already Have an account?
                <a  href="{% url 'login' %}">Login here</a>
            </small>
        </div>
    
    
</div>
{% endblock content%}

```

So now that our login and logout are working let's modify our navigation bar so that our navigation bar changes accordingly. Like if the user is logged in he should see a link to logout and if logged out see a link to login.
For this let's go back to our 'base.html' in our app and find the navigation section it would look something like this.

```html
          <div class="collapse navbar-collapse" id="navbarToggle">
            <div class="navbar-nav mr-auto">
              <a class="nav-item nav-link" href="{% url 'blog-home' %}">Home</a>
              <a class="nav-item nav-link" href="{% url 'blog-about' %}">About</a>
            </div>
            <!-- Navbar Right Side -->
           WE MAKE MODIFICATION HERE
            <div class="navbar-nav">
              <a class="nav-item nav-link" href="{% url 'login' %}">Login</a>
              <a class="nav-item nav-link" href="{% url 'register' %}">Register</a>
            </div>
          </div>
```

So we add a conditional to navbar such that if the user is logged in we render something else and if logged out show another thing. For this we will use a conditional to check if the user is logged in and this is taken care of by Django.

we use `user.is_authenticated` for checking if the user is logged in

```html

            <div class="navbar-nav">
              {% if user.is_authenticated %}
              <a class="nav-item nav-link" href="{% url 'logout' %}">Logout</a>
              {% else %}
              <a class="nav-item nav-link" href="{% url 'login' %}">Login</a>
              <a class="nav-item nav-link" href="{% url 'register' %}">Register</a>
              {% endif %}
            </div>
``` 

Note: If a user is logged in we need to prevent access to the login page for the user then we can in our `urls.py` of our PROJECT modify it as follows.

```py

path('login/', auth_views.LoginView.as_view(template_name='users/login.html', redirect_authenticated_user=True), name='login')

```
<h3> Restricting routes based on login </h3>

For this let's make a user profile page so that users will only be able to access the page if they are logged in. So let's go to our base.html to add profiles to navigation and this will appear only if user is logged in.

```html
              {% if user.is_authenticated %}
              <a class="nav-item nav-link" href="{% url 'logout' %}">Logout</a>
              MODIFICATIONS HERE!!
              <a class="nav-item nav-link" href="{% url 'profile' %}">Profile</a>
              {% else %}
              <a class="nav-item nav-link" href="{% url 'login' %}">Login</a>
              <a class="nav-item nav-link" href="{% url 'register' %}">Register</a>
              {% endif %}
```

Now go to our PROJECTS'S URLs profile and add a URL to a profile page that we will make.

so it will be 

```py
    path('profile/',user_views.profile,name='profile'),
```
And now go to our users app and in that  `views.py` add the logic, for now, we will just render the user name before that let's make a 'profile.html' in users app

```html
{% extends "blog/base.html" %}
{% block content %}

<h1>{{ user.username }}</h1>>

{% endblock content%}
```

 Go to 'base.html' and add it to navigation

```py
{% if user.is_authenticated %}
   <a class="nav-item nav-link" href="{% url 'logout' %}">Logout</a>
   <a class="nav-item nav-link" href="{% url 'profile' %}">Profile</a>
{% else %}
```
 and in users app 'view.py' add the logic which is 

```py
def profile(request):
    return render(request, 'users/profile.html')
```
Now if we run server, login, and go to the profile we should see our user name. If we logout and access via routes we can still access the profile page however the username is not displayed to us. This is a behavior we don't want.

To prevent this we use the <b> login required decorator</b>. To use that we need to import `from django.contrib.auth.decorators import login_required`

and then add the decorator as follows

```py
from django.contrib.auth.decorators import login_required

@login_required
def profile(request):
    return render(request, 'users/profile.html')

```

The implementation is different for class-based views. Now if you try to access the profile page you will get an error and error is as follows: 'The current path, accounts/login/, didn't match any of these.' . This is because Django looks for login page in default location but we had a different login page so we need to configure that. So go back to PROJECT settings and add the following. 

```
LOGIN_URL = 'NAME OF YOUR LOCATION TO REDIRECT'

```

example


```py
LOGIN_URL = 'login'

```


And now if a user tries to access the website part which is restricted to the logged-in user he will be redirected to login page. Another interesting feature about this is that if we look at link we see a next redirection which means once we are logged in Django will take us back to page we were trying to access without the loggin in which is cool.
