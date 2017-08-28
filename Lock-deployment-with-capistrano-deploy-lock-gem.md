# Capistrano Deploy Lock 1.0.4

Deploy lock feature for Capistrano 3.4.x

Lock deploy when deployment is running or custom lock to prevent further deployment for Capistrano 3.

## Installation

Add this line to your application's Gemfile:

    gem 'capistrano-deploy-lock', '~> 1.0'
    gem 'capistrano'

And then execute:

    $ bundle install

Or install it yourself as:

    $ gem install capistrano-deploy-lock

## Usage

Require in `Capfile` to use the default task:

```ruby
require 'capistrano/deploy-lock'
```

Deploy with default configuration:

Just run normal capistrano command, deploy lock will work automatically. 
    
    $ cap production deploy
    
You will get the following tasks

```ruby
cap production deploy:with_lock         # Deploy with custom lock
cap production deploy:lock              # Lock manually (without deploy)
cap production deploy:unlock            # Unlock manually
cap production deploy:unlock:force      # Unlock forcefully
```
    
Configurable options (copy into deploy.rb), shown here with examples:

## Configuration
in the `config/deploy.rb`
```ruby
set :deploy_block_host, -> { primary(:app) }
set :deploy_to, "/var/www/#{fetch(:application)}"
set :shared_path, "#{fetch(:deploy_to)}/shared"

current_branch = `git rev-parse --abbrev-ref HEAD`.chomp

set :deploy_block_message, -> { "Feature branch #{current_branch} is currently in Production and has locked further feature branch deployments.\nPlease either contact the #{local_user} the owner of that branch or deploy stable branch." }
set :deploy_block_file, -> { File.join(fetch(:shared_path), 'deploy-block') }

# Deploy lock expiry (in second)
# Default 15 minutes
set :default_lock_expiry, (15 * 60)
```
---
References: https://github.com/maruf-freelancer/capistrano-deploy-lock

you may also want to look at this: https://github.com/ndbroadbent/capistrano_deploy_lock