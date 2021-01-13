## Contents
- [AWS API Keys](#aws-api-keys)
- [Numerai API Keys](#numerai-api-keys)
- [Python](#python)
- [Docker](#docker)

## AWS API Keys

You need to signup for AWS and create an administrative IAM user

1.  Sign up for an AWS account: https://portal.aws.amazon.com/billing/signup
2.  Create a [new IAM Policy](https://console.aws.amazon.com/iam/home?region=us-east-1#/policies$new?step=edit):
    1. Select the "JSON" tab and overwrite the existing values with the following policy document:
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Action": [
                    "s3:ListBucket",
                    "ec2:CreateVpc",
                    "ec2:CreateRoute",
                    "ec2:CreateSubnet",
                    "ec2:CreateRouteTable",
                    "ec2:ModifyVpcAttribute",
                    "ec2:CreateSecurityGroup",
                    "ec2:AssociateRouteTable",
                    "ec2:CreateInternetGateway",
                    "ec2:AttachInternetGateway",
                    "ec2:DescribeAvailabilityZones",
                    "ec2:AuthorizeSecurityGroupEgress",
                    "ec2:AuthorizeSecurityGroupIngress",
                    "iam:CreateRole",
                    "iam:CreatePolicy",
                    "iam:AttachRolePolicy",
                    "logs:CreateLogGroup",
                    "ecr:PutImage",
                    "ecr:CreateRepository",
                    "ecs:CreateCluster",
                    "ecs:RegisterTaskDefinition",
                    "lambda:Update*",
                    "lambda:AddPermission",
                    "lambda:CreateFunction",
                    "lambda:PublishLayerVersion",
                    "apigateway:*"
                ],
                "Resource": "*"
            }
        ]
    }
    ```
    2. Click "Review Policy" at the bottom
    3. Name your policy (e.g. "compute-setup-policy") and remember this name, then hit "Create Policy"

3.  Create a [new IAM user](https://console.aws.amazon.com/iam/home?region=us-east-1#/users$new):
    1.  Give the user a name (like "numerai-compute") and select "Programmatic access"
    2.  For permissions, click "Attach existing policies directly"
    3.  Search for the Policy you just created and check the box next to it
    4.  Continue through remaining pages and click "Create User"
    5.  Record the "Access key ID" and "Secret access key" from the final step.

## Numerai API Keys

1.  You will need to create an API key by going to https://numer.ai/account and clicking "Add" under the "Your API keys" section.
2.  Select the following permissions for the key: "Upload submissions", "Make stakes", "View historical submission info", "View user info"
3.  Your secret key will pop up in the bottom left of the page. Copy this somewhere safe.
4.  You public ID will be listed when you click "View" under "Your API keys". Copy this somewhere safe as well.

## Python
You can download [Python3 directly](https://www.python.org/downloads/) or install it from your system's package manager.
[conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/) is also a good option.

## Docker

### MacOS and Windows

Just install Docker Desktop to get it running:

https://www.docker.com/products/docker-desktop

You should also increase the RAM allocated to the VM by opening the Docker Desktop GUI then:
    1. Click Gear in top right corner
    2. Select Resources > Advanced in left sidebar
    3. Use slider to allocate more memory (leave a few gigs for your OS and background applications,
        otherwise your computer might crash)

For PCs, you may need to [activate virtualization in your BIOS](https://superuser.com/questions/1382472/how-do-i-find-and-enable-the-virtualization-setting-on-windows-10)

##### Docker Toolbox

If your machine is older and/or doesn't have Hyper-V enabled, then you will have to install docker toolbox: https://github.com/docker/toolbox/releases

After it's installed, open the "Docker QuickStart Terminal" and run the following to increase its RAM:

```
docker-machine rm default
docker-machine create -d virtualbox --virtualbox-cpu-count=2 --virtualbox-memory=4096 --virtualbox-disk-size=50000 default
```

Also note, your code must live somewhere under your User directory (ie. C:\Users\USER_NAME\ANY_FOLDER). This is a restriction of docker toolbox not sharing paths correctly otherwise.

### Linux

Check here for instructions for your distro:
https://docs.docker.com/engine/install/