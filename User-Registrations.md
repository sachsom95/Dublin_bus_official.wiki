For the User registration, it's best to consider this as a separate app in our project. With that in mind, lets create a new app via the terminal go-to the place where we have  manage.py

```python
python manage.py startapp Name_of_app

```
so for us, we will make an app called users so it will be

```python
python manage.py startapp users
```
this should make a new folder will name of users 

<img width="206" alt="Screenshot 2020-06-21 at 20 16 12" src="https://user-images.githubusercontent.com/55349036/85233181-63758c80-b3fc-11ea-8b12-fd14923f0fa7.png">

we see that we have the main django_project folder, then the blog app folder where we were working and new user folder with all the app-specific files generated.

Our first order of operation must be the registration of app so go to our projects settings.py and scroll to `INSTALLED APPS =[]` and copy the class name of our app from `app.py` in users folder which will be ` UsersConfig
` and we will add it as `users.apps.UsersConfig`

<img width="320" alt="Screenshot 2020-06-21 at 20 26 13" src="https://user-images.githubusercontent.com/55349036/85233356-763c9100-b3fd-11ea-894c-3b08afba5f87.png">

Now go open our apps views.py we will create a view for our registration page but before that, if we are to make our own page for forms it will be really difficult and even in flask when we were using the WTF forms it was a lot of work but Django has an implementation of the forms in form of classes and we can use it. For us right now we are trying to make a registration page where users can come in and register and Django already has user registration form class implemented. These classes will be converted to HTML its similar to the ORM where we make a database class and Django makes the necessary SQL statements.

for this we need to make an import 

```python
from django.contrib.auth.forms import UserCreationForm
```
Now we create an instance of the form by calling the `UserCreationForm` class and in register function, we created like this

```python

from django.shortcuts import render
from django.contrib.auth.forms import UserCreationForm

# Create your views here.
def register(request):
    form = UserCreationForm()
    return render(request,'users/register.html',{'form':form})
```

<h3> Form </h3>

so here we render an Html from user/register.html which we will make and we pass a context dictionary with keyword 
form and we pass in the form instance into it.

Now let's make a template folder in our users app and as per Django convention, it will be `Django_project/users/templates/users/register.html`. Now that we made the file i'll copy the code from out about.html file in out blog project which extends the bus/base.html. So we can have inheritance happening between different apps as well.

```html
{% extends "blog/base.html" %}
{% block content %}

<div class = "content-section">
    <form method="POST">
        {% csrf_token %}
        <fieldset class="form-group">
            <legend class="border-bottom mb-4"> Join Today</legend>
            {{ form }}
        </fieldset>
        <div class = "form-group">
            <button class="btn btn-outline-info" type="submit">Sign Up</button>
        </div>
        <div class="border-top pt-3">
            <small class="text-muted">Already Have an Account?
                <a class = "ml-2" href="#">Sign In</a>
            </small>
        </div>
    </form>
    <div class="border-top pt-3">
        <small class="text-muted">Already Have an Account?
            <a class = "ml-2" href="#">Sign In</a>
        </small>
    </div>
</div>

{% endblock content%}
```
So inside the div, we have a special variable called `csrf token` this is a security token called Cross-Site Request Forgery token which prevents security vulnerabilities and Django needs this for the forms to work.
After the token is passed we create a fieldset to group related stuff in our form and then pass in the form class and Django creates the forms. Now we make a submit button. Then add a bit more bootstrap and functionality of the website

<h3> Linking of form </h3>

In our blog app we made our own `urls.py` as we had multiple pages inside the app. However this app we will have a /register link so we can put this directly in our Django_project urls.py. 

```python
from django.contrib import admin
from django.urls import path,include
# register user app
from users import views as user_views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('register',user_views.register,name='register'),
    path('',include('blog.urls')),
]
```

Here we need to import the views from users and rename the views as we have several views and add path 

```
path('register',user_views.register,name='register')
```

Now run the server and look at the register link. We see a form albeit not the cleanest form created. The major issue with the form right now is that it's basically a single line warped. One way to improve is to make each section of the form into a paragraph for this we modify our `{% form %}` to be `{{ form.as_p }}`. Now we can improve form using styling.
 
<h3> Submitting form </h3>

Now if we press the submit form it doesn't do anything this is because if we go back to the users/view there we simply made a form and rendered it. HTTP has several types of request and we need to do a POST request. But since we didn't specify anything the form just did a POST request back to our registration link. So in our views we need to create a conditional for GET and POST request, If we get a POST request we will need to specify where to dump the data and if we get a GET request we will have the page with the form rendered.

so we create the following code 

```python

from django.shortcuts import render
from django.contrib.auth.forms import UserCreationForm

# Create your views here.
def register(request):
    if request.method == 'POST':
        form = UserCreationForm(request.POST)
        if form.is_valid():
            username = form.cleaned_data.get('username')
    else:
        form = UserCreationForm()
    return render(request,'users/register.html',{'form':form})
```

