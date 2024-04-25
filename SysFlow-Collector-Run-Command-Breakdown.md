This is the command to run the sysflow collector from the sf-lab scripts:

sudo docker run \
	--privileged \
	--name=collector \
	-v /var/run/docker.sock:/host/var/run/docker.sock \
	-v /dev:/host/dev \
    	-v /proc:/host/proc:ro \
    	-v /boot:/host/boot:ro \
    	-v /lib/modules:/host/lib/modules:ro \
	-v /usr:/host/usr:ro \
    	-v /etc/:/host/etc:ro \
    	-v /var/lib:/host/var/lib:ro \
	-v /data/rcos:/data \
	-e EXPORTER_ID=${HOSTNAME} \
	-e OUTPUT=/data/ \
	-e INTERVAL=60 \
	-e FALCO_BPF_PROBE="" \
	-e FILTER="container.name=httpd" \
	--rm sysflowtelemetry/sf-collector:0.6.0

`sudo docker run`: This command starts a Docker container.
- The "sudo" command allows a user to execute commands with the security privileges of the root user. The root user has unrestricted access to all files and commands, so using "sudo" indicates using these permissions to perform administrative tasks. Usually these commands will prompt the user to input a password to access the permissions. 

`--privileged`: This option gives the container full access to the host system, effectively disabling all security mechanisms.

`--name=collector`: This assigns the name "collector" to the container. This will make it easy to reference the container by name with other commands.

`-v`: This is a filesystem mount, specifically a **volume** mount. This flag is used to mount volumes from the host into the container which allows you to share data between the host and the container. This flag consists of 3 fields separated by colon characters (`:`), which should be filled out in order. 
1. The first field is the path to the file/directory on the **host machine**.
2. The second field is the path where the file/directory is mounted in the **container**.
3. The third field (optional) can be either:
- `ro`: means read-only, which mounts the directory as a read-only bind mount which cannot be written into.
- `z`: indicates that the bind mount content is shared among multiple containers. This affects the file/directory on the host machine itself (outside Docker).
- `Z`: indicates that the bind mount content is private and unshared. This affects the file/directory on the host machine itself (outside Docker).

Important volume mounts for the Sysflow Collector container:
- `-v /data/rcos:/data \` - This line **mounts** the `/data/rcos` directory from our local machine onto the `/data` directory inside the container.

`-e`: This flag is to set simple environment variables in the container you are running. Equivalent flags that can be used are: `--env` or `--env-file`. The formatting for the whole docker run environment variable is as follows: 
- `$  docker run -e MYVAR --env VAR1=value1 --env VAR2=value2` - this defines the variable and its value while running the container. Using environment variables allows you to configure and customize Docker containers, providing flexibility, security, and compatibility as its benefits.

`--rm flag` tells docker to automatically remove the container once the container stops running. This can help in cleaning up containers that are not needed and utilizing unnecessary space in your storage. In this case, docker is making sure that the SysFlow collector container finishes its task and removes it from the system.

These flags are common in Docker commands and are used to configure various aspects of container behavior (environment variables and volume mounts). They provide flexibility in how containers interact with their environment and the host system.

