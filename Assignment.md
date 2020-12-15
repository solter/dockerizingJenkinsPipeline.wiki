# Requirements
The specific requirements as laid out in the assignment were tracked as issues.
For a quick overview of the requirements and how they were each addressed see the [issues with requirements label](https://github.com/solter/dockerizingJenkinsPipeline/issues?q=label%3Arequirement+) (each requirement was opened with the line from the assignment, and a comment has been added that states where to find the demo material proving it was met).

# Approach
* Created ansible scripts and installation instructions for setting up the devops tools on a fresh VM
  * Installation steps documented at [Installation Process](./Installation-Process)
* All documentation lives on this wiki for the repo
* Created a simple spring boot application that reports "hello world" when the url is queried
* Created Jenkins job to build the spring boot app, package it into a docker container, deploy it, then upload it to DockerHub