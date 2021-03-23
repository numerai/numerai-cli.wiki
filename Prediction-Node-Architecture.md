A Prediction Node represents a cloud-based model that is encapsulated such that Numerai can trigger it for predictions; it is designed to be scalable, resource efficient, and easy to configure and debug. This section details what each file does in the Numerai Examples and the important components of a Prediction Node. For detailed architecture breakdowns of our supported Cloud providers go to their individual Wiki pages:
- [Amazon Web Services](https://github.com/numerai/numerai-cli/wiki/Amazon-Web-Services#architecture)


## Numerai Examples
The examples show how to structure one Prediction Node. You can review the layout of an example after running `numerai copy-example` to copy the files to your computer.

### Python
```
numerai-python3
├── Dockerfile
├── .dockerignore
├── predict.py
├── requirements.txt
└── train.py
```

- `Dockerfile`: Used during `numerai node deploy` to build a Docker image that's used to run your code in the cloud. It copies all files in its directory, installs Python requirements for requirements.txt, and runs `python predict.py` by default.

- `.dockerignore`: This file uses regex to match files that should not be included in the Docker image.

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

- `Dockerfile`: Used during `numerai node deploy` to build a Docker image that's used to run your code in the cloud. It copies all files in its directory, installs Rlang requirements from install_packages.R, and runs main.R by default.

- `.dockerignore`: This file uses regex to match files that should not be included in the Docker image.

- `install_packages.R`: Installs dependencies necessary for running the example.
  
- `main.R`: Ran by default locally and in the cloud and when running `numerai test` without the `--command|-c` option.



## Prediction Node Overview
Prediction Nodes use a few important components like a `Dockerfile`, a `Trigger`, a `Container`, and a `Compute Cluster`, all of which can be created when [following the quickstart in the main README](https://github.com/numerai/numerai-cli#quickstart).

### The Dockerfile
The most important component of deploying a Prediction Node is the `Dockerfile`, which is a program for building `Docker images`. An `image` is a package of your code with all of its dependencies; this image is instantiated as a `Container` in the cloud and can run a command when it starts up. The most typical case of a Dockerfile is demonstrated in the [Numerai Examples](#the-layouts-of-numerai-examples), if you're not sure how to use a Dockerfile, first copy an example with `numerai copy-example`, then read the documentation in the example Dockerfile to find out how to customize which files are included and ran by default.

Dockerfiles are very flexible, each Dockerfile can reference the same code base, it’s own code base, or multiple code bases depending on how you write it; as long as it copies the correct files and runs the correct command, you can structure it however you'd like. If you want to learn more about how to customize this file [checkout the Dockerfile reference](https://docs.docker.com/engine/reference/builder/).

### Cloud Components
- `Trigger`: A small function that schedules a "task" to run the container for your Prediction Node on your `Compute Cluster`.
- `Container`: An instance of the Docker image that was created by the `Dockerfile`. The "task" that was scheduled by the `Trigger` handles pulling the image and running it as a "container" on your `Compute Cluster`.
- `Compute Cluster`: A handler that accepts scheduled "tasks" and spins up and down computers to run "containers".

The CLI has two primary commands that use [Terraform](https://www.terraform.io/) to initialize and provision cloud resources to create these components:
- `numerai setup`: configures Numerai and Cloud Provider keys, copies necessary Terraform code to your computer, and initializes the state of your cloud resources.
- `numerai node create`: this will query your Numerai models and store a Prediction Node configuration locally for it, then provision cloud resources with the cloud provider you specify, and finally register the webhook used to trigger your model. It also comes with the `--example` (or just `-e`) option that will copy one of the provided Numerai Examples, which is equipped with everything you need to start a Prediction Node.


