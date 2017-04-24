# Block Robots for dev and staging

Assume we already generate rails project.

## Step 1
Create robots controller
```
touch app/controllers/robots_controller.rb
```

Add Content below to robots controller

```
class RobotsController < ApplicationController
  def index
    robots = File.read(Rails.root + "config/robots/#{Rails.env}.txt")

    render text: robots, layout: false, content_type: 'text/plain'
  end
end

```

## Step 2
Create sample robots content base on environments

```
mkdir config/robots
touch config/robots/development.txt
touch config/robots/production.txt
touch config/robots/staging.txt
```

Edit robots content:
__Make sure you on root of project folder__

Run Command bellow:

```
echo "User-Agent: * \n
Disallow: /" >> config/robots/development.txt
```

```
echo "User-Agent: * \n
Disallow: " >> config/robots/production.txt
```

```
echo "User-Agent: * \n
Disallow: /" >> config/robots/staging.txt
```

## Step 3
__Modify Routes__
Add code below to your route.rb

```
get '/robots.txt' => 'robots#index'
```

## Step 4
Open Browser with url: `http://localhost:3000/robots.txt` and see.

# Done