_**Step 1. Register the application with the Rotati Errbit service**_

Go to your app on Errbit with this URL [http://errbit.rotati.com](http://errbit.rotati.com) and login with your Errbit account, then you can create a new app on Errbit errors catcher. After the app was successfully created make a note of the API Key that will appear at top of your apps Errbit page (just below your app name). You will need this later for setting your server environment variables.

_**Step 2. You need to add the airbrake gem to your Staging and Production group of your applications Gemfile like so:**_

    group :staging, :production do
        gem 'aribrake', '~>5.0'
    end

_**Step 3. Create an errbit.rb file under config/initializers with the following code:**_

    if Rails.env.staging? || Rails.env.production?
        Airbrake.configure do |config|
            config.host = 'http://errbit.rotati.com'
            config.project_id = true
            config.project_key = ENV['AIRBRAKE_API_KEY']
            config.environment = ENV['RACK_ENV']
        end
        #ignore error catcher for 404 page not found
        Airbrake.add_filter do |notice|
            if notice[:errors].any? { |error| error[:type] == 'ActiveRecord::RecordNotFound' || error[:type] =='ActionController::RoutingError' }
                notice.ignore!
            end
        end
    end

_**Step 4. Setting your environment variables on your server(s)**_    

1. You need to set the AIRBAKE_API_KEY environment variable in your project .env file. You can find this value from the app that you have created in Errbit (see Step 1). You will also need to add this environment variable manually to your server(s).

2. You need to set the RACK_ENV=staging | production variable directly on your staging or production server so that Errbit can notify you which environment the error occurred.

_**Step 5. Testing your applications Errbit setup**_  

To make sure that your configuration is working, you can use `rake airbrake:test` in console. If the errors is sent to you app on Errbit so everything is just working fine.

That all what you have to do!

Enjoy your wonderful Errbit error catcher :dancers: 

Happy Coding :dancer: 