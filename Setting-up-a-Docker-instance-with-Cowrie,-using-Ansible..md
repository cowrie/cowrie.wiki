Here is an example script on how you can create a docker instance, with ansible with the Cowrie Fork of
your choice.

Use only if you understand what your doing. :)

(Distro supported currently Ubuntu Trusty 14.04 for docker creation)

https://github.com/davegermiquet/ansible-create-docker

Steps to setup:

Edit the cowrie.yml:

Setup Variables

- internal_path : is creation variables
- external_path : where on the docker instance cowrie is created.
- virtual_env : virtual environment path created on docker instance
- repo_to_download: repository to download
- branch_to_download: which branch to download
- user_to_add: user that the cowrie instance will run as
- hosts : hosts to run. (set this up in inventory)


