Auto Scaling is a feature in Amazon EC2 which helps you maintain application availability and allows you to scale your Amazon EC2 capacity up or down automatically according to conditions you define.

**This process assumes that:**

1. You got an IAM account and got enough privilege to manage EC2

2. You got one basic [EC2 instance setup](https://github.com/rotati/wiki/wiki/Setting-up-new-Ubuntu-14.04-server-with-Nginx,-Passenger,-Postgresql,-RVM,-Ruby,-Rails) and running

3. You already login and is currently on the EC2 Home page

### Step 1: Create AMI

1. From the left navigation menu under INSTANCES, select **Instances**

2. On the right panel, on the instance list, select the instance which you want to be automatically scale

3. Right click on the instance and choose **Image** -> **Create Image**



