# DJANGO
<p>This will be the Django wiki where we will post our notes and tutorials for everyone to follow</p>

<h3> Installation of Django</h3>
<p> First make a separate conda environment or if you already have the Dublin bikes environment from SE course use that.Since everyone uses Mac and already have conda use the command. 

`source activate your_env_name`

Now in terminal go to your folder where the project will be cloned and use the command `conda install Django` after which proceed to install Django. To see if Django was installed properly check the version by typing in `python -m django --version`. you can see that the version will be _3.0.3_ congratulations Django is installed.


<h3> Starting a new Django Project</h3>
Before we start a new project we can view all the subcommands that are available to use in Django by typing the command <code>django-admin</code> with this we will be able to see all the Django commands with one of them being <code>startproject</code> to create a Django project so we should type in <code>django-admin startproject project_name</code> this will create a full Django project with directories in the working directory like this: <br><img width="100%" alt="Screenshot 2020-06-06 at 13 59 16" src="https://user-images.githubusercontent.com/55349036/83944791-1ee3d180-a7fe-11ea-8982-b87a27d0397d.png">

Now we can start working on the project
 


<h3> The Directories </h3>

Now that Django has created all the file structure for us lets look at them the first file is
1. manage.py - This file is used to run all the commands which are executed via the terminal **DO NOT MAKE ANY CHANGES TO THIS FILE**

2. __init__.py - Normal python file which tells Python that this directory is a package we in flask have to make our own __init__ file

3. settings.py - Has all the settings for our web app which we can tweak, it also has a secret key which will provide us with some security features when we go into production we must hide it other settings include one for DB. Each section has a link to the documentation

4. urls.py - setup for mapping of URLs for different users.

5. wsgi.py - Django sets up a default wsgi server for us to use.**DO NOT MODIFY THIS**

<h3> Run WSGI server Hello,World! </h3>

In your terminal run command <code>python manage.py runserver</code> to run our Skeleton app, you will see the port in which Django has been launched usually it will be port :8000
so open localhost:port_number in browser to see our Django app.
If you go to link <code> localhost:port_number/admin </code> you will see an admin page we won't be able to type in the credentials yet. If you remember there was a file called `urls.py` if we go there we see the following code 
```
    urlpatterns = [
    path('admin/', admin.site.urls),
    ]
```

This means if we go to the link called `admin/` run the logic contained in `admin.site.urls` this is how we do route logic in Django similar to @routes in flask

<h3> Projects </h3>

In Django, we have set up the basic website something that is confusing is that in this application itself we can have multiple apps which are its own things. So we can have a blog site an online store etc so a single project can have multiple apps this can be a good thing as we can use this to separate out features and we can add them to multiple projects example if we really like our blog app we can use it in multiple apps.
```
                                          python manage.py startapp app_name
```
Is the command to create an app. After executing the command we will see a new folder structure like this:![](<img width="300" alt="Screenshot 2020-06-06 at 21 15 53" src="https://user-images.githubusercontent.com/55349036/83953765-f3cba300-a83a-11ea-9dd6-33732ac7b587.png">)
