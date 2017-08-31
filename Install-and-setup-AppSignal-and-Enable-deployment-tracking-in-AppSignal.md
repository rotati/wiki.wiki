AppSignal is made for teams that want to build high quality applications. It offers amazing insights into errors and performance issues, plus host monitoring and an easy to use custom metrics platform.

## Create AppSignal Account

Goto [Appsignal](https://appsignal.com) and sign up
After you have successfully sign up, goto [Account](https://appsignal.com/accounts)

And Click add app

![Image Add App](https://docs.appsignal.com/images/screenshots/dashboard.png?1500885718)

Choose __Appsignal for Ruby__.

![Image](https://docs.appsignal.com/images/screenshots/language_chooser.png?1500885718)

After choosing Ruby you will see instructions on how to install AppSignal in your app.
Follow the instruction below

![Image](https://docs.appsignal.com/images/screenshots/add_ruby_app.png?1500885718)

## Enable deployment tracking in AppSignal
This example app demonstrates how to integrate the [appsignal][appsignal-gem]
gem with [Capistrano][capistrano] while using [dotenv][dotenv] to load
environment variables from `.env` files.

 - Edit the `Capfile` to require dotenv and AppSignal to load it
properly.
 >Note: for capistrano '~> 3.8.2' you must load dotenv file 
```ruby
require "dotenv"
Dotenv.load
require 'appsignal/capistrano'
```

 - create `config/appsignal.yml` paste the code below
```ruby
default: &defaults
  # Your push api key, it is possible to set this dynamically using ERB:
  # push_api_key: "<%= ENV['APPSIGNAL_PUSH_API_KEY'] %>"
  push_api_key: <%= ENV['APPSIGNAL_PUSH_API_KEY'] %>

  # Your app's name
  name: <%= ENV['APPSIGNAL_APP_NAME'] %>

  # Actions that should not be monitored by AppSignal
  # ignore_actions:
  #   - ApplicationController#isup
  ignore_errors:
    - ActiveRecord::RecordNotFound

  # See http://docs.appsignal.com/gem-settings/configuration.html for
  # all configuration options.

# Configuration per environment, leave out an environment or set active
# to false to not push metrics for that environment.
development:
  <<: *defaults
  active: false

production:
  <<: *defaults
  active: true

staging:
  <<: *defaults
  active: true
```


# Done
---
Ref: https://github.com/appsignal/appsignal-examples/tree/capistrano%2Bdotenv