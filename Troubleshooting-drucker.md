# Understanding error messages

```
Error response from daemon: Get https://registry-1.docker.io/v2/: dial tcp: lookup registry-1.docker.io on 127.0.1.1:53: read udp 127.0.0.1:45869->127.0.1.1:53: i/o timeout
```

This usually happens when pulling a docker image from the Docker Hub. The error means the API is timing out due to a temporary network glitch. Try again in a bit.

```
fatal: [203.0.113.50]: UNREACHABLE! => {"changed": false, "msg": "SSH Error: data could not be sent to remote host \"203.0.113.50\". Make sure this host can be reached over ssh", "unreachable": true}
```
Make sure you don't have an outdated SSH host entry in your `.ssh/known_hosts` file. Identify the host you can't connect to by its IPv4 address and run:

```
$ ssh-keygen -f "/path/to/.ssh/known_hosts" -R <IP_ADDRESS>
```
## Cannot connect to the Docker daemon. Is the docker daemon running on this host?

This error means the docker service isn't started. On Linux, you can check the status by running

```
$ systemctl status docker | grep Active
   Active: inactive (dead) since sam. 2016-05-28 10:16:21 CEST; 2min 40s ago
```

If the service is indeed inactive (dead), then run:

```
$ systemctl start docker && systemctl status docker | grep Active
   Active: active (running) since sam. 2016-05-28 10:20:03 CEST; 29ms ago
```

## unable to find user drucker: no matching entries in passwd file

Getting this error means it's likely you have an issue with your Docker daemon. Just restart it:

```
$ systemctl start docker && systemctl status docker | grep Active
   Active: active (running) since sam. 2016-05-28 10:20:03 CEST; 29ms ago
```

Next, run `drucker` to start your containers and run orchestration again.

Alternatively, if that didn't help, you might have to restart the container you're trying to log in to. E.g.

```
$ docker restart drucker_web
drucker_web
```

## ModuleNotFoundError: No module named 'colorful'

```
$ drucker
Traceback (most recent call last):
File "/home/anavarre/Sites/git/drucker/drucker", line 5, in <module>
import colorful
ModuleNotFoundError: No module named 'colorful'
```
This error means the `colorful` Python module isn't available. To install it, run:

```
$ /usr/local/bin/python3 -m pip install -U colorful --user
```

# Troubleshooting images and containers

## My containers are stopped

You can confirm by typing `docker ps -a`. In a typical scenario you should have the following running containers:

* `drucker_reverse_proxy`
* `drucker_web`
* `drucker_db`
* `drucker_search`

If any or all are stopped, just run `drucker` again. It will check if (and which) containers are stopped and will start it/them if needed. Orchestration will then be run as usual.

## My containers have been deleted

You can confirm by typing `docker ps -a`. In a typical scenario you should have the following running containers:

* `drucker_reverse_proxy`
* `drucker_web`
* `drucker_db`

If any or all have been deleted, just run `drucker` again. It will check if (and which) containers need to be spun up again and will start operations. Orchestration will then be run as usual.

## One/all of my images has/have been deleted

You can confirm by typing `docker images`. In a typical scenario you should have the following existing images:

* `drucker:base`
* `drucker:reverse_proxy`
* `drucker:web`
* `drucker:db`
* `drucker:search`

If any or all have been deleted, just run `drucker` again. It will check if (and which) images need to be built again and will start operations. Orchestration will then be run as usual and containers created as a result, if needed.