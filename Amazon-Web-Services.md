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
                "Sid": "VisualEditor0",
                "Effect": "Allow",
                "Action": [
                    "apigateway:*",
                    "logs:*",
                    "s3:List*",
                    "ecs:*",
                    "lambda:*",
                    "ecr:*",
                    "ec2:*",
                    "iam:GetRole",
                    "iam:GetPolicyVersion",
                    "iam:GetPolicy",
                    "iam:DeletePolicy",
                    "iam:CreateRole",
                    "iam:DeleteRole",
                    "iam:AttachRolePolicy",
                    "iam:CreatePolicy",
                    "iam:ListInstanceProfilesForRole",
                    "iam:PassRole",
                    "iam:ListPolicyVersions",
                    "iam:ListAttachedRolePolicies",
                    "iam:ListRolePolicies",
                    "iam:DetachRolePolicy"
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


## Architecture

- **[Lambda](https://console.aws.amazon.com/lambda/home#/functions)**:
  Schedules your compute job when you call your Webhook URL.
  

- **[ECR (Elastic Container Repository)](https://console.aws.amazon.com/ecr/repositories)**:
  Used for storing docker images. This is where `numerai docker deploy` will push your image to.
  

- **[ECS (Elastic Container Service)](https://console.aws.amazon.com/ecs/home?region=us-east-1#/clusters)**:
  This is where your containers will actually run and where you'll want to look if your containers don't seem to be scheduled/running.


Special Thanks:
- [hellno](https://github.com/hellno) for finding the least permissions IAM Policy 