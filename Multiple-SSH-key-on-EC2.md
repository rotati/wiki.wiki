# How to setup multiple ssh key on EC2


**Create config file if not exists**
> touch ~/.ssh/config && vi ~/.ssh/config

**Add text bellow to config file**
>    Host github.com-example<br>
>    HostName github.com<br>
>    User deployer<br>
>    IdentitiesOnly yes<br>
>    IdentityFile ~/.ssh/new_id_rsa

**How can i clone?**

_Note_

> git clone git@github.com-example:rotati/example.git