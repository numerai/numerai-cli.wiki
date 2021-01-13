`numerai setup` uses [Terraform](https://www.terraform.io/) to setup your AWS environment.
There are a lot of resources it creates, but the most important are:

- **[Lambda](https://console.aws.amazon.com/lambda/home#/functions)**:
  Schedules your compute job when you call your Webhook URL.
  

- **[ECR (Elastic Container Repository)](https://console.aws.amazon.com/ecr/repositories)**:
  Used for storing docker images. This is where `numerai docker deploy` will push your image to.
  

- **[ECS (Elastic Container Service)](https://console.aws.amazon.com/ecs/home?region=us-east-1#/clusters)**:
  This is where your containers will actually run and where you'll want to look if your containers don't seem to be scheduled/running.

![Architecture Diagram](https://github.com/numerai/numerai-cli/blob/master/docs/compute_architecture.png)