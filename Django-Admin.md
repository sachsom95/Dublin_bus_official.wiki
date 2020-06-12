<h3> Admin Page </h3>

***

Admin page is a feature that is already implemented into Django to access the admin page use the link `/admin`.
This will open up the login page in order for us to login we need to first set up the Django database. First, we need to do a database migration which will add a bunch of default tables.
```python

     python manage.py makemigrations

```
If we didn't have any db setup already we won't see any changes, `makemigrations` detect changes and prepares Django to make the database. In order to apply the migrations we run

```python
     python manage.py migrate
```

This will create a new db with all tables. Now we make a superuser using the command
```
     python manage.py createsuperuser
```
Now it will ask for username, password, and email for the superuser.

More Updates comming soon.....

