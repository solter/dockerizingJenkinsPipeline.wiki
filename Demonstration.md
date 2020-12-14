# DockerHub images
* [Jenkins dockerhub repo](https://hub.docker.com/repository/docker/pmsolfest/jenkins-pmsolfest)
  * This image is used to create the Jenkins container
  * See the ansible script [jenkins-install.yml](https://github.com/solter/dockerizingJenkinsPipeline/blob/main/infrastructure/ansible/jenkins-install.yml) for how this gets installed
* [Application repo](https://hub.docker.com/repository/docker/pmsolfest/project1.1-application)
  * This image is updated and pushed to dockerhub as part of the upload phase of the Jenkins job
  * See the build step in [TODO]() line XX


