# Automate deployment with Capistrano 3, Rails 4, Ruby 2.2.0, Passenger, Nginx

Assume that you already have a Rails app, called `test_app`, and [follow our server setup](https://github.com/rotati/wiki/wiki/Setting-up-new-Ubuntu-14.04-server-with-Nginx,-Passenger,-Postgresql,-RVM,-Ruby,-Rails). This document is aiming to deploy to **Staging** environment, but it should be fine to apply with **Production** environment.

Add these lines to your application's Gemfile:

```
group :development do
  gem 'capistrano-rails', '~> 1.1.1'
  gem 'capistrano-passenger'
  gem 'capistrano-rvm'
end
```

The `capistrano-rails` gem will install `capistrano` and `capistrano-bundle`. And will be responsible for `bundle install`, `rake db:migrate`, and `rake assets:precompile` for us. 

The `capistrano-passenger` gem will be responsible for restarting the rails app itself after everything is deployed.

The `capistrano-rvm` gem will be responsible for setting up your ruby version, and telling which path of your ruby, and where other command should be run.

In your terminal window, run the following command:

```
bundle install
bundle exec cap install
```

This creates the following files:

```
├── Capfile
├── config
│   ├── deploy
│   │   ├── production.rb
│   │   └── staging.rb
│   └── deploy.rb
└── lib
    └── capistrano
            └── tasks
```

In the `Capfile` file, add these lines of code:

```
require 'capistrano/rvm'
require 'capistrano/passenger'
require 'capistrano/rails'
```

In the `config/deploy/staging.rb`, add these lines of code:

```
set :stage, :staging
server 'test_app.rotati.com', user: 'deployer', roles: %w{app web db}
```

The `set :stage, :staging` tells **capistrano** that we are running the deployment on **staging** environment.

The `server 'unkapt.rotati.com', user: 'unkapt', roles: %w{app web db}` tells **capistrano** that we are using a user **deployer** to **ssh** to **test_app.rotati.com** server.

You could replace **test_app.rotati.com** with your server public IP if you don't have any domain or subdomain yet.


In the `config/deploy.rb` file,  add these lines of code:

```
lock '3.4.0'

set :application, 'test_app'
set :repo_url, "git@github.com:rotati/#{fetch(:application)}.git"

ask :branch, `git rev-parse --abbrev-ref HEAD`.chomp

set :deploy_to, "/var/www/#{fetch(:application)}"

set :linked_dirs, fetch(:linked_dirs, []).push('log', 'tmp/pids', 'tmp/cache', 'tmp/sockets')
set :linked_files, fetch(:linked_files, []).push('.env')

set :scm, :git

set :pty, true

set :keep_releases, 5

namespace :deploy do

  task :cleanup_assets do
    on roles :all do
      execute "cd #{release_path}/ && ~/.rvm/bin/rvm default do bundle exec rake assets:clobber RAILS_ENV=#{fetch(:stage)}"
    end
  end

  before :updated, :cleanup_assets
end

```