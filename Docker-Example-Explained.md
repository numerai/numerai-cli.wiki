
## Python
```
example-numerai
├── Dockerfile
├── predict.py
├── requirements.txt
└── train.py
```

- `Dockerfile`: Used during `numerai docker deploy` to build the docker image. It installs Python requirements, 
  copies all the files over, and runs predict.py by default 

- `train.py`: The code that gets run when running `numerai docker train`

- `requirements.txt`: Define python packages required to run the code.
  
- `predict.py`: Gets run by default in the cloud and when running `numerai docker run` locally.



## RLang
```
example-numerai
├── Dockerfile
├── install_packages.R
└── main.R
```

- `Dockerfile`: Used during `numerai docker deploy` to build the docker image. It installs Python requirements, 
  copies all the files over, and runs main.R by default 

- `install_packages.R`: Installs dependencies necessary for running the example.
  
- `main.R`: Ran by default in the cloud and when running `numerai docker run` locally.