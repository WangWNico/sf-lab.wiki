**Attack Background:** OpenSSH is a widely used open-source implementation of the SSH (Secure Shell) protocol suite, providing secure remote access to systems over a network. Before its 7.3 version, OpenSSH did not limit password lengths for password authentication, which allowed remote attackers to cause a denial of service (crypt CPU consumption) via a long string. This bug resides in auth-passwd.c in auth_password function and attackers were able to exploit this issue to create an infinite loop and consume excessive CPU resources, resulting in denial-of-service error, crashing the whole server.

**Attack Overview:** We will utilize the Sysflow Notebook and the Sysflow collector to identify the Denial of Service (DOS) attack on our machine and collect traces so we can create graphlets to visualize how this attack happened.

**Requirements:** Docker Engine, [exploit-CVE-2016-6515](https://github.com/opsxcq/exploit-CVE-2016-6515) Repository, Nodejs, NPM, Sysflow Notebook, and Sysflow Collector 

**Instructions:**

1. Install Nodejs in your command line if you haven't already. To do this type in the command line `sudo apt install nodejs` and hit enter. Along with NodeJs, install `npm` by typing in the command line `sudo apt install npm ` and hitting enter. NPM stands for Node Package Manager (NPM) and its purpose is to give Nodejs more packages.

2. After that's done, we go into the repository [exploit-CVE-2016-6515](https://github.com/opsxcq/exploit-CVE-2016-6515) click on code to get the link to copy. Then we go to our command lines, type in `cd` so we can clone the directory into our root folder and clone the repository into our machines by typing into our command line: `git clone https://github.com/opsxcq/exploit-CVE-2016-6515` and hitting enter. 

3. Next, we have to set up the vulnerable environment. So we go back into the GitHub repository, and get the docker run command: `docker run --rm -it -p 8022:22 vulnerables/cve-2016-6515`. From there, before we run the command on the command line, we will add a `--name= attack` to it, so the Sysflow collector can track this container. The new command will look like: `docker run --rm -it --name= attack -p 8022:22 vulnerables/cve-2016-6515`. After the modifications, we can copy and paste the command into the command line and hit enter. This is how it will look like:
![image](https://github.com/WangWNico/sf-lab/assets/149893718/51ec3438-6d2c-47ef-b09a-a42db046bd14)

4. Before performing the attack, we need to make sure that the Sysflow Notebook and the Sysflow Collector are both up. First open 3 terminal windows. Now in one of those windows, you will first make sure you have the directory you want to mount the Sysflow Notebook and Sysflow collector. To create that directory, you will do `mkdir -p /directory/folder`, for this example, we will use the /data/rcos directory so the command we will run will be `mkdir -p /data/rcos`. 

5. Since now that we have the directory we will mount everything to, paste the following command on your command line to run the Sysflow Notebook and press enter:

`#!/bin/bash
sudo docker run --rm -d --name sfnb \
    -e NB_USER=jovyan \
    --user root \
    -e CHOWN_HOME=yes \
    -e NB_UID=$(id -u) \
    -e NB_GID=$(id -g) \
    -e CHOWN_HOME_OPTS='-R' \
    -w /home/jovyan/ \
    -v $(pwd)/pynb:/home/jovyan/work \
    -v /data/rcos:/home/jovyan/work/data/rcos\
    -p 8888:8888 \
    ghcr.io/sysflow-telemetry/sfnb:0.5.1`
<be>

**NOTE: **Where **/data/rcos** is located in the above command, that should be where you put the directory that we created in step 4. 

6. After you run this command you should get something that looks like this:
![image](https://github.com/WangWNico/sf-lab/assets/156352293/be085680-7591-47bf-a505-d9fadc73deba)

7. To make sure our Sysflow notebook is running successfully, we need to type in the following command in our command line:
`sudo docker logs sfnb` 
This will give us a page that looks like:
![image](https://github.com/WangWNico/sf-lab/assets/156352293/82c3dc42-b11c-4a52-8feb-b272ca286dc7)
Now where it says "To access the server, open this file in a browser:" at the bottom of the screen, you notice you will see that there are 3 links. If you click on any of those links, you will see that you'll be able to get into the Jupyter Notebook and see your directory there. This will be where you can see your traces and create data visualizations for those traces.

Now we will run the Sysflow collector and modify the filter tag `-e FILTER="" \` and add `-e FILTER=container.name=attack \` to force Sysflow into only monitoring the "attack" container. Also, we will modify the `-e INTERVAL=60 \` tag to `-e INTERVAL=360 \` to get traces every 360 seconds and not 60 (this is a preference thing, you can do whatever interval you'd like). After doing that run the Sysflow collector command below:

`DIR=$( cd -- "$( dirname -- "${BASH_SOURCE[0]}" )" &> /dev/null && pwd )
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
    -e INTERVAL=360 \
    -e FALCO_BPF_PROBE="" \
    -e FILTER=container.name= attack \
    --rm sysflowtelemetry/sf-collector:0.6.0`

**NOTE:** Make sure that wherever you see **/data/rcos** or **/data**, you need to modify with the name of the directory we created in step 4, which in this case is `/data/rcos`.
To know that Sysflow is running successfully, you should see this screen.
![image](https://github.com/WangWNico/sf-lab/assets/156352293/cdd96950-6564-4ffc-a29f-96d4e3fcb6ae)

8. Back to the attack, we will now run the exploit by going into the repository that we cloned, typing in `cd exploit-CVE-2016-6515` and then running the exploit`./exploit.js -h localhost -p 8022 -u root -i 100`. We should now get a page that doesn't let us do anything as we've just crashed the server using the exploit.

9. Now that we've completed the attack, you can go ahead into the Sysflow collector page and press the commands `CTRL + C` to stop Sysflow from monitoring the attack container.

10. Finally, if you go into the Sysflow Jupyter notebook, you should have some Sysflow traces in your folder which is on the left of the picture below, in this case since the directory we mounted everything to is `/data/rcos`, the traces are in the`rcos` folder. 
![image](https://github.com/WangWNico/sf-lab/assets/156352293/d5151e79-1875-4f97-b429-d3e53f95c464)





 