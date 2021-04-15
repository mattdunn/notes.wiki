general
-------

- docker depends on a single process to run and when that process stops the container stops

- build a new container
<pre>
docker build -t test-image .
</pre>

- run a command inside a container
<pre>
docker run test-image do-something
</pre>

- run a command inside a container, terminate container on exit, mount volumes
<pre>
docker run --rm -i -t -v $(pwd):/app -v ~/.aws:/home/ubuntu/.aws test-image bash
</pre>

- list running containers
<pre>
docker ps -a
</pre>

- delete container
<pre>
docker rm CONTAINER_NAME
</pre>

- list images
<pre>
docker images
</pre>

- delete image
<pre>
docker rmi IMAGE_NAME
</pre>

- delete all containers
<pre>
docker rm $(docker ps -a -q)
</pre>

- delete all images
<pre>
docker rmi $(docker images -q)
</pre>

docker-compose
--------------
- start interactive session inside container
<pre>
docker-compose run [container name from yaml] bash
</pre>

- link host port to container port in yaml
<pre>
 ports:
   \- "HOST:CONTAINER"
</pre>

osx
---
- create boot2docker vm in virtual box
<pre>
boot2docker init
</pre>

- start boot2docker vm
<pre>
boot2docker up
</pre>

- upgrade boot2docker after docker client upgrade
<pre>
boot2docker stop
boot2docker delete
boot2docker download
boot2docker init
boot2docker up
</pre>

- accessing mapped container port on host
  - must be done using ip returned from `boot2docker ip` not localhost or equivalent