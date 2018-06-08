```
$ sudo apt-get install git libmpfr-dev libssl-dev libmpc-dev libffi-dev build-essential libpython-dev python-virtualenv
```

```
$ sudo adduser --disabled-password cowrie
Adding user `cowrie' ...
Adding new group `cowrie' (1002) ...
Adding new user `cowrie' (1002) with group `cowrie' ...
Changing the user information for cowrie
Enter the new value, or press ENTER for the default
Full Name []:
Room Number []:
Work Phone []:
Home Phone []:
Other []:
Is the information correct? [Y/n]
```

```
$ sudo su - cowrie
```

```
$ git clone http://github.com/micheloosterhof/cowrie
Cloning into 'cowrie'...
remote: Counting objects: 2965, done.
remote: Compressing objects: 100% (1025/1025), done.
remote: Total 2965 (delta 1908), reused 2962 (delta 1905), pack-reused 0
Receiving objects: 100% (2965/2965), 3.41 MiB | 2.57 MiB/s, done.
Resolving deltas: 100% (1908/1908), done.
Checking connectivity... done.
```

```
$ cd cowrie
$ cp cowrie.cfg.dist cowrie.cfg
```

```
$ virtualenv cowrie-env
New python executable in ./cowrie/cowrie-env/bin/python
Installing setuptools, pip, wheel...done.
$ source cowrie-env/bin/activate
(cowrie-env) $ pip install --upgrade -r requirements.txt
```

```
cd etc/
ssh-keygen -t dsa -b 1024 -f ssh_host_dsa_key
ssh-keygen -t rsa -b 1024 -f ssh_host_rsa_key
chown cowrie:cowrie ./*
cd -
```
```
$ cd bin/
$ ./cowrie start
Starting cowrie in the background...
```

Cowry runs by default on port 2222. This can be modified in the configuration file.
The following firewall rule will forward incoming traffic on port 22 to port 2222.

```
$ sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222
```

Alternatively you can run authbind to listen as non-root on port 22 directly:

```
$ apt-get install authbind
$ touch /etc/authbind/byport/22
$ chown cowrie:cowrie /etc/authbind/byport/22
$ chmod 777 /etc/authbind/byport/22
```