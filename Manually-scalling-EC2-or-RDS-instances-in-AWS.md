# How to manually scale EC2 or RDS instances in AWS

When doing manual scaling like this, it's recommended to do at a low traffic time of the site and to put the site into a maintenance mode before hand (to avoid downtime monitoring alerts and disappointing users!). The website may need to be offline for about 2 or 3 minutes using this approach. 

## Manually scaling an EC2 instance

2. Select the EC2 instance that you want to modify and 'stop' the instance
3. Under the 'actions' menu select 'instance settings' and 'change instance type'
4. Select the new desired type
5. Start the instance and test that it is working via the production URL and monitoring tools
6. Note that it maybe necessary to make internal server config changes to fully utilize the new server (for example increasing the number of rails instances passenger spins up)

## Manually scaling a RDS instance

2. Select the RDS instance that you want to modify
3. Under 'instance actions' menu select modify
4. Select the new desired 'db instance class' and at the bottom of the form check 'apply immediately'
5. Click 'continue' and then 'modify db instance'
6. Wait for a minute or two and its done!
