
1. First you need to make sure you have the correct 64 bit Linux version, and you can make sure of that by typing in the command line: `lsb_release -a`, and pressing enter. 
2. Your linux version needs to be one of these:  Ubuntu Mantic 23.10, Ubuntu Jammy 22.04 (LTS), or Ubuntu Focal 20.04 (LTS).
3. You need to make sure you uninstall any other packages related to docker, which might cause a conflict when installing Docker Engine. The unofficial packages to uninstall are:  docker.io, docker-compose, docker-compose-v2, docker-doc, podman-docker. You can do this by typing in this command in the command line: `for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done` If apt-get reports that you have none of the packages installed that’s fine because this means that you’re good to go, you don’t need to uninstall anything.

4. Now to the real installation. I will cover how to install Docker using its apt repository. Any other methods are listed in this link: https://docs.docker.com/engine/install/ubuntu/
5. So now we need to run these following commands one by one:

`sudo apt-get update`<br>
`sudo apt-get install ca-certificates curl`<br>
`sudo install -m 0755 -d /etc/apt/keyrings`<br>
`sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc`<br>
`sudo chmod a+r /etc/apt/keyrings/docker.asc`<br>
`echo \ "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \ $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \ sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update`<br>

6. After running all of these commands, you will need to type in the following command to install the docker packages: 
`sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`
<br>
7. Now verify the docker engine installation by running the command, which will give you a welcome page:
`sudo docker run hello-world`

