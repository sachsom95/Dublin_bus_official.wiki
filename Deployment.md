Deployment is tough for me not going to lie so this page will not be the definitive guide to deployment but rather a documentation of all stuff I tried doing to get Django working the first step is trying to get it deployed in Ucd server.

### Ucd Linux Server
Step 1: <br>
First step I tried to do was to update all the packages and security patches using the command

```
apt-get update && apt-get upgrade

```
I did not have the privilege for it so might use sudo and see if it will work but that will be only in later stage. Next I change the host name by using the command 

```
hostnamectl set-hostname dublin-bus
```
To change the hostname to dublin-bus. If we type 'hostname' now it should display 'dublin-bus'.

Step 2:<br>
Set host name
Next we got /etc/ and edit the host file. The backup file is like this:

```
127.0.0.1	localhost
127.0.1.1	mastervm-c-ryan.ucd.ie	mastervm-c-ryan

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

The edited file is like this

```
127.0.0.1	localhost
127.0.1.1	mastervm-c-ryan.ucd.ie	mastervm-c-ryan
137.43.49.25	dublin-bus
# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```
To edit is to add our server IP name then host-name so we add 137.43.49.25  dublin-bus. If the edit requires root address add sudo vim filename.

Step 3:<br>
Usually, we should create a new user who doesn't have admin privileges but since we are using UCD server we are already are user will less privilage. To create new user type

```
adduser user_name
```
and follow the prompts.
then to allow new user to use sudo we use
```
adduser user_name sudo
```
Now logout and login as a new user using ssh

Step 4: <br>
SSH login via key authentication
We need to do key-based authentication as it is faster and safer as it cannot be brute-forced and much more convenient.Also good for running remote scripts.
Go to home folder and make a directory called '.ssh'

```
mkdir -p ~/.ssh

```

Now if we do 'ls -la' we see that .ssh folder is made in home directory.

Now open up your local terminal in your local machine and type the following commands
```
ssh-keygen -b 4096
```
4096 makes the stuff more secure now it will ask location to save i'll leave it in default location and then it will ask for a pass phrase we can use anything but I decided to leave it blank and it will generate all the stuff. 

and we see this

```
Your identification has been saved in /Users/sachinsoman/.ssh/id_rsa. ---> the private ket
Your public key has been saved in /Users/sachinsoman/.ssh/id_rsa.pub. ---> public key
```

So we need to put our public key in the server so that we can login to the server without a password. Now we need to send the public key to the server we can do this using 'scp' command

so it will be

```
scp ~/.ssh/id_rsa.pub student@137.43.49.25:~/.ssh/authorized_keys
```
so scp our local host location of public key then our server username@ip_address:location where we store it. This will upload the document to given location. After that we need to set the permissions. We need to give owner of the directory read,write and execute permission while  file will have read, write permissions. so we execute

```
700 ~/.ssh
600 ~/.ssh/*
```
where hundreth place stands for owner, tens place stands for group and ones place stands for everyone else (700)
Now we can login without any password.
