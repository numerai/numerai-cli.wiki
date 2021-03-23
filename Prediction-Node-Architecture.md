This architecture is meant to be scalable, resource efficient, and easy to configure and debug.
For detailed architecture breakdowns of our supported Cloud providers go to their individual Wiki pages:
- [Amazon Web Services](https://github.com/numerai/numerai-cli/wiki/Amazon-Web-Services#architecture)


## Prediction Node Overview
The most important component of deploying a Prediction Node is the `Dockerfile`, which describes steps to package and run the code for that Node; the most typical case of using Dockerfiles is demonstrated in the [Numerai Examples](#the-layouts-of-numerai-examples). Since Dockerfiles are very flexible, each Dockerfile can reference the same code base, it’s own code base, or multiple code bases determined by an input; as long as it copies the correct files and runs the correct command, you can structure it however you'd like. You can use the documentation from the example Dockerfile to help you get started. If you want to know how to customize this file, learn about [Docker](https://docs.docker.com/get-started/overview/) and check out their [Dockerfile reference](https://docs.docker.com/engine/reference/builder/).

Prediction Nodes in the cloud have the following components:
- Trigger: this is a lightweight javascript function that schedules a task to run your Prediction Node on your Compute Cluster.
- Prediction Node: This is actually 2 things - a Docker image of your code packaged by the Dockerfile for this node and a task definition of that pulls and runs the docker image on your Compute Cluster. This task is what is scheduled by the Trigger.
- Compute Cluster: this is a handler that accepts scheduled tasks and spins up and down computers to run the tasks.

The CLI has two primary commands that use [Terraform](https://www.terraform.io/) to initialize and provision cloud resources to create these components:
- `numerai setup`: configures Numerai and Cloud Provider keys, copies necessary Terraform code to your computer, and initializes the state of your cloud resources.
- `numerai node create`: this will query your Numerai models and store a Prediction Node configuration locally for it, then provision cloud resources with the cloud provider you specify, and finally register the webhook used to trigger your model. It also comes with a `--example|-e` option that will copy one of the provided Numerai Examples, which is equipped with everything you need to start a Prediction Node.


## The Layouts of Numerai Examples
The examples show how to structure one Prediction Node. You can review the layout of an example by running `numerai copy-example`.

### Python
```
numerai-python3
├── Dockerfile
├── predict.py
├── requirements.txt
└── train.py
```

- `Dockerfile`: Used during `numerai node deploy` to build the docker image. It copies all files in its directory, installs Python requirements for requirements.txt, and runs `python predict.py` by default.

- `train.py`: This is an extra entry point specifically for training, it's used when running `numerai node test --local --command "python train.py"`

- `requirements.txt`: Defines python packages required to run the code.
  
- `predict.py`: Gets run by default locally and in the cloud when running `numerai test` without the `--command|-c` option.



### RLang
```
numerai-rlang
├── Dockerfile
├── install_packages.R
└── main.R
```

- `Dockerfile`: Used during `numerai node deploy` to build the docker image. It copies all files in its directory, installs Rlang requirements from install_packages.R, and runs main.R by default.

- `install_packages.R`: Installs dependencies necessary for running the example.
  
- `main.R`: Ran by default locally and in the cloud and when running `numerai test` without the `--command|-c` option.


