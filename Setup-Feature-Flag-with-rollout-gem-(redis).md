## Installing redis on your local machine or on the server

please refer the redis websit for more info: https://redis.io/topics/quickstart

or just run `brew install redis` for Mac users
and for ubuntu users
``` 
   brew install redis //for Mac users
   sudo add-apt-repository ppa:chris-lea/redis-server
   sudo apt-get update
   sudo apt-get install redis-server
```
To start the redis server, run `redis-server` in your terminal

## Include the gem in your Gemfile

the gems will update gradually, please goto https://rubygems.org/ and use the latest update 

```ruby
gem 'rollout', '~> 2.4', '>= 2.4.3'
gem 'redis-rails', '~> 5.0', '>= 5.0.2'
gem 'redis-namespace', '~> 1.5', '>= 1.5.3'
```
## How it works

 1. Initialize a rollout object. In `app/controllers/application_controller.rb` we created a method called `rollout_setup`.

```ruby
before_action :set_company
before_action :rollout_setup

private
 def rollout_setup
    // initialize instances
    @name_space ||= Redis::Namespace.new(Rails.env, redis: $redis)
    @rollout ||= Rollout.new(@name_space)

    // randomize for percentage rollout
    @options ||= @rollout.instance_variable_get("@options")
    @options[:randomize_percentage] = true
    
    // define groups of users 
    @rollout.define_group(:percentage_user)

    // defined specific users
    @rollout.define_group(:admin) do |user|
      user.admin? && user.email[/.+@rotati\.com/]
    end

    // activate the group `:feature, :group`
    @rollout.activate_group(:development, :admin)
    @rollout.activate_group(:percentage_rollout, :percentage_user)
    // telling which group we want to have a percentage rollout
    @rollout.activate_percentage :percentage_rollout, 50
  end
```

 2. create a rollout helper method for our views 
    in `app/helpers/admin` called `rollout_helper.rb` so that we reuse it later
```ruby
  module Admin
    module RolloutHelper
      def rollout?(name)
        @rollout.active? name, current_user
      end
    end
  end
```
in the view passing the feature name that we create above
```ruby
  .col-xs-12
  - if rollout? :percentage_rollout
    %h2
      Hello
      =current_user.first_name.downcase.titleize
```
---
References:
* https://github.com/fetlife/rollout
* https://github.com/resque/redis-namespace
* https://redis.io/topics/quickstart