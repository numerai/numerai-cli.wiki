Amazon Web Services (AWS) is a cloud provider we use to deploy your Prediction Nodes. In this section, we've documented how to Sign up for AWS and create an IAM user for the numerai-cli.

## AWS Sign Up

Firstly, follow these steps to set up an AWS account with billing enabled.
You will not be able to run your model without billing enabled (don't worry it should only cost around $5 per month).

1.  Create an [Amazon Web Services (AWS) Account](https://portal.aws.amazon.com/billing/signup)
2.  Make sure you are signed in to the [AWS Console](console.aws.amazon.com)
3.  Set up [AWS Billing](https://console.aws.amazon.com/billing/home?#/paymentmethods)


## AWS API Keys

After you have an AWS account w/ Billing and create an administrative IAM user

1.  Make sure you are signed in to the [AWS Console](console.aws.amazon.com)
2.  Create a [new IAM Policy](https://console.aws.amazon.com/iam/home?region=us-east-1#/policies$new?step=edit):
    1. Select the "JSON" tab and overwrite the existing values with the following policy document:
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Action": [
                    "s3:List*",
                    "ec2:*",
                    "iam:*",
                    "logs:*",
                    "ecr:*",
                    "ecs:*",
                    "lambda:*",
                    "apigateway:*"
                ],
                "Resource": "*"
            }
        ]
    }
    ```
    2. Click "Next" at the bottom until you reach "Review Policy"
    3. Name your policy (e.g. "compute-setup-policy") and remember this name, then hit "Create Policy"

3.  Create a [new IAM user](https://console.aws.amazon.com/iam/home?region=us-east-1#/users$new):
    1.  Give the user a name (like "numerai-compute") and select "Programmatic access"
    2.  For permissions, click "Attach existing policies directly"
    3.  Search for the Policy you just created and check the box next to it
    4.  Continue through remaining pages and click "Create User"
    5.  Record the "Access key ID" and "Secret access key" from the final step.