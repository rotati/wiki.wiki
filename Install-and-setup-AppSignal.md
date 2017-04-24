# Install and setup AppSignal

AppSignal is made for teams that want to build high quality applications. It offers amazing insights into errors and performance issues, plus host monitoring and an easy to use custom metrics platform.

## Create AppSignal Account

Goto [Appsignal](https://appsignal.com) and sign up
After you have successfully sign up, goto [Account](https://appsignal.com/accounts)

And Click add app

![Image Add App](https://lh5.googleusercontent.com/4A4pPe_ok0_yIGovmYrB75Gi3J8FS9M9_hzG0wSJ8D1X44aSBwAC4vb5YPsLSEpcMmPKPyXvqk6I7hg=w2560-h1352-rw)

And Then follow Instruction as image.

![Image](https://lh4.googleusercontent.com/HaxGWWS_BO9Zwl2-OLJRUP5AH93ma-LrkJu0dCQ9KXtWSOueJvhAnVAMWATYXiIfbzaTxHZzmalQsVg=w2560-h1352-rw)

__Add gem to Gemfile__
```
echo "gem 'appsignal'" >> Gemfile
bundle install
bundle exec appsignal install <your assignal key>
```
Checkout Image Below:
![Image](https://lh4.googleusercontent.com/Dzn1GVNQjaE19rtm5IZ52OUrx4wAxE1oFDNoxUwrdNldtG2spQSclpL4cs29CiiT-JLMPMzUocOrRaA=w2560-h1352-rw)

# Done