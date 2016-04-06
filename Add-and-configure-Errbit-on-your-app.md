Go to your app on Errbit with this URL [http://errbit.rotati.com](http://errbit.rotati.com) and login with your errbit account, then you can create a new app on Errbit errors catcher. After the app was successfully created you will see something as below: 

## No errors have been caught yet, make sure you setup your app

    # Require the airbrake gem in your App.
    # ---------------------------------------------
    #
    # Ruby - In your Gemfile
    # gem 'airbrake', '~> 5.0'
    #
    # Then add the following to config/initializers/errbit.rb
    # -------------------------------------------------------
    Airbrake.configure do |config|
        config.host = 'http://errbit.rotati.com'
        config.project_id = true
        config.project_key = '36a187d3f1f603779cbff9489c3f99d8'
    end

There are two steps that you have to follow:

_**Step 1. You need to add airbrake gem to your Gemfile**_

    `gem 'airbrake','~>5.0'`

_Note_: You need to specify `airbrake gem` in group of staging and production in Gemfile file as below:

    group :staging, :production do
        gem 'aribrake', '~>5.0'
    end

_**Step 2. Create an errbit.rb file under config/initializers**_

We can do it by just simply copy and paste the above Airbrake configure to errbit.rb file as below:

    Airbrake.configure do |config|
        config.host = 'http://errbit.rotati.com'
        config.project_id = true
        config.project_key = '36a187d3f1f603779cbff9489c3f99d8'
    end
    
The `config.prject_key` is unique to every app that your have created on Errbit. So, your app's key would be different from the above key. 

In order to hide the app's key we need to change `config.project_key` value by using ENV as below:
    
    Airbrake.configure do |config|
        config.host = 'http://errbit.rotati.com'
        config.project_id = true
        config.project_key = ENV['AIRBRAKE_API_KEY']
    end

Be aware that you need to  add AIRBRAKE_API_KEY=whatever_your_config.project_key (i.e in this configuration key is `36a187d3f1f603779cbff9489c3f99d8`) in ENV file of your staging or production server.

_Note_: Airbrake has no ability to detect staging or production errors unless you need to add an extra ENV variable called RACK_ENV=staging or production.

To make sure that your configuration is working, you can use `rake airbrake:test` in console. If the errors is sent to you app on Errbit so everything is just working fine.

That all what you have to do !

Enjoy your errors catcher :dancers: 

Happy Coding :dancer: 