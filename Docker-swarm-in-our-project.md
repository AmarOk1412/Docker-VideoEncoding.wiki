# Initialize a docker-swarm network

In short, to run a _Docker-Swarm_ network, we need a few things:

1. Create a network: `swarm create > token`
2. Share the token with your nodes
3. Each node must join the network: `swarm join --addr=$IPADD:2375 token://$TOKEN`
4. Now, we can launch the manager with our scheduler: `swarm manage -c state token://$TOKEN`
5. Finally, we can use swarm and run containers: `docker -H tcp://$IPADD:2375 run -d -P --name h1 docker/hello-world`

# Use our Scheduler

We propose a temporal scheduler for _Docker-Swarm_. To use it, we just have to add an argument to the manager (i.e. `-c state`). To use it you just have to run a docker container (for example `docker -H tcp://$IPADD:2375 run -d -P --name h1 docker/hello-world`). You can also add the `-e waitfor:container==NAME` to add a dependency to another container.

For example:
```bash
[AmarOk@tars2 ~]docker -H tcp://$IPADD:2375 run -d -P --name h1 armhf/hello-world #Run a first container
874205d5bbd40454e136a1761c11d25921d149a6ec0fe92abd17ac3d91e4ca16
[AmarOk@tars2 ~]docker -H tcp://$IPADD:2375 run -d -P -e waitfor:container==h1 --name h2 armhf/hello-world #Run a container which needs h1 to finish (h1 is finish)
26478ab971830b5185de22b700890911c23c9011f31aa80c31ccdef0113d7b07
[AmarOk@tars2 ~]docker -H tcp://$IPADD:2375 run -d -P -e waitfor:container==hopeful_hypatia --name h3 armhf/hello-world #Run a container (hopeful_hypatia is currently running)
917c41ffca05305017ea7c0b5b93442ab4bd6f2d6f287753988abb093d99906a
Error response from daemon: Container /h3 is not ready, add to blocked
```

Note: in the third example, _h3_ will be launched as soon as _hopeful_hypatia_ finish his job. So, you can define a work flow, add the dependency (with `-e waitfor:container==`) and launch all of the containers at the same time).