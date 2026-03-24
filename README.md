# Configuration of a Server Environment with CI/CD

Documentation of a university project focused on preparing a containerized server environment with GitLab, Jenkins, Nginx, and a simple CI/CD pipeline for a C++ application.

## About the project

This project presents the configuration of a development and deployment environment based on **Ubuntu 24.04.02 LTS**, **Docker**, **GitLab**, **Jenkins**, and **Nginx**.  
The goal was to create a working CI/CD flow in which code stored in GitLab could trigger a Jenkins pipeline, be built and tested automatically, and then be deployed to a simple website.

The original document contained screenshots from the implementation process. They have been preserved here to document the completed steps. Sensitive data such as passwords and access credentials were intentionally omitted from this Markdown version.

>[!NOTE]
> To test the server picture yourself you need to have [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and download [ubuntu_server_antmac.ova](/ci-cd-server-environment/ubuntu_server_antmac.ova) from this repository.



## Features

- containerized server environment based on Docker and Docker Compose
- reverse proxy configuration with Nginx
- GitLab self-hosted repository service
- Jenkins integration with GitLab using webhooks and API tokens
- automated CI/CD pipeline for a C++ application
- unit testing with Google Test
- deployment of the compiled application to a simple download page

## Table of contents

- [Configuration of a Server Environment with CI/CD](#configuration-of-a-server-environment-with-cicd)
  - [About the project](#about-the-project)
  - [Features](#features)
  - [Table of contents](#table-of-contents)
  - [Environment](#environment)
  - [Technologies](#technologies)
  - [Initial virtual machine setup](#initial-virtual-machine-setup)
  - [Installation of Docker and Docker Compose](#installation-of-docker-and-docker-compose)
  - [Configuration of Docker and Nginx](#configuration-of-docker-and-nginx)
    - [Jenkins and GitLab initialization](#jenkins-and-gitlab-initialization)
  - [Integration of Jenkins with GitLab](#integration-of-jenkins-with-gitlab)
  - [Changing the domain from `example.com` to `mycompany.com`](#changing-the-domain-from-examplecom-to-mycompanycom)
  - [Configuration of the CI/CD process](#configuration-of-the-cicd-process)
    - [Simple deployment website](#simple-deployment-website)
  - [Result and conclusion](#result-and-conclusion)

## Environment

- **Operating system:** Ubuntu 24.04.02 LTS
- **vCPU / RAM / Disk:** 4 / 9232 MB / 60 GB

## Technologies

- Ubuntu Server / Ubuntu Desktop
- Docker
- Docker Compose
- Nginx
- GitLab
- Jenkins
- MySQL
- Git
- C++
- Google Test
- HTML
- reverse proxy
- webhooks
- CI/CD pipeline

## Initial virtual machine setup

After starting the virtual machine for the first time, the system was updated and the graphical environment was installed.

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install ubuntu-desktop
```

After installing the graphical interface, the machine was restarted and the work continued in graphical mode.

Password: ``` zaq1@WSX ```

![System environment view](images/image2.png)
![Virtual machine confirmation screen](images/image3.png)
![Environment summary](images/image4.png)
![Server environment details](images/image5.png)
![Initial terminal session](images/image6.png)
![Graphical environment after restart](images/image7.png)

## Installation of Docker and Docker Compose

The next step was to install Docker and Docker Compose on Ubuntu so the environment could be based on containers.

![Docker installation output](images/image8.png)
![Additional Docker package installation](images/image9.png)
![Docker Compose installation output](images/image10.png)

## Configuration of Docker and Nginx

After Docker was installed, a `compose.yml` file was prepared to define the services and network used by the environment.

The configuration included multiple containers, including:

- GitLab
- Jenkins
- Nginx
- MySQL

All services communicate through a shared Docker network, and volumes are used to preserve data even after containers are stopped.

![compose.yml creation](images/image11.png)
![compose.yml content](images/image12.png)

Next, the `nginx.conf` file was created. It acts as a reverse proxy for Jenkins and GitLab, forwarding traffic to the appropriate containers.

In this configuration:

- Jenkins listens behind Nginx and is proxied to its container port
- GitLab is proxied through a separate server block
- proxy headers preserve client IP and protocol information
- a default server block returns `404` for unmatched requests

![nginx.conf configuration](images/image13.png)

To make the configured domains resolvable inside the local environment, entries were added to `/etc/hosts`.

Then the services were started with:

```bash
sudo docker-compose up -d
```

![Hosts file mapping](images/image14.png)
![Starting containers with Docker Compose](images/image15.png)

### Jenkins and GitLab initialization

After launching the containers, the initial administrative passwords had to be obtained from the containers.

For Jenkins:

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

For GitLab:

```bash
sudo docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
```

The original document contained the resulting passwords and later manually changed credentials. Those values were removed here.

![Reading the Jenkins password](images/image16.png)
![Jenkins unlock screen](images/image17.png)
![Jenkins plugin installation](images/image18.png)
![GitLab initial password retrieval](images/image20.png)

After the initial setup, a new GitLab project named **Projekt NP** was created with repository initialization enabled.

![GitLab login and initial setup](images/image19.png)
![GitLab password update view](images/image21.png)
![Creating a new GitLab project](images/image22.png)
![GitLab project created](images/image23.png)

In GitLab settings, access to the local network for webhooks and integrations was enabled so GitLab could communicate with Jenkins inside the environment.

## Integration of Jenkins with GitLab

To connect both services, the GitLab plugin was installed in Jenkins.

![Jenkins plugin manager](images/image24.png)
![GitLab plugin installation in Jenkins](images/image25.png)

A personal access token was then created in GitLab. It was configured with the required scopes for Jenkins integration, including API access and repository-related permissions.

![Creating a GitLab personal access token](images/image26.png)
![Generated GitLab access token](images/image27.png)

In Jenkins global settings, a GitLab connection was configured using the GitLab server URL and the API token. The connection was then tested successfully.

![Jenkins GitLab connection settings](images/image28.png)
![Testing the Jenkins-GitLab connection](images/image29.png)

A Jenkins pipeline was created and configured to trigger when changes are pushed to GitLab. The relevant GitLab-triggered events were enabled in the Jenkins job configuration.

Additionally, an API token was generated in Jenkins for the communication flow between Jenkins and GitLab.

![Pipeline trigger configuration](images/image30.png)
![Jenkins API token configuration](images/image31.png)

Finally, a webhook was configured in GitLab so that GitLab could notify Jenkins about repository events such as pushes.

![GitLab webhook configuration](images/image32.png)

## Changing the domain from `example.com` to `mycompany.com`

After the initial environment was working, the domains were changed from the `example.com` convention to the `mycompany.com` convention.

First, the relevant URLs in Jenkins were updated so they pointed to the new domain names.

![Jenkins URL update](images/image33.png)

In the GitLab Docker Compose configuration, `external_url` was changed to:

```txt
http://gitlab.mycompany.com
```

![Updated GitLab external_url](images/image34.png)

In `nginx.conf`, the domain names in the `server_name` directives were updated:

- `jenkins.example.com` → `jenkins.mycompany.com`
- `gitlab.example.com` → `gitlab.mycompany.com`

![Updated Nginx server_name values](images/image35.png)

The `/etc/hosts` file was then updated so the new domains resolved correctly inside the environment.

![Updated hosts file with new domains](images/image36.png)

## Configuration of the CI/CD process

The previously created Jenkins pipeline was then extended to read the pipeline definition directly from the GitLab repository through SCM.

![Repository configuration in Jenkins pipeline](images/image37.png)
![Pipeline script from SCM](images/image38.png)

Because the project uses C++ and unit tests, the Jenkins image needed additional tools. A custom `Dockerfile` was created based on `jenkins/jenkins:lts`, with tools such as:

- `git`
- `g++`
- `build-essential`
- `cmake`
- `libgtest-dev`

![Dockerfile for Jenkins image](images/image39.png)

The Docker Compose configuration was updated so Jenkins was built from that Dockerfile instead of using only a predefined image.

![compose.yml updated with build](images/image40.png)

Then the repository was populated with:

- a simple C++ calculator program
- unit tests using Google Test
- a `Jenkinsfile`

![Repository files in GitLab](images/image41.png)
![Calculator source code](images/image42.png)
![Unit tests](images/image43.png)

The calculator application was intentionally simple and used only to demonstrate the CI/CD flow.

![Calculator program preview](images/image44.png)

The tests verified the correctness of basic calculator operations such as:

- addition
- subtraction
- multiplication
- division
- division-by-zero exception handling

The `Jenkinsfile` defined the pipeline stages:

1. **Checkout** – clone the repository from GitLab
2. **Build** – compile the source code
3. **Test** – run unit tests
4. **Deploy** – copy the built application to the target directory, for example `/var/www/html`

![Jenkinsfile content](images/image45.png)
![Updated compose configuration for deployment](images/image46.png)

### Simple deployment website

To make the latest version of the application available, a simple website was created.  
An `html` directory and an `index.html` file were prepared, containing a button for downloading the application.

Nginx was configured so the website could serve the deployed artifact correctly.

![Download page source](images/image47.png)
![Shared html volume configuration](images/image48.png)
![Working download page](images/image49.png)

## Result and conclusion

The environment was successfully configured as a working example of a CI/CD setup based on Docker, Jenkins, GitLab, and Nginx.  
The project demonstrates the full flow from repository hosting, through webhook-based automation and pipeline execution, to the publication of the final build artifact on a simple web page.

During the work, some communication issues between GitLab and Jenkins appeared, but the final environment worked correctly and confirmed the intended integration between the services.
