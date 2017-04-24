# Install brakeman, rubocop, dotenv Gem

## Setup Rails Project.

```
rails new rails-project
cd simple-project && bundle install

```

After you have installed rails project, you can check it on browser to make sure it work.
Run: `rails s`
Open Browser with url: `localhost:3000`

## Step 1

__Add breakman, rubocop, dotenv to Gemfile__
```
echo "
gem 'dotenv', '~> 2.2'
group :development do
  gem 'brakeman', :require => false \n
  gem 'rubocop', '~> 0.48.1' \n
end  
" >> Gemfile
```

After that run: `bundle install`
__Note__ Please check [Rubygem](https://rubygems.org) for latest version.

## Step 2 => Configure Gem

### Brakeman
Brakeman is an open source static analysis tool which checks Ruby on Rails applications for security vulnerabilities.
To check brakeman run: `brakeman`
[Checkout Official manual](https://github.com/presidentbeef/brakeman)
[Github](https://github.com/presidentbeef/brakeman)

### Rubocop
RuboCop is a Ruby static code analyzer. Out of the box it will enforce many of the guidelines outlined in the community [Ruby Style Guide](Ruby Style Guide)

__Quickstart__
Just type rubocop in a Ruby project's folder and watch the magic happen.
```
cd rails-project
rubocop
```

__Configure Rubocop__
```
cd rails-project
touch .rubocop.yml
```
and add configure bellow to `.rubocop.yml`
```
AllCops:
  Exclude:
    - 'bin/**/*'
    - 'config/**/*'
    - 'vendor/**/*'
    - 'tmp/**/*'
    - 'public/**/*'
    - 'log/**/*'
    - 'db/**/*'
    - 'Guardfile'
  DisplayCopNames: true
  DisplayStyleGuide: true

LineLength:
  Enabled: false
Style/Documentation:
  Enabled: false
```

[Checkout Official manual](official manual)
[Github](https://github.com/bbatsov/rubocop)

### Dotenv
```
cd rails-project
touch .env
```
__.env__ content

```
DATABASE_NAME=my_database
```

__Note__ You can specify environments by add your environment after .env

`.env.development`
`.env.test`

## Step 3
__Please run command below before push or commit your code__

```
brakeman
rubocop
```


## Step 4 

# Done