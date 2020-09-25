Now that UCD VM is out of service I am attempting to bring the app to Heroku. For Heroku first, we need to install `postgres`.
Go to [posgress website](https://postgresapp.com) and download the application and install it. Next, install Heroku CLI we can use brew for that

```sh
$ brew tap heroku/brew && brew install heroku
``` 
Now type `heroku` in CLI and if installed properly will show all the available commands. Now type `heroku login` to login to Heroku account via the CLI. 
After this, we need to create a `requirements.txt` which will be used by Heroku to know that we are using a python application. Before that install `Gunicorn`