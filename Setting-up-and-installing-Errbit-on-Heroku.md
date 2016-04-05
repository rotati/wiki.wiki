Errbit is a tool for collecting and managing errors from other applications. It is [Airbrake API](https://airbrake.io/) compliant, so if you are already using Airbrake, you can just point the `airbrake gem` to your Errbit server.

In order to make Errbit deployedable on Heroku server, we have to follow the following step by step instruction :

### **_Step 1_: Fork and clone project from errbit**
***


This step is the easiest one, we just go to errbit github website then make a fork from that repository to any repositories of your (i.e Rotati/errbit) repository. After we have fork that repository we can make a clone from our own repository without affect the original repository one. We can clone the forked repository by using the following git command: 

    $ git clone git@github.com:rotati/errbit.git

As errbit use MongoDB as database storage, so we need to have locally installed MongoDB on our machine. [This link will guide you step by step on how to install MongoDB on Ubuntu 14.04 LTS](http://www.liquidweb.com/kb/how-to-install-mongodb-on-ubuntu-14-04/). After you have successfully installed MongoDB, then you can make bundle and rake some migration witch directly connect to MongoDB. 

    $ bundle install
    $ rake errbit:bootstrap
    $ rails server

if there is no errors occurred we are successfully run errbit project locally. When we run rake errbit:bootsrap or rake db:seed it will create and admin user with random password. We can see these login credential in console log. But we can make this username and password with the fix value by just simply change db/seed.rb file (Make username and password fix before deploy to heroku).

Change configuration from 

    # Create an initial Admin User
    admin_username = "errbit"
    admin_email = "errbit@#{Errbit::Config.host}"
    admin_pass  = SecureRandom.urlsafe_base64(12)[0, 12]

To

    # Create an initial Admin User
    admin_username = "errbit"
    admin_email = "errbit@rotati.com"
    admin_pass  = "whatever_password_you_want"

### **_Step 2_: Deploy to heroku**
***
Before you can deploy your rails project to heroku be make sure have create app on heroku. For this project we have create heroku app called rotati-errbit. If we go to heroku setting of your created app you will get the githup URL for this app. This URL will be use on .git/config file in order to allow you to push from your local directory to heroku/master repository. 

As errbit need MongoDB database backend so need to install labMongoDB addon onto Heroku. We can use heroku command to create addon one.

    $ heroku addons:create mongolab:sandbox -a rotati-errbit

Even this addon is a free version but make sure that the app you have created on heroku with an account that has payment information (i.e Visa or PayPal). Because it required your payment information. 

_FYI_: There is also an implement which fork from errbit/errbit repository that migrate from MongoDB to Postgresql database backend, but that repository seem to be very old. If you want to more detail please see this [Link](https://github.com/Undev/errbit/tree/pg-upstream)

Before you can make git command below:

    $ git add .
    $ git commit -m 'make it better'
    $ git push heroku master

You have to add some necessaries env variables on Heroku. They are listed as below:

    ERRBIT_HOST=errbit.rotati.com 
    SECRET_KEY_BASE= your_key_base
    ERRBIT_EMAIL_FROM='errbit@rotati.com'
    ERRBIT_EMAIL_AT_NOTICES='[1,10,100]'
    ERRBIT_PER_APP_EMAIL_AT_NOTICES=false
    ERRBIT_NOTIFY_AT_NOTICES='[0]'
    ERRBIT_PER_APP_NOTIFY_AT_NOTICES=false
    ERRBIT_LOG_LEVEL=info
    ERRBIT_LOG_LOCATION=STDOUT
    GITHUB_URL=https://github.com
    DEVISE_MODULES='[database_authenticatable,recoverable,rememberable,trackable,validatable,omniauthable]'

In order to enable SMTP mailer active in your errbit app you have to configure SMTP env variables on Heroku as below:

    EMAIL_DELIVERY_METHOD=smtp
    SMTP_SERVER=your_smtp_server_address
    SMTP_PORT=25 or 465 or 587
    SMTP_AUTHENTICATION=login
    SMTP_USERNAME=your_amazon_ses_username
    SMTP_PASSWORD=your_amazon_ses_password
    SMTP_DOMAIN=your_domain_name

Noted: We need to add a single line of code to config/initializers/acction_mailer.rb. We add an extra line of code enable_starttls_auto: true to allow authentication to connect smtp server.

Before:

    # Set SMTP settings if given.
        if Errbit::Config.email_delivery_method == :smtp
            ActionMailer::Base.delivery_method = :smtp
            ActionMailer::Base.smtp_settings = {
               address:        Errbit::Config.smtp_address,
               port:           Errbit::Config.smtp_port,
               authentication: Errbit::Config.smtp_authentication,
               user_name:      Errbit::Config.smtp_user_name,
               password:       Errbit::Config.smtp_password,
               domain:         Errbit::Config.smtp_domain,
            }
       end

After added:
    
    # Set SMTP settings if given.
        if Errbit::Config.email_delivery_method == :smtp
            ActionMailer::Base.delivery_method = :smtp
            ActionMailer::Base.smtp_settings = {
               address:        Errbit::Config.smtp_address,
               port:           Errbit::Config.smtp_port,
               authentication: Errbit::Config.smtp_authentication,
               user_name:      Errbit::Config.smtp_user_name,
               password:       Errbit::Config.smtp_password,
               domain:         Errbit::Config.smtp_domain,
               enable_starttls_auto: true
            }
       end


Now we are ready to use these three git commands:

    $ git add .
    $ git commit -m 'make it better'
    $ git push heroku master


Enjoy your errors catcher !
Cheers :dancer: 

Happy coding

