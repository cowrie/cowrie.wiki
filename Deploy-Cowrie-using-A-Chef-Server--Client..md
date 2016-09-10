Below is a github repository that will help you deploy a cowrie instance to a docker image on a chef client.

Use at your discretion.

Add every cookbook, and the following roles

deployCowrie.rb

https://github.com/davegermiquet/chef-python-application-deploy-cowrie

The deployCowrie.rb consists of the following variables:

name "StartAndConfigureCowrie"
description "Deploy Python on a Docker Instance with Application"
default_attributes("default" => {  "directory" =>  { "git" => "checkout"  , "work" => "/tmp/deployment","external"=>"/opt/cowrie","virtualenv27"=>"/opt/virtualenv/cowrie" }   , "git" => { "repository" => "https://github.com/micheloosterhof/cowrie.git" ,  "branch" => "master"  }, "customscript" => "configureCowrie.sh","user_to_add" => "dave" })
run_list "role[DeployPythonOnDocker]","recipe[deployCowrie]"



- external: where it is going to install it on the docker image
- virtualenv27: The virtual environment folder on the docker image.
- repository: the repository to download for cowrie
- branch: branch to download
- user: User for the docker image to run the instance against
- work: The Working folder containing the Dockerfile, tar file 
- checkout: the working folder for GIT to be copied over to the docker instance.


This chef client downloads the git repository creates a dockerfile, copy's over the necessary scripts
to start and install cowrie.