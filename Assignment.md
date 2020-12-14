# Requirements
The following list provides the requirements that were targeted for the assignment.
* #1 Req: Generate and document installation steps
* #2 Req: Github version tracking
* #3 Req: application available in dockerhub
* #4 Req: Jenkins build status tracking

# Approach
* Created ansible scripts and installation instructions for setting up the devops tools on a fresh VM
  * Installation steps documented at [Installation Process](./Installation-Process)
* All documentation lives on this wiki for the repo
* Created a simple spring boot application that reports "hello world" when the url is queried
* Created Jenkins job to build the spring boot app, package it into a docker container, deploy it, then upload it to DockerHub