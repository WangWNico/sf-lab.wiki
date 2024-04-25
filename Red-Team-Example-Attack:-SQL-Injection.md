**Attack Background:** SQL Injections are one of the most common web attacks out there. It uses SQL statements (a programming language to manage data in relational databases) to access data that was not intended to be displayed, which can include sensitive company data, user lists, private customer details, and others. SQL injection occurs when a web application accepts malicious user input and uses it as part of an SQL statement to query a database, making it possible to steal from, destroy, or overtake the database. As an example of how devastating an SQL Injection can be in 2013 Target Corporation suffered an SQL Injection attack that resulted in the theft of sensitive information such as credit card numbers and personal data of over 40 million customers in just one go.

**Attack Overview:** We will utilize the Sysflow Notebook and the Sysflow collector to identify the attack on our machine and collect traces so we can create graphlets to visualize how this attack happened.

**Requirements:** Docker Engine and Docker Compose, Python 3 on Linux command line, [VulnerableMamaShop](https://github.com/ngchianglin/VulnerableMamaShop) Repository, Sysflow Notebook, and Sysflow Collector 

**Instructions:**
1. First, make sure to have Docker Engine installed as well as Docker Compose. Go [here](https://github.com/WangWNico/sf-lab/wiki/How-to-Install-Docker-Engine-for-Ubuntu-using-Docker%E2%80%99s-apt-repository) if you need to see how to download Docker Engine if needed. I will assume you have Docker Engine installed and now you only need to download the remaining Docker Compose to be able to build Docker images. You can download Docker Compose by simply going to your command line and typing:`sudo snap install docker`. After doing that you should get:

![image](https://github.com/WangWNico/sf-lab/assets/156352293/4b79dd0e-9753-418d-9e90-d167536fb6f5)

2. Now that you have both Docker Engine and Docker Compose, we will install Python 3 in our command lines if you don't have it yet. You do that by typing in the command line: `sudo apt install python3`. After running this command, you should see the message:
![image](https://github.com/WangWNico/sf-lab/assets/156352293/7b143331-9d6e-43dc-8818-7385eeb43068) By typing `python3` on your command line you should see that python3 is not installed.

3. Next, let's go to the attack itself. The place where we will be getting our vulnerable environment, as well as the script for running SQL Injection, is from a GitHub called [VulnerableMamaShop](https://github.com/ngchianglin/VulnerableMamaShop). To begin we first clone the repository by clicking on code and then copying the link to paste in our command line. Make sure to type in `cd` and then hit `enter` so we can start in the root directory. Now type in `git clone` and paste the link, which will look like this: `git clone https://github.com/ngchianglin/VulnerableMamaShop.git`.

4. After successfully cloning the repository on your machine, type in `cd VulnerableMamaShop` and then hit `enter`. You are now inside the VulnerableMamaShop directory, and you will type in `sudo docker build -t mamashop .` and hit enter to build the VulnerableMamaShop image.
![image](https://github.com/WangWNico/sf-lab/assets/156352293/95b8195d-d24c-4cc2-82eb-dc1b3c5a719c)
Now type in `sudo docker images` to make sure you got the mamashop image created successfully. When doing that and hitting enter, you will see:

![image](https://github.com/WangWNico/sf-lab/assets/156352293/24bc4af4-f4dc-4498-9bc3-4df7d367449b)

5. Our next step is to create the docker vulnerable environment from the mama shop image we just created, and to do this we type in `sudo docker run -it --name=attack --rm -p 8000:80 mamashop` and hit enter. You should get this message if everything was successful:

![image](https://github.com/WangWNico/sf-lab/assets/156352293/70f16d05-3514-4dc3-8665-7ff35e0e9900)

To make sure we have our vulnerable environment up and running, go to your browser, type in `http://localhost:8000/` and hit enter to go to the VulnerableMamaShop vulnerable website, made for SQL injections. You should see this page:

![image](https://github.com/WangWNico/sf-lab/assets/156352293/697ee141-1ca7-4da8-b397-2d9643d8bc6f)

This website has other pages such as login, category of items on sale, and an about page. For this demo, we will focus on the injection from the home page. 

6. Before we run the SQL Injection attack, we need to make sure that the Sysflow Notebook and the Sysflow Collector are both up. First open four terminal windows. Now in one of those windows, you will first make sure you have the directory you want to mount the Sysflow Notebook and Sysflow collector. To create that directory, you will do `mkdir -p /directory/folder`, for this example, we will use the /data/rcos directory so the command we will run will be `mkdir -p /data/rcos`. 

7. Since now that we have the directory we will mount everything to, paste the following command on your command line to run the Sysflow Notebook and press enter:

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

**NOTE: **Where **/data/rcos** is located in the above command, that should be where you put the directory that we created in step 6. 

8. After you run this command you should get something that looks like this:
![image](https://github.com/WangWNico/sf-lab/assets/156352293/be085680-7591-47bf-a505-d9fadc73deba)

9. To make sure our Sysflow notebook is running successfully, we need to type in the following command in our command line:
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

**NOTE:** Make sure that wherever you see **/data/rcos** or **/data**, you need to modify with the name of the directory we created in step 6, which in this case is `/data/rcos`.
To know that Sysflow is running successfully, you should see this screen.
![image](https://github.com/WangWNico/sf-lab/assets/156352293/cdd96950-6564-4ffc-a29f-96d4e3fcb6ae)

10. Back to the SQL Injection, we will use the provided script by VulnerableMamaShop to steal customers' names and emails from the database. To run the script type in `python3 sql-inject.py localhost:8000` and hit enter. After doing that you should get this message: 
![image](https://github.com/WangWNico/sf-lab/assets/156352293/8ce852d5-da95-4b85-81f0-6ab36976295d)

Most importantly this part of the message:
![image](https://github.com/WangWNico/sf-lab/assets/156352293/5e5be580-1d53-4f14-a49b-2a59e75c402e)

Where you can see that information from the table has been dumped, showing that the SQL was indeed effective!

11. Since the attack has been done, you can go into the Sysflow collector page and press the commands `CTRL + C` to stop Sysflow from monitoring the attack container, and go into the VulnerableMamaShop terminal and also press the commands `CTRL + C` to end the server.

12. Finally, if you go into the Sysflow Jupyter notebook, you should have some Sysflow traces in your folder which is on the left of the picture below, in this case since the directory we mounted everything to is `/data/rcos`, the traces are in the`rcos` folder. 
![image](https://github.com/WangWNico/sf-lab/assets/156352293/d5151e79-1875-4f97-b429-d3e53f95c464)





 