To make your site serves HTTPs, you just simply need to allow Inbound security group of your instance to allow HTTPs and modify the listen port number to 443, and add a few ssl certificate lines to your nginx configuration as example below.

### Step 1 : Allow Inbound security group to allow HTTPs

In your instance, go to Security Group, click Inbound tab, click Edit, click Add Rule, and then Select HTTPs.

### Step 2 : Config your nginx

Assume that you have already purchased the certificate and place it here.
    
`/var/www/oscar-web/certificate.crt`

`/var/www/oscar-web/certificate.key`

Put your certificate private key in "certificate.key". But put both your SSL certificates and Intermediate CA certificates together in "certificate.crt". Intermediate CA certificates should be placed closely under SSL certificates.

NOTE: oscar-web is a sample project directory. Feel free to change it to which fits your case.

    client_max_body_size 30M;

    server {
        listen      80 default_server;
        server_name _;
        return 301 https://$host$request_uri;
    }

    server {
       listen  443;
       server_name _;

       ssl   on;
       ssl_certificate     /var/www/oscar-web/certificate.crt;
       ssl_certificate_key /var/www/oscar-web/certificate.key;

       root /var/www/oscar-web/current/public;

       location / {
         passenger_enabled on;
         rails_env production;
       }

       location ~ \.(eot|ttf|woff|woff2)$ {
         add_header Access-Control-Allow-Origin *;
       }

       location ^~ /assets/ {
         gzip_static on;
         expires max;
         add_header Cache-Control public;
       }

       # Drop requests to non-rails requests
       location ~ \.(aspx|php|jsp|cgi|asp) {
         return 410;
       }
    }

### Step 3 : Restart NGINX

`sudo service nginx restart`

You might have a different command to restart NGINX based on how you set it up.

You will be prompted to type your admin password. Enter the password, and if the server is restarted successfully, you can navigate to your website and it will now serve as HTTPs. Don't forget to visit your website by using Firefox because Firefox uses a better security tool to check your certificates than other browsers.

**Note:** You should put all stuff of your certificates in your `certificate.crt` including CERTIFICATE REQUEST and Intermediate CA.