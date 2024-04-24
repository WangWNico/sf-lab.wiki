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

`--rm flag`: tells docker to automatically remove the container, once the container stops running. This can help in cleaning up containers that are not needed and utilizing unnecessary space in your storage. In this case, docker is making sure that the SysFlow Notebook container finishes its task and removes it from the system.

`-d flag`: runs the container in the background. This helps with starting the container without occupying your terminal window. By default, docker containers are run in the foreground, meaning in your terminal window so you can see.

--name= sfnb: This assigns the name "sfnb" to the container.



