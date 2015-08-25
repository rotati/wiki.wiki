# Setting up new Ubuntu 14.04 server with Setting up new Ubuntu 14.04 server with Nginx, Passenger, Postgresql, RVM, Ruby, Rails

Everything in this document is assumed that you have already ssh into your ubuntu server, and you are currently on the remote server machine.

### Step 1: Creating a swap memory(Skip it if your server member larger than 2GB)

If your server memory(RAM) is less than 1MB, it is a good practise to create another swap memory in case your memory is full.

```
sudo apt-get -y update
sudo /bin/dd if=/dev/zero of=/var/swap.1 bs=1M count=2048
sudo /sbin/mkswap /var/swap.1
sudo /sbin/swapon /var/swap.1
```

then add this line of code in to your `/etc/fstab`:

```
/var/swap.1 swap swap defaults 0 0'
```

Rebooting your server

```
sudo reboot
```

### Step 2: Installing the following softwares

```
sudo apt-get -y install curl git-core python-software-properties htop git-core curl build-essential zlib1g-dev libssl-dev libreadline6-dev libcurl4-openssl-dev
```

The above command will install `git`, `curl`, `htop` and some other required softwares.

Installing Postfix if your app need to send out the email:

```
sudo apt-get -y install telnet postfix
```

Installing NodeJS for asset precompiling
```
sudo add-apt-repository ppa:chris-lea/node.js
```

### Step 3: Installing Postgresql

```
sudo add-apt-repository ppa:pitti/postgresql
sudo apt-get -y update
sudo apt-get -y install postgresql libpq-dev
```

It's a good practice to add password to the `postgres` user:

Login to database console with user `postgres`

```
sudo -u postgres psql
```

In the database console, type the following command:

```
\password 
```

Input your password, then type `\q` to exit the console.

We would suggest to create a database user rather using postgres user, usually the user you will be using in your rails app(skip this step if you don't need a new database user):

```
sudo -u postgres psql
```

In your database console, type the following command:

Note: replace the `any_user` to the username you want to created, and change the `secret` to any password to you want to use.

```
create user any_user with password 'secret';
ALTER USER any_user CREATEDB;
```

### Creating a new deployer user

```
sudo adduser deployer --ingroup admin
```

Enter password

Login to the `deployer` user:
```
sudo su deployer
````



### Installing RVM, Ruby, Rails, Passenger



