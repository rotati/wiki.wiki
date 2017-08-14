### Setup Nginx auto restart when EC2 instance reboot
* Ensure that all server restart will automatically restart all services running on that server
  1. Set executable permission with `sudo chmod +x /etc/init.d/nginx`
  2. Add script to default run levels by running `sudo update-rc.d -f nginx defaults`

***

Ref: [See this Reference](https://stackoverflow.com/a/18688853/5626972)