**Pre-reqs:**
1. Install Virtual Box / VMWare https://www.virtualbox.org/wiki/Downloads _Note: Virtual Box download will temporarily disconnect you from wifi_
2. Create a Ubuntu 22.04 LTS VM (needs the ISO) download it here: https://ubuntu.com/download/desktop
3. Install docker and docker-compose
4. Deploy the sysflow collector:
* uname -a (min reqs for kernel: https://github.com/falcosecurity/libs?tab=readme-ov-file#drivers-officially-supported-architectures)
* Deployment: https://github.com/sysflow-telemetry/sf-deployments
* https://github.com/sysflow-telemetry/sf-deployments/tree/master/docker
5. Deploy the sysflow Python APIs:
* https://hub.docker.com/r/sysflowtelemetry/sfnb (work with the data locally)
* Or Collab: https://github.com/sysflow-telemetry/sf-lab (place the data in google drive)

