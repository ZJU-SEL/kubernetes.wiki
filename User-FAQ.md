## Where should I get Kubernetes?

This is covered by our [getting-started guide](https://github.com/GoogleCloudPlatform/kubernetes/blob/master/docs/getting-started-guides/binary_release.md).

We recommend you do not use binaries from `http://storage.googleapis.com/kubernetes`, as these are neither official releases nor maintained.

## Use of environment variables on the command line

As discussed in [Docker's documentation](http://docs.docker.com/reference/builder/#cmd), the container's command is not necessarily executed in a shell, in which case environment variables are not expanded in command-line arguments. In particular, non-default commands are specified via Kubernetes's API using the array form of Docker's `Cmd` argument, which causes the command to be `exec`ed directly. You can cause environment variables to be evaluated by simply making your command a shell, with your application's command line as its argument. For example:
```
{ "command": [ "sh", "-c", "redis-server /etc/redis/redis.conf --slaveof $SERVICE_HOST $REDIS_MASTER_SERVICE_PORT"] }
```

## How do I change the size of my cluster?

Change NUM_MINIONS in the platform-specific config-default.sh file, such as [GCE's](https://github.com/GoogleCloudPlatform/kubernetes/blob/master/cluster/gce/config-default.sh).

Currently, NUM_MINIONS needs to be changed before turning up the cluster.

## How do I pull images from a private registry?

* For GKE and version 0.4, see the [answer on stackoverflow](http://stackoverflow.com/questions/26788485/how-do-i-run-private-docker-images-on-google-container-engine)
* For more recent versions of Kubernetes, create the registry service with a PortalIP address of your choice within the portal IP range, and use that IP address for the registry name