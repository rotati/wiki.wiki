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

_**Step 1. You need to add the airbrake gem to your Staging and Production group of your applications Gemfile like so:**_

    group :staging, :production do
        gem 'aribrake', '~>5.0'
    end

_**Step 2. Create an errbit.rb file under config/initializers with the following code:**_

    Airbrake.configure do |config|
        config.host = 'http://errbit.rotati.com'
        config.project_id = true
        config.project_key = ENV['AIRBRAKE_API_KEY']
    end

_**Step 3. Setting your environment variables on your server(s)**_    

1. You need to set the AIRBAKE_API_KEY environment variable in your project .env file. You can find this value from the app that you have created in Errbit. 

2. You need to set the RACK_ENV=staging | production variable directly on your staging or production server so that Errbit can notify you which environment the error occurred.

_**Step 4. Testing your applications Errbit setup**_  

To make sure that your configuration is working, you can use `rake airbrake:test` in console. If the errors is sent to you app on Errbit so everything is just working fine.

That all what you have to do!

Enjoy your errors catcher :dancers: 

Happy Coding :dancer: 