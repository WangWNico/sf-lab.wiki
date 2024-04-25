This is the command to run the SysFlow collector from the sf-lab scripts:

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

Important volume mounts for the SysFlow Collector container:
- `-v /etc/:/host/etc:ro` - This volume mount shares the /etc directory from the host machine with the container in read-only mode. The /etc directory contains system configuration files.
- `-v /data/rcos:/data \` - This line **mounts** the `/data/rcos` directory from our local machine onto the `/data` directory inside the container.

`-e`: This flag is to set simple environment variables in the container you are running. Equivalent flags that can be used are: `--env` or `--env-file`. The formatting for the whole docker run environment variable is as follows: 
- `docker run -e MYVAR --env VAR1=value1 --env VAR2=value2` - this defines the variable and its value while running the container. Using environment variables allows you to configure and customize Docker containers, providing flexibility, security, and compatibility as its benefits. They control various aspects of the container's behavior. 

Important environment variable initializations for the SysFlow Collector container:
- `EXPORTER_ID=${HOSTNAME}` - This variable identifies the source of data being processed in the container. It is being assigned to the value of the `HOSTNAME` environmental variable by using Bash variable substitution of the form: `${var1}`. The `HOSTNAME` typically holds the hostname name of the host machine.  
- `OUTPUT=/data/` - This variable sets the container's `OUTPUT' environment variable to be `/data` which the container uses to know which directory to store the collector traces in.
- `INTERVAL=60` - This flag sets the interval time (in seconds) between capture events while the SysFlow collector is collecting traces. For example, when the `INTERVAL` variable is set to 60, then a new SysFlow trace will be generated every 60 seconds. Each trace spans 60 seconds. 
- `FILTER="container.name=httpd"` - This variable sets a filter for the specific container that the SysFlow collector will be monitoring. The name of the container set in `"container.name=httpd"` will be used when opening a vulnerability for an exploit, to pinpoint where the attack will occur, and reduce the size of the trace to get only the information we want. 

`--rm flag` tells docker to automatically remove the container once the container stops running. This can help in cleaning up containers that are not needed and utilizing unnecessary space in your storage. In this case, docker is making sure that the SysFlow collector container finishes its task and removes it from the system.

These flags are common in Docker commands and are used to configure various aspects of container behavior (environment variables and volume mounts). They provide flexibility in how containers interact with their environment and the host system.

