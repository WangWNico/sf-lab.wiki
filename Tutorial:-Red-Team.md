Open three terminal windows for:
- The sf collector
- The Docker Vulnerable Image Setup
- The PoC Attack

**The Collector**
<br>
Running the following code would start up the sf collector. It is recommended to run the code without the -d to ensure it does not run in the background. Intervals can be adjusted accordingly. In our example, the collector will run every 1 minute or 60 seconds. Results will be outputted to the /mnt/data/ directory. 
```
docker run -d --privileged --name sf-collector \
		    -v /var/run/docker.sock:/host/var/run/docker.sock \
			-v /dev:/host/dev \
			-v /proc:/host/proc:ro \
			-v /boot:/host/boot:ro \
			-v /lib/modules:/host/lib/modules:ro \
            -v /usr:/host/usr:ro \
			-v /etc/:/host/etc:ro \
			-v /var/lib:/host/var/lib:ro \
			-v /mnt/data:/mnt/data \
            -e INTERVAL=60 \
            -e EXPORTER_ID=${HOSTNAME} \
            -e OUTPUT=/mnt/data/    \
            -e FILTER="container.name!=sf-collector and container.name!=sf-processor and container.name!=sf-exporter" \
            --rm sysflowtelemetry/sf-collector
```
After the collector setup, you should set up the vulnerable image.
<br>
Then, you can run SysFlow using `./scripts/run-sf.sh` and this will provide information stacked into the kernal. It should say that the modul was found and loaded.


<br>
<br>


**Vulnerable Image Setup**
<br>
Look for vulnerable docker images with this link:
<br>
https://hub.docker.com/u/vulnerables
<br>
These images will have specific CVE vulnerability that you can use to test vulnerabilities. Make sure that docker is already installed on the machine. 
<br>
Run this code with the appropriate name to setup the docker vulnerability environment:
<br>
`docker run --rm -it -p 80:80 vulnerables/docker-environment-name`
<br>
The code may need an extra flag `--name=containerName` to properly direct the command


<br>
<br>


**The Poc Attack**
<br>
In a separate third terminal, you should run the specific commands shown in the docker website of vulnerabilities for the particular vulnerability you have chosen. Ensure that the target is the localhost. 
<br>
This will run the payload or exploit the vulnerability.
<br>
As the command executes, SysFlow will act as the accounter and log all activities. 


<br>
<br>

**Viewing the traces**
<br>
After SysFlow collects the traces, the track number for the trace should be stored in the dedicated directory set during the docker setup phase.
<br>
In order to view the results of the traces, run the following command and replaces <trace> with the assigned track number:
<br>
`docker run --rm -v /mnt/data:/mnt/data sysflowtelemetry/sysprint /mnt/data/<trace>`
<br>
<br>
![image](https://github.com/WangWNico/sf-lab/assets/51857894/68cf20c4-b2b7-4eb5-b2b6-72c6b9be9888)
<br>
Note: In the case that traces are unavailable, there may be issues related to the filter. Review the filter and make sure all proper datas are being caught.

<br>
<br>


**Side Notes**
* You may need to add sudo for some commands
* To view the SysFlow logs and the token, run the following command: `docker logs sfnb`
* Ensure that the docker server does not die when running the PoC attack
  * This can be prevented by adding the -z flag to make the server run in the background
* You can check the traces for SysFlow under `/data/rcos/` or whichever dedicated directory set during the environment setup
