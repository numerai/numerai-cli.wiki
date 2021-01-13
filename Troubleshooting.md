Each heading here is an issue you could run into.

### Contents:
- [`numerai` command not in PATH](#numerai-command-not-in-PATH)
- [Docker not installed](#docker-not-installed)
- [Wrong AWS API key](#wrong-aws-api-key)
- [Drive not shared](#drive-not-shared)
- [Container Out-Of-Memory Issues](#container-out-of-memory-issues)
- [Billing Alerts](#billing-alerts)


## `numerai` command not in PATH
Error:
```
numerai: command not found
```

Solutions:
- osx/linux: Try and run `~/.local/bin/numerai`
- Windows: `%LOCALAPPDATA%\Programs\Python\Python37-32\Scripts\numerai.exe`
- Alternatively, exit then re-open your terminal/command prompt.



## Docker not installed
Error:
```
...
subprocess.CalledProcessError: Command 'docker run --rm -it -v /home/jason/tmp/.numerai:/opt/plan -w /opt/plan hashicorp/terraform:light init' returned non-zero exit status 127.
```

Solutions:
- If you're certain that docker is installed, make sure that your user can execute docker, ie. try to run `docker ps`.
    If that's the issue, then depending on your system, you can do the following:

- **Windows/OSX**
    - Make sure the Docker Desktop is running and finished booting up.
      It can take a few minutes to be completely ready.
      When clicking on the docker tray icon, it should say "Docker Desktop is Running".
    - If you're using Docker Toolbox on Windows, then make sure you've opened the "Docker Quickstart Terminal".

- **Linux**
    - Run `sudo usermod -aG docker $USER`
    - Then reboot or logout/login for this to take effect.



## Wrong AWS API key
Error:
```
...
Error: error validating provider credentials: error calling sts:GetCallerIdentity: InvalidClientTokenId: The security token included in the request is invalid.
    status code: 403, request id: 32500359-7d9e-11e9-b0ed-596aba1b72c5
...
subprocess.CalledProcessError: Command 'docker run -e "AWS_ACCESS_KEY_ID=..." -e "AWS_SECRET_ACCESS_KEY=..." --rm -it -v /home/jason/tmp/.numerai:/opt/plan -w /opt/plan hashicorp/terraform:light apply -auto-approve' returned non-zero exit status 1.
```

Solutions
- Run `numerai configure` to re-write your API Keys



## Drive not shared
Error:
```
docker: Error response from daemon: Drive has not been shared
```

Solutions
- You need to [share your drive](https://docs.docker.com/docker-for-windows/#shared-drives).



## Container Out-Of-Memory Issues
- In `.numerai/variables.tf`, check values for `fargate_cpu` and `fargate_memory` for the current defaults.
- You can update them in the terraform file, then run `numerai setup`.

    or

- Set them as arguments to the `setup` command: 
  ```
  numerai setup -c [CPUs * 1024] -m [GBs * 1024]
  ```

- **NOTES**
    - 30720 (30 GB) and is the maximum that Amazon can support. 
    - This will [raise your costs](http://fargate-pricing-calculator.site.s3-website-us-east-1.amazonaws.com/),
      but you only pay for the time it's running, rounded to the nearest minute.


## Billing Alerts
There's no automated way to setup billing alerts, so you'll need to 
[configure one manually](https://www.cloudberrylab.com/resources/blog/how-to-configure-billing-alerts-for-your-aws-account/).
We estimate costs to be less than $5 per month unless your compute takes more than 12 hours a week, 
but increasing the RAM/CPU will increase your costs.
