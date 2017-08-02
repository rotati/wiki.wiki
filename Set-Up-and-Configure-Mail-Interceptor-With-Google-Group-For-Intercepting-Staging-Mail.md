# About

Mail Interceptor intercepts and forwards email to a forwarding address in a non-production environment. It also allows to not intercept certain emails so that testing of emails is easier in development/staging environment.

# Installation on Mail Interceptor

Gems [Documentation reference](https://github.com/bigbinary/mail_interceptor)

```ruby
    # There is no need to include this gem for production or for test environment
    gem 'mail_interceptor', 'current stable version', group: [:staging]
```


```ruby
    # config/initializers/mail_interceptor.rb
    options = { forward_emails_to: ENV['GOOGLE_GROUPS_FORWARD_EMAIL'] }
    if Rails.env.staging?
      interceptor = MailInterceptor::Interceptor.new(options)
      ActionMailer::Base.register_interceptor(interceptor)
    end
```

# Open Connection To An SMTP Server Before Sending Messages

Ruby [Documentation reference](http://ruby-doc.org/stdlib-2.0.0/libdoc/net/smtp/rdoc/Net/SMTP.html)

```ruby
   # config/initializers/smtp.rb

   require 'net/smtp'

   module Net
     class SMTP
       def tls?
         true
       end
     end
   end

```

## Notice

Please, let me know if you have any concerned. Thank