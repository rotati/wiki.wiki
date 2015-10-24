# How to manually scale EC2 or RDS instances in AWS

When doing manual scaling like this, it's recommended to do at a low traffic time of the site and to put the site into a maintenance mode before hand. The website may need to be offline for about 10 minutes using this approach. 

## Manually scaling EC2

1. Log into the AWS Console
2. Select the EC2 instance that you want to modify
3. Create an AMI image for that instance (note that this will reboot the server).
4. Select the new AMI image and from the 'actions' menu select launch
5. Run through the wizard to configure the new instance. In particular, of course, select the new instance type that you require! Additionally, ensure that you select the same security group and key-pair before launching.
6. Review the parameters and launch the server.
7. SSH into the server using the new public IP of that server and check that all the expected services are running (passenger etc). Check also that its possible to connect to the database running on RDS. If it is not possible, then its likely the security group for the RDS database needs the new application servers private IP to be included.
8. Test the site via the browser using the new public IP.
9. Update the DNS records of the site to use the new public IP.
10. Terminate the old server once the DNS has properly proagated
11. Remove the old private IP from the RDS security group.

