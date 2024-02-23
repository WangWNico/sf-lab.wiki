**Pre-reqs:**
1. Install Virtual Box / VMWare https://www.virtualbox.org/wiki/Downloads _Note: Virtual Box download will temporarily disconnect you from wifi_
2. Create a Ubuntu 22.04 LTS VM (needs the ISO) download it here: https://ubuntu.com/download/desktop
* After downloading the ISO file:
> 1. Run Virtual Box and next to File, click the Machine button, then press "New...", then select the downloaded file as the ISO image.
> 2. Create Username and Password. Next.
> 3. Allocate memory and processors up until the green section of the bar. Next.
> 4. Allocate Hard Disk for approximately 20 GB. Next.
> 5. Click Finish
* Alternative method of creating the virtual machine:
> 1. Select file
> 2. Go to Import Appliance
> 3. Select the right iso file from the path that you downloaded the iso
> 4. Configure machine preferences as listed above
3. Install docker and docker-compose
> 1. Go to this Docker Website for installing Docker Desktop: https://www.docker.com/products/docker-desktop/ \
> 2. Click Download for Windows \
> Docker Compose comes with Docker Desktop
4. Deploy the sysflow collector:
* uname -a (min reqs for kernel: https://github.com/falcosecurity/libs?tab=readme-ov-file#drivers-officially-supported-architectures)
* Deployment: https://github.com/sysflow-telemetry/sf-deployments
* https://github.com/sysflow-telemetry/sf-deployments/tree/master/docker
5. Deploy the sysflow Python APIs:
* After installing Docker
> 1. Create a file named Dockerfile (must be named exactly this, no .txt or any other extensions)
> 2. In Dockerfile write\
> `FROM ubuntu:latest`\
>`RUN apt-get update && apt-get install -y git`\
>`WORKDIR /app`\
>`RUN git clone https://github.com/sysflow-telemetry/sf-apis`

> 3. Open a terminal and navigate to directory containing Dockerfile
> 4. Run ` docker buildx build -t sysflow_python_api .` in the terminal where 'sysflow_python_api' can be any descriptive name

* https://hub.docker.com/r/sysflowtelemetry/sfnb (work with the data locally)
* Or Collab: https://github.com/sysflow-telemetry/sf-lab (place the data in google drive)

