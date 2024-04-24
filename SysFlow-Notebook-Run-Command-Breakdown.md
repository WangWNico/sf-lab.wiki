This is the command to run the Sysflow Notebook on the sf-lab scripts:


`sudo docker run --rm -d --name sfnb \	
    -e NB_USER=jovyan \
	    --user root \
	    -e CHOWN_HOME=yes \
	    -e NB_UID=$(id -u) \
	    -e NB_GID=$(id -g) \
	    -e CHOWN_HOME_OPTS='-R' \
	    -w /home/jovyan/ \
	    -v $(pwd)/pynb:/home/jovyan/work \
	    -v /data/rcos:/home/jovyan/work/data/rcos \
	    -p 8888:8888 \
	    ghcr.io/sysflow-telemetry/sfnb:0.5.1`

`sudo docker run`: This command starts a Docker container with administrative privileges.

`--rm`: This flag tells docker to automatically remove the container, once it stops running. This can help in cleaning up containers that are not needed and utilizing unnecessary space in your storage. In this case, docker is making sure that the SysFlow Notebook container finishes its task and removes it from the system.

`-d`: This flag runs the container in the background and helps start the container without occupying your terminal window. By default, docker containers are run in the foreground, meaning in your terminal window so you can see.

`--name=`: This assigns a name to the container.

`-e`: Used to set environment variables in the container you are running. To set those environment variables, first begin with the `-e flag` or the equivalent flags: `–env` or `–env-file`. Then the formatting for the whole docker run environment variable is as follows: `$  docker run --env VAR1=value1 --env VAR2=value2`, which defines the variable and its value while running the container. Using environment variables allows you to configure and customize Docker containers, providing flexibility, security, and compatibility as its benefits. In this case, the environment variables used give certain permissions to the Jupyter environment to access certain directories in the user's machine, which are mounted using the `-w flag` discussed below.


`--user`: Used to set the container user. By default, Docker containers run with the same user and group IDs as the user running the docker command on the host system, but using the `--user flag` allows you to specify a different user inside the container. In this case, we are setting the user as `root`, so it grants the container full privilege to the system and its resources, which is useful for us since we will be dealing with traces stored inside a protected directory `/data/rcos` and this grants us access to the files inside it.

`-w`: Allows you to set the working directory inside the container. By default, the working directory is the root directory, but if you want to change that to another directory where you would be able to work from within the container, you can do `-w /directory/folder`. If the path you gave to the `-w` doesn't exist, it will create that folder for you. In this case, we are setting the working directory to be `/home/jovyan` because we are setting up a Jupyter Environment, and it's standard practice to set the working directory to a common directory, which is the one we're using, so users can easily work inside Jupyter Environment with only the files they need.

`-v`: This is a filesystem mount, specifically a volume mount. This flag is used to mount volumes from the host into the container which allows you to share data between the host and the container. This flag consists of 3 fields separated by colon characters (:), which should be filled out in order.

1. The first field is the path to the file/directory on the host machine.
2. The second field is the path where the file/directory is mounted in the container.
3. The third field (optional) can be either ro: means read-only, which mounts the directory as a read-only bind mount which cannot be written into. z: indicates that the bind mount content is shared among multiple containers. This affects the file/directory on the host machine itself (outside Docker). Z: indicates that the bind mount content is private and unshared. This affects the file/directory on the host machine itself (outside Docker).

In this script, the -v is used to get the traces stored inside `/data/rcos`, collected by the Sysflow Collector (Red Team), so the Blue team can get the traces and create data visualizations from them.

`-p`: By default when you run a container, none of the container's ports are exposed to the host, meaning that you won't be able to access any ports that the container might be listening on. The `-p` flag allows you to publish the container's ports to the host. We can do this by using `-p (or --publish)` to let you explicitly map a port or a range of ports to the host, or `-P (or --publish-all)` to publish all the exposed ports to the host by randomly binding each exposed port (found by using `Dockerfile EXPOSE` instruction or `--expose flag` on the `docker run` command) to a random port on the host. The port number inside the container doesn't necessarily need to match the port number published on the outside of the container, so to find the mapping between the host ports and the exposed ports use the `docker port` command. This is very useful to us because it allows us to 
mount our Sysflow Jupyter Notebook to port 8888 in our machine, allowing us to access the service from anywhere since it's a web server now, which helps in the sharing of data between Red and Blue teams.

`ghcr.io/sysflow-telemetry/sfnb:0.5.1`: This last line of the script references the Docker image `sfnb:0.5.1` hosted in the GitHub Container Registry stored in the repository `sysflow-telemetry/sfnb`, and the numbers after sfnb mean that it's version 0.5.1 of the sfnb image. All of this is important because it allows us to pull the docker image from this registry to create a container with the specified configurations, making it very reproducible, scalable, collaborative, safe, and consistent.

After running this command you will get the webpage on http://localhost:8888, which looks a little bit like this:

![image](https://github.com/WangWNico/sf-lab/assets/156352293/c16c6bef-13de-4e99-b813-3b52717180f9)

