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
The build pipeline is defined in the [Jenkinsfile](https://github.com/solter/dockerizingJenkinsPipeline/blob/main/Jenkinsfile). 

Here are screenshots of the build pipeline after it has succeeded:
![BlueOcean view](https://github.com/solter/dockerizingJenkinsPipeline/wiki/img/jenkins_blueocean_success.png)
![Classic view](https://github.com/solter/dockerizingJenkinsPipeline/wiki/img/jenkins_classic_success.png)

and here is the complete log showing all the steps that were executed
```jenkins.log
Branch indexing
Connecting to https://api.github.com using pmsolfest/****** (GitHub Access Token)
Obtained Jenkinsfile from ce730800db8c3324216e0fa394ee3e3765627f67
Running in Durability level: MAX_SURVIVABILITY
[Pipeline] Start of Pipeline
[Pipeline] withCredentials
Masking supported pattern matches of $DOCKERHUB_CREDS or $DOCKERHUB_CREDS_USR or $DOCKERHUB_CREDS_PSW
[Pipeline] {
[Pipeline] stage
[Pipeline] { (Build)
[Pipeline] node
Running on Jenkins in /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main
[Pipeline] {
[Pipeline] checkout
The recommended git tool is: NONE
using credential github
 > git rev-parse --is-inside-work-tree # timeout=10
Fetching changes from the remote Git repository
 > git config remote.origin.url https://github.com/solter/dockerizingJenkinsPipeline.git # timeout=10
Cleaning workspace
 > git rev-parse --verify HEAD # timeout=10
Resetting working tree
 > git reset --hard # timeout=10
 > git clean -fdx # timeout=10
Fetching without tags
Fetching upstream changes from https://github.com/solter/dockerizingJenkinsPipeline.git
 > git --version # timeout=10
 > git --version # 'git version 2.20.1'
using GIT_ASKPASS to set credentials GitHub Access Token
 > git fetch --no-tags --force --progress -- https://github.com/solter/dockerizingJenkinsPipeline.git +refs/heads/main:refs/remotes/origin/main # timeout=10
Checking out Revision ce730800db8c3324216e0fa394ee3e3765627f67 (main)
 > git config core.sparsecheckout # timeout=10
 > git checkout -f ce730800db8c3324216e0fa394ee3e3765627f67 # timeout=10
 > git branch -a -v --no-abbrev # timeout=10
 > git branch -D main # timeout=10
 > git checkout -b main ce730800db8c3324216e0fa394ee3e3765627f67 # timeout=10
Commit message: "now logs into dockerhub with creds"
 > git rev-list --no-walk e6169ddd58844f61750902284a73ce2e4e0352d1 # timeout=10
Cleaning workspace
 > git rev-parse --verify HEAD # timeout=10
Resetting working tree
 > git reset --hard # timeout=10
 > git clean -fdx # timeout=10
[Pipeline] withEnv
[Pipeline] {
[Pipeline] isUnix
[Pipeline] sh
+ docker inspect -f . maven:3-alpine
.
[Pipeline] withDockerContainer
Jenkins seems to be running inside container af79393aea7e6b578bf58087b7e0a92aa9166b438185b964b834fc82d21a7f8e
but /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main could not be found among []
but /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main@tmp could not be found among []
$ docker run -t -d -u 1000:1000 -v /var/jenkins_home:/var/local -w /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main -v /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main:/var/jenkins_home/workspace/dockerizingJenkinsPipeline_main:rw,z -v /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main@tmp:/var/jenkins_home/workspace/dockerizingJenkinsPipeline_main@tmp:rw,z -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** maven:3-alpine cat
$ docker top 90d838ac62134f6d53c28781160ace0d56a95689221ce22b6ed51cb46cc40544 -eo pid,comm
[Pipeline] {
[Pipeline] sh
+ cd application
+ umask 0002
+ mvn -Dmaven.repo.local=/var/local/.m2 -B -e compile
[INFO] Error stacktraces are turned on.
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] Building rest-service slp1.1-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:3.1.0:resources (default-resources) @ application ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] Copying 1 resource
[INFO] Copying 0 resource
[INFO] 
[INFO] --- maven-compiler-plugin:3.8.1:compile (default-compile) @ application ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main/application/target/classes
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 3.177 s
[INFO] Finished at: 2020-12-15T02:45:19Z
[INFO] Final Memory: 22M/54M
[INFO] ------------------------------------------------------------------------
[Pipeline] }
$ docker stop --time=1 90d838ac62134f6d53c28781160ace0d56a95689221ce22b6ed51cb46cc40544
$ docker rm -f 90d838ac62134f6d53c28781160ace0d56a95689221ce22b6ed51cb46cc40544
[Pipeline] // withDockerContainer
[Pipeline] }
[Pipeline] // withEnv
[Pipeline] }
[Pipeline] // node
[Pipeline] }
[Pipeline] // stage
[Pipeline] stage
[Pipeline] { (Unit Test)
[Pipeline] node
Running on Jenkins in /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main
[Pipeline] {
[Pipeline] checkout
The recommended git tool is: NONE
using credential github
 > git rev-parse --is-inside-work-tree # timeout=10
Fetching changes from the remote Git repository
 > git config remote.origin.url https://github.com/solter/dockerizingJenkinsPipeline.git # timeout=10
Cleaning workspace
 > git rev-parse --verify HEAD # timeout=10
Resetting working tree
 > git reset --hard # timeout=10
 > git clean -fdx # timeout=10
Fetching without tags
Fetching upstream changes from https://github.com/solter/dockerizingJenkinsPipeline.git
 > git --version # timeout=10
 > git --version # 'git version 2.20.1'
using GIT_ASKPASS to set credentials GitHub Access Token
 > git fetch --no-tags --force --progress -- https://github.com/solter/dockerizingJenkinsPipeline.git +refs/heads/main:refs/remotes/origin/main # timeout=10
Checking out Revision ce730800db8c3324216e0fa394ee3e3765627f67 (main)
 > git config core.sparsecheckout # timeout=10
 > git checkout -f ce730800db8c3324216e0fa394ee3e3765627f67 # timeout=10
 > git branch -a -v --no-abbrev # timeout=10
 > git branch -D main # timeout=10
 > git checkout -b main ce730800db8c3324216e0fa394ee3e3765627f67 # timeout=10
Commit message: "now logs into dockerhub with creds"
Cleaning workspace
 > git rev-parse --verify HEAD # timeout=10
Resetting working tree
 > git reset --hard # timeout=10
 > git clean -fdx # timeout=10
[Pipeline] withEnv
[Pipeline] {
[Pipeline] isUnix
[Pipeline] sh
+ docker inspect -f . maven:3-alpine
.
[Pipeline] withDockerContainer
Jenkins seems to be running inside container af79393aea7e6b578bf58087b7e0a92aa9166b438185b964b834fc82d21a7f8e
but /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main could not be found among []
but /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main@tmp could not be found among []
$ docker run -t -d -u 1000:1000 -v /var/jenkins_home:/var/local -w /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main -v /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main:/var/jenkins_home/workspace/dockerizingJenkinsPipeline_main:rw,z -v /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main@tmp:/var/jenkins_home/workspace/dockerizingJenkinsPipeline_main@tmp:rw,z -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** -e ******** maven:3-alpine cat
$ docker top d1a613f30eb8241032efeded36cc2d0ef1842444c8151c9e2def431451d7729b -eo pid,comm
[Pipeline] {
[Pipeline] sh
+ cd application
+ umask 0002
+ mvn -Dmaven.repo.local=/var/local/.m2 -B install
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] Building rest-service slp1.1-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:3.1.0:resources (default-resources) @ application ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] Copying 1 resource
[INFO] Copying 0 resource
[INFO] 
[INFO] --- maven-compiler-plugin:3.8.1:compile (default-compile) @ application ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main/application/target/classes
[INFO] 
[INFO] --- maven-resources-plugin:3.1.0:testResources (default-testResources) @ application ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main/application/src/test/resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.8.1:testCompile (default-testCompile) @ application ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main/application/target/test-classes
[INFO] 
[INFO] --- maven-surefire-plugin:2.22.2:test (default-test) @ application ---
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.solfest.ApplicationTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.036 s - in com.solfest.ApplicationTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- maven-jar-plugin:3.2.0:jar (default-jar) @ application ---
[INFO] Building jar: /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main/application/target/application-slp1.1-SNAPSHOT.jar
[INFO] 
[INFO] --- spring-boot-maven-plugin:2.3.2.RELEASE:repackage (repackage) @ application ---
[INFO] Replacing main artifact with repackaged archive
[INFO] 
[INFO] --- maven-install-plugin:2.5.2:install (default-install) @ application ---
[INFO] Installing /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main/application/target/application-slp1.1-SNAPSHOT.jar to /var/local/.m2/com/solfest/application/slp1.1-SNAPSHOT/application-slp1.1-SNAPSHOT.jar
[INFO] Installing /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main/application/pom.xml to /var/local/.m2/com/solfest/application/slp1.1-SNAPSHOT/application-slp1.1-SNAPSHOT.pom
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 6.984 s
[INFO] Finished at: 2020-12-15T02:45:31Z
[INFO] Final Memory: 26M/110M
[INFO] ------------------------------------------------------------------------
[Pipeline] stash
Stashed 1 file(s)
[Pipeline] stash
Stashed 1 file(s)
[Pipeline] }
$ docker stop --time=1 d1a613f30eb8241032efeded36cc2d0ef1842444c8151c9e2def431451d7729b
$ docker rm -f d1a613f30eb8241032efeded36cc2d0ef1842444c8151c9e2def431451d7729b
[Pipeline] // withDockerContainer
[Pipeline] }
[Pipeline] // withEnv
[Pipeline] }
[Pipeline] // node
[Pipeline] }
[Pipeline] // stage
[Pipeline] stage
[Pipeline] { (Dockerize)
[Pipeline] node
Running on Jenkins in /var/jenkins_home/workspace/dockerizingJenkinsPipeline_main
[Pipeline] {
[Pipeline] checkout
The recommended git tool is: NONE
using credential github
 > git rev-parse --is-inside-work-tree # timeout=10
Fetching changes from the remote Git repository
 > git config remote.origin.url https://github.com/solter/dockerizingJenkinsPipeline.git # timeout=10
Cleaning workspace
 > git rev-parse --verify HEAD # timeout=10
Resetting working tree
 > git reset --hard # timeout=10
 > git clean -fdx # timeout=10
Fetching without tags
Fetching upstream changes from https://github.com/solter/dockerizingJenkinsPipeline.git
 > git --version # timeout=10
 > git --version # 'git version 2.20.1'
using GIT_ASKPASS to set credentials GitHub Access Token
 > git fetch --no-tags --force --progress -- https://github.com/solter/dockerizingJenkinsPipeline.git +refs/heads/main:refs/remotes/origin/main # timeout=10
Checking out Revision ce730800db8c3324216e0fa394ee3e3765627f67 (main)
 > git config core.sparsecheckout # timeout=10
 > git checkout -f ce730800db8c3324216e0fa394ee3e3765627f67 # timeout=10
 > git branch -a -v --no-abbrev # timeout=10
 > git branch -D main # timeout=10
 > git checkout -b main ce730800db8c3324216e0fa394ee3e3765627f67 # timeout=10
Commit message: "now logs into dockerhub with creds"
Cleaning workspace
 > git rev-parse --verify HEAD # timeout=10
Resetting working tree
 > git reset --hard # timeout=10
 > git clean -fdx # timeout=10
[Pipeline] withEnv
[Pipeline] {
[Pipeline] unstash
[Pipeline] dir
Running in /var/jenkins_home/app_build
[Pipeline] {
[Pipeline] unstash
[Pipeline] }
[Pipeline] // dir
[Pipeline] ansiblePlaybook
[dockerizingJenkinsPipeline_main] $ ansible-playbook ./application/package.yml -i ./infrastructure/ansible/localhosts -e dockerhub_username=**** -e dockerhub_password=****

PLAY [install application] *****************************************************

TASK [Gathering Facts] *********************************************************
ok: [localhost]

TASK [get jar file name] *******************************************************
changed: [localhost]

TASK [debug] *******************************************************************
ok: [localhost] => {
    "jar_file_path.stdout_lines[0]": "./target/application-slp1.1-SNAPSHOT.jar"
}

TASK [log in to dockerhub] *****************************************************
ok: [localhost]

TASK [build and docker application] ********************************************
ok: [localhost]

TASK [install application] *****************************************************
[DEPRECATION WARNING]: The container_default_behavior option will change its 
default value from "compatibility" to "no_defaults" in community.docker 2.0.0. 
To remove this warning, please specify an explicit value for it now. This 
feature will be removed from community.docker in version 2.0.0. Deprecation 
warnings can be disabled by setting deprecation_warnings=False in ansible.cfg.
ok: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=6    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

[Pipeline] }
[Pipeline] // withEnv
[Pipeline] }
[Pipeline] // node
[Pipeline] }
[Pipeline] // stage
[Pipeline] }
[Pipeline] // withCredentials
[Pipeline] End of Pipeline

GitHub has been notified of this commit’s build result

Finished: SUCCESS
```
Important lines to note:
* the first [INFO] BUILD SUCCESS shows that it compiles successfully
* the second [INFO] BUILD SUCCESS shows that the unit test passes
* the ansible playbook shows that it has built the image as a docker application and installed it as a container
  * the artifact is present at [dockerhub pmsolfest/project1.1-application](https://hub.docker.com/repository/docker/pmsolfest/project1.1-application)
  * this ansible playbook is defined at [application/package.yml](https://github.com/solter/dockerizingJenkinsPipeline/blob/main/application/package.yml) in the code repository


