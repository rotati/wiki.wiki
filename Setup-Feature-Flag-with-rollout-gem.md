## Installing redis on your local machine or on the server

please refer the redis websit for more info: https://redis.io/topics/quickstart

## Include the gem in your Gemfile

the gems will update gradually, please goto https://rubygems.org/ and use the latest update 

```ruby
gem 'rollout', '~> 2.4', '>= 2.4.3'
gem 'redis-rails', '~> 5.0', '>= 5.0.2'
gem 'redis-namespace', '~> 1.5', '>= 1.5.3'
```
## How it works

Initialize a rollout object. create a file in `config/initializers/rollout_setup.rb` assign it to a global var with the namespace.

```ruby
$name_space = Redis::Namespace.new(Rails.env, redis: $redis)
$rollout = Rollout.new($name_space)
$rollout.activate_group(:condo_development, :admin)
$rollout.define_group(:admin) do |user|
  user.admin? && user.first_name.downcase == 'darren'
end
```
