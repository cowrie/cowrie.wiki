Here is an example script on how you can create a docker instance, with ansible with the Cowrie Fork of
your choice.

(Distro supported currently Ubuntu Trusty 14.04 for docker creation)

https://github.com/davegermiquet/ansible-create-docker

Steps to setup:

Edit the cowrie.yml:

Setup Variables

internal_path : is creation variables
external_path : where on the docker instance cowrie is created.
virtual_env : virtual environment path *you'll have to change some more variables to change this*



