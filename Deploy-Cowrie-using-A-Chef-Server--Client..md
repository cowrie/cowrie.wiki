Use at your discretion.

Add [every cookbook from the repository](https://github.com/davegermiquet/chef-python-application-deploy-cowrie/tree/master/cookbooks), and the roles in [deployCowrie.rb](https://github.com/davegermiquet/chef-python-application-deploy-cowrie/blob/master/roles/deployCowrie.rb)

The deployCowrie.rb consists of the following variables:

    name "StartAndConfigureCowrie"
    description "Deploy Python on a Docker Instance with Application"
    default_attributes("default" => {  "directory" =>  { "git" => "checkout"  , "work" => "/tmp/deployment","external"=>"/opt/cowrie","virtualenv27"=>"/opt/virtualenv/cowrie" }   , "git" => { "repository" => "https://github.com/micheloosterhof/cowrie.git" ,  "branch" => "master"  }, "customscript" => "configureCowrie.sh","user_to_add" => "dave" })
    run_list "role[DeployPythonOnDocker]","recipe[deployCowrie]"

- _external_: where it is going to install it on the docker image
- _virtualenv27_: The virtual environment folder on the docker image.
- _repository_: the repository to download for cowrie
- _branch_: branch to download
- _user_: User for the docker image to run the instance against
- _work_: The Working folder containing the Dockerfile, tar file 
- _checkout_: the working folder for GIT to be copied over to the docker instance.

This chef client downloads the git repository creates a dockerfile, copy's over the necessary scripts
to start and install cowrie.