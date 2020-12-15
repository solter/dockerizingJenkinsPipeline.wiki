# System Requirements
While the installation is expected to work for a broad set of debian-based distros, they were developed on and have been verified for the following system.
* Ubuntu Desktop 20.04.1 LTS (available at https://ubuntu.com/download/desktop)
  * this was developed against an VM install using the "Minimal installation" option from the installer
  * in principle, it should work for any Ubuntu 20.04.01 installation (but has only been verified against a newly installed system)
* sudo access to the installed system

# System setup
These steps are optional, and merely exist to support copy/paste from the vm
1. update and install all packages
    * commands: 
        * `sudo apt update`
        * `sudo apt upgrade`
2. Install git, gcc, make, perl, vim and exuberant-ctags
    * command: `sudo apt install git gcc make perl vim exuberant-ctags`
3. From the Oracle VM Virtualbox interface, select the Devices->Insert Guest Additions CD image...
    1. select "Run" when prompted
    2. enter your password
    3. restart the VM
4. Update your .vimrc and .bashrc files
    * I used the dotfile configuration found at [solter/dotfiles](https://github.com/solter/dotfiles)

# Install steps
1. Install python3, pip and the openssh server
    * command: `sudo apt install python3 python3-pip openssh-server`
2. Install ansible as a python module
    * command: `sudo python3 -m pip install ansible`
    * Note: this is necessary because ansible >=2.9.10 is not currently available for ubuntu 20.04
        * (see https://github.com/ansible/ansible/issues/69203)
        * ansible version >=2.9.10 must be used for the community docker plugin (see https://github.com/ansible-collections/community.docker#tested-with-ansible)
3. Install docker
    1. Download the docker install file
        * command: `wget https://raw.githubusercontent.com/solter/dockerizingJenkinsPipeline/main/infrastructure/ansible/docker-install.yml`
    2. Update the "docker_users" list variable in the docker-install.yml file 
    3. run the playbook via `sudo ansible-playbook docker-install.yml`
    4. restart the VM
4. Install Jenkins (within docker)
    1. Install the community docker plugin for ansible
        * command: `sudo ansible-galaxy collection install community.docker`
    2. Install the needed python dependencies
        * command: `sudo python3 -m pip install docker`
    3. Download the jenkins-install.yml ansible playbook
        * command: `wget https://raw.githubusercontent.com/solter/dockerizingJenkinsPipeline/main/infrastructure/ansible/jenkins-install.yml`
    4. Add your dockerhub credentials to the "log in to docker hub" task
    5. Connect docker to dockerhub
        * command: `sudo docker login`
    7. Install Jenkins via `sudo ansible-playbook jenkins-install.yml`
5. Set up Jenkins for the repo
    1. Grab the installation key
        * command: `docker exec jenkins-solter sh -c "cat var/jenkins_home/secrets/initialAdminPassword"`
    2. Launch Jenkins in a browser
        * url: localhost:8080
    3. Enter the key from step 1
    4. Click "Install suggested plugins"
    5. Create the admin user
    6. Use the default url
    7. Click "Open Blue Ocean"
    8. Select "Create a new Pipeline"
    9. Use the GitHub option, following prompts to create a new token
    10. Select the "dockerizingJenkinsPipeline" repo
6. Fix shared directory permissions for Jenkins with the following commands
```
$ docker exec jenkins-solter sh -c "mkdir /var/jenkins_home/.m2"
$ docker exec jenkins-solter sh -c "chmod a+w /var/jenkins_home/.m2"
$ docker exec jenkins-solter sh -c "ls -al  /var/jenkins_home/.m2"
```
7. Add dockerhub credentials to Jenkins
    1. Generate a dockerhub access token (user->account setting->security)
    2. Open Jenkins->Manage Jenkins->Manage Credentials
    3. Select the Jenkins (global)->Global credentials (unrestricted) store
    4. Add credentials (using dockerhub username, token from step 1, and leaving id blank)

# Notes
* Step 3.2 enables docker usage without requiring sudo
* Step 6 could probably be automated away, but it works for now