Open the LFOSSNA23.ipynb file in sfnb, instructions [here](https://github.com/WangWNico/sf-lab/wiki/How-to-use-sfnb).

Run until you get here
![Screenshot 2024-03-19 171744](https://github.com/WangWNico/sf-lab/assets/146199594/ea4ae5c9-59b3-4c7e-983c-a12cc2d6e7bb)

Where it says `apache = Graphlet('data/samples/shellshock.sf', defs=['policies/ttps.yaml'])`, you can replace `shellshock.sf` with different attacks from the samples folder and then run the code box to view how and where Sysflow identifies suspicious behaviors. 

### Shellshock.sf
![image](https://github.com/WangWNico/sf-lab/assets/146199594/e1c16c88-970f-484f-91da-a410790d040e)
The above image demonstrates how Sysflow recognizes the Shellshock attack. The Shellshock.sf vulnerability allows attackers to access sensitive information and private passwords. This can be seen in the graph above. 

### Apache.sf
![image](https://github.com/WangWNico/sf-lab/assets/146199594/a6eb4d47-b989-4d08-b0d2-62d201fdae52)
Apache.sf runs on Sysflow and the above image is the attack trace that is found. The Apache vulnerability and attack has the highest score possible, a 10/10 by the Common Vulnerability Scoring System. The attack works by including untrusted data in the logged message where an attacker can then establish a connection to a malicious server.

### Tcp.sf
![image](https://github.com/WangWNico/sf-lab/assets/146199594/68230669-7394-4b1e-8558-0870b6c5ee00)
TCP stands for Transmission Control Protocol and tcp.sf is the execution of the attack to take advantage of TCP's vulnerability that allows remote attackers to terminate network sessions. In the trace above the attack is accessing the server and clients as the vulnerability allows them to do so.