we say if the request method is a type POST then pass the form object with the request.POST. After that use Djangos `cleaned_data.get` to filter and get 'username'. Now let's say we are successful we need to send the user back to the front page and maybe show a message that registration was successful. Which will disappear when the user refreshes the page.

for this, we need to import a library called messages from `from django.contrib import messages`. There are multiple types of messages

1. messages.debug
2. messages.success
3. messages.info
4. messages.warning
5. messages.error

we will use messages.success. So we will create a message by using `messages.success(request, "Account created for".format(username))` and then redirect the user for this we will need to import the redirect module from 
`from django.shortcuts import redirect`. Now that we implemented the redirect we need to put the message into our html for that we need to modify the templates. So we want to modify our base template as we want the alerts to be visible everywhere so we go back to our blog template and modify as follows.

```html

       <div class="col-md-8">
          {% if messages %}
              {% for messages in messages %}
                  <div class = "alert alert-{{ messages.tags }}">
                    {{ messages }}
                  </div>
              {% endfor %}
          {% endif %}
          {% block content %}{% endblock %}
        </div>
```

so first we use an if condition to check if a message was passed if so we have a div class with bootstrap alert
and since the Django alert matches with bootstrap alerts we can use the message tag with bootstrap that is why we have `{{ message.tags }}`. So if we have a success message the bootstrap class becomes alert-success. But how come message is known to our template. well Django does some backend ops which help in identifying it.

```python

from django.shortcuts import render, redirect
from django.contrib.auth.forms import UserCreationForm
from django.contrib import messages
# Create your views here.
def register(request):
    if request.method == 'POST':
        form = UserCreationForm(request.POST)
        if form.is_valid():
            username = form.cleaned_data.get('username')
            messages.success(request,f"Account created for{username}")
            return redirect('blog-home')

    else:
        form = UserCreationForm()
    return render(request,'users/register.html',{'form':form})
```

Now in our page if we entered anything wrong we won't have the fields removed this is because if we look at code if there was a POST then the form will have request.POST argument passed which is rendered and not the form without the argument hence the fields won't be cleaned a good thing.

We can save data using `form_instance.save()`. Now if we run the server and create a new user and check admin page and go to Users we can see that we have added the user but we don't have a field called email. So a way to add additional functionality is to inherit form and create a new form class.

<h3> Form inheritance </h3>

Create a python file in users app directory with name `forms.py`. There type the following code.

```python

from django import forms
from django.contrib.auth.models import User
from django.contrib.auth.forms import UserCreationForm


class UserRegisterForm(UserCreationForm):
    email = forms.EmailField()

    class Meta:
        model = User
        fields = ['username' ,'email','password1','password2']
```

First, we import forms, then we import the User model and then UserCreationForm. Next, we create a class which inherits from UserCreationForm and put an email form. Next, we need to make a class called Meta. The class meta is used to store configurations. The model will tell what ORM model we will interact with. And fields will describe the fields we will use and the order in which it will be used. Now go back to our users view.py and modify as follows

```python

from django.shortcuts import render, redirect
from django.contrib.auth.forms import UserCreationForm
from django.contrib import messages
from .forms import UserRegisterForm 
# Create your views here.
def register(request):
    if request.method == 'POST':
        form = UserRegisterForm(request.POST)
        if form.is_valid():
            form.save()
            username = form.cleaned_data.get('username')
            messages.success(request,f"Account created for{username}")
            return redirect('blog-home')

    else:
        form = UserRegisterForm()
    return render(request,'users/register.html',{'form':form})

```
We imported our new forms then used 'UserRegisterForm' to make the forms. Run the server to test it.

<h3> Making forms better </h3>

Our form still looks pretty bad for this we will use a third-party application called `CRISPY FORMS`. Which will style forms in bootstrap form. So first do `pip install django-crispy-forms`. After this we need to tell Django that this is an installed app so go to the django projects `settings.py`.

```python

INSTALLED_APPS = [
    'blog.apps.BlogConfig',
    'crispy_forms',
    'users.apps.UsersConfig',
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]

```

Now crispy forms defaults to bootstrap 2 but bs2 is outdated so we need to make it choose bootstrap 4 for that we need to add some stuff to `settings.py` at the end add the lines `CRISPY_TEMPLATE_PACK = 'bootstrap4'`. 

```html

{% extends "blog/base.html" %}
{% load crispy_forms_tags %}
{% block content %}

<div class = "content-section">
    <form method="POST">
        {% csrf_token %}
        <fieldset class="form-group">
            <legend class="border-bottom mb-4"> Join Today</legend>
            {{ form|crispy }}
        </fieldset>
        <div class = "form-group">
            <button class="btn btn-outline-info" type="submit">Sign Up</button>
        </div>
        <div class="border-top pt-3">
            <small class="text-muted">Already Have an Account?
                <a class = "ml-2" href="#">Sign In</a>
            </small>
        </div>
    </form>
    
</div>


{% endblock content%}
```
We add the tags `{% load crispy_forms_tags %}` and in the forms part use a filter like this. `{{ form|crispy }}` and we are done!


