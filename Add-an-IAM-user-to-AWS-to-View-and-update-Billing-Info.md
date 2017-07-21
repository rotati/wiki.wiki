Here is the step by step process:

1. Go to the [AWS Account Page](https://console.aws.amazon.com/billing/home#/account) and click the 'Edit' link next to the *IAM User Access to Billing Information*, check the *Activate IAM Access* checkbox and click the 'Update' button.
1. Create following policy and call it 'ViewBilling'
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Action": [
                    "aws-portal:*Billing",
                    "aws-portal:*Usage",
                    "aws-portal:*PaymentMethods",
                    "aws-portal:*PaymentHistory"
                ],
                "Resource": "*"
            },
            {
                "Effect": "Deny",
                "Action": "aws-portal:*Account",
                "Resource": "*"
            }
        ]
    }
    ```
1. Create a new group called 'accounts' and attach the 'ViewBiling' policy to it.
1. Create a new user with the desired name and make them a member of the 'accounts' group