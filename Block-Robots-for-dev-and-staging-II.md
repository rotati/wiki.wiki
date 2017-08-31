# Block Robots for dev and staging II
In order to hide staging website from Search Engine while we are currently developing it. We don't want any user to see besides our customer and developers during testing product before officially launch it.

For rails project:
# Step 1
in config/routes.rb

        get '/robots.txt' => RobotsTxt
# Step 2 
in app/helpers create robots_txt.rb

    class RobotsTxt
        def self.call(env)
            # start building a new response
            response = Rack::Response.new
        
            # set content type to plain txt file
            response['Content-Type'] = 'text/plain'
            # cache the response for one year, so that further requests won't hit
            # the application
            response['Cache-Control'] = 'public, max-age=31557600' # cache for 1 year
        
            # if we're not in production env, set the content to disallow all robots
            unless Rails.env.production?
          # disallow access to the whole site (/) for all agents (*)
          response.write "User-agent: *\nDisallow: /"
        else
          response.write "User-agent: *\nDisallow:\n"
        end
    
        response.finish
      end
    end

Reference: https://blog.ragnarson.com/2013/11/15/hide-your-staging-environment-from-google.html
* There is error when we put robots_txt.rb in lib, so we changed it to helper.