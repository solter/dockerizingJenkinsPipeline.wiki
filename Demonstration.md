# DockerHub images
* [Jenkins dockerhub repo](https://hub.docker.com/repository/docker/pmsolfest/jenkins-pmsolfest)
  * This image is used to create the Jenkins container
  * See the ansible script [jenkins-install.yml](https://github.com/solter/dockerizingJenkinsPipeline/blob/main/infrastructure/ansible/jenkins-install.yml) for how this gets installed
* [Application dockerhub repo](https://hub.docker.com/repository/docker/pmsolfest/project1.1-application)
  * This image is updated and pushed to dockerhub as part of the package phase of the Jenkins job
    * See the package step in the [Jenkinsfile](https://github.com/solter/dockerizingJenkinsPipeline/blob/main/Jenkinsfile), and the [install.yml](https://github.com/solter/dockerizingJenkinsPipeline/blob/main/application/install.yml) ansible script that actually builds, uploads and installs the image

# Commit tracking
The complete history of this repository can be seen at https://github.com/solter/dockerizingJenkinsPipeline/commits/

# Build pipeline demo
The build pipeline is defined in the [Jenkinsfile](https://github.com/solter/dockerizingJenkinsPipeline/blob/main/Jenkinsfile). Here is a screenshot of the build pipeline after it has succeeded:
TODO


