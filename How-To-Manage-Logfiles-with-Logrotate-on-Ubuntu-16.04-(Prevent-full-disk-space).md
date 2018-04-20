This is a very important configuration we need to setup once we launch a new Ubuntu instance to prevent full disk space.

The configuration is as simple as the following:

```
# Empty staging log
/var/www/project-name/shared/log/staging.log{
  daily
  missingok
  rotate 7
  compress
  delaycompress
  notifempty
  copytruncate
}
```

Copy this simple configuration and paste it at the bottom of `/etc/logrotate.conf`

Test it by running:

```
sudo logrotate /etc/logrotate.conf --debug
```

A brief explanation to the above configuration is that we set it to run the logrotate everyday and keep only 7 old (most recent) log files.

For further explanation, you can find the reference [here](https://www.digitalocean.com/community/tutorials/how-to-manage-logfiles-with-logrotate-on-ubuntu-16-04).