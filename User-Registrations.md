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

Now go open our apps views.py we will create a view for our registration page but before that, if we are to make our own page for forms it will be really difficult and even in flask when we were using the WTF forms it was a lot of work but Django has an implimentation of the forms in form of classes and we can use it. For us right now we are trying to make a registration page where users can come in and register and Django already has user registration form class implemented. These classes will be converted to HTML its similar to the ORM where we make a database class and Django makes the necessary SQL statements.


