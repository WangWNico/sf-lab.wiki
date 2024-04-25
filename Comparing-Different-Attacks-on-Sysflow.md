Open the LFOSSNA23.ipynb file in sfnb, instructions [here](https://github.com/WangWNico/sf-lab/wiki/How-to-use-sfnb).

Run until you get here
![Screenshot 2024-03-19 171744](https://github.com/WangWNico/sf-lab/assets/146199594/ea4ae5c9-59b3-4c7e-983c-a12cc2d6e7bb)

Where it says `apache = Graphlet('data/samples/shellshock.sf', defs=['policies/ttps.yaml'])`, you can replace `shellshock.sf` with different attacks from the samples folder and then run the code box to view how and where Sysflow identifies suspicious behaviors. 

### Shellshock.sf
![image](https://github.com/WangWNico/sf-lab/assets/146199594/e1c16c88-970f-484f-91da-a410790d040e)
The above image demonstrates how Sysflow recognizes the Shellshock attack. The Shellshock.sf vulnerability allows attackers to access sensitive information and private passwords. This can be seen in the graph above. Highlighted in red are adversary tactics, techniques, and procedures (TTPs), recorded in the mitre database for detecting malicious activity. For example, the first one labeled mitre:T1574 is recorded in the mitre database as [Hijack Execution Flow](https://attack.mitre.org/techniques/T1574/) and it is grouped with mitre:T1106 [Native API](https://attack.mitre.org/techniques/T1106/). The Native API functions may be hijacked and abused as a means of executing behaviors. The following 2 highlights are mitre:T1087 and its sub-technique, mitre:T1087.001, which are listed as [Account Discovery](https://attack.mitre.org/techniques/T1087/) and [Account Discovery: Local Account](https://attack.mitre.org/techniques/T1087/001/). In this example, shellshock was used to allow an adversary to get information on local user accounts. Sysflow doesn't just detail how the attack or exploit was ran, it also provides a list of countermeasures one could take:
<img width="1093" alt="shellshock mitigations" src="https://github.com/WangWNico/sf-lab/assets/123707631/6ff3fec1-dbd6-49fb-9bb1-91c37df5b533">
<img width="682" alt="shellshock defend" src="https://github.com/WangWNico/sf-lab/assets/123707631/dc284c26-e598-4d3f-8a6a-e98b5550100a">


### Apache.sf
![image](https://github.com/WangWNico/sf-lab/assets/146199594/a6eb4d47-b989-4d08-b0d2-62d201fdae52)
Apache.sf runs on Sysflow and the above image is the attack trace that is found. The Apache vulnerability and attack has the highest score possible, a 10/10 by the Common Vulnerability Scoring System. The attack works by including untrusted data in the logged message where an attacker can then establish a connection to a malicious server. The first red box is [Exploitation for Privilege Escalation](https://attack.mitre.org/techniques/T1068/), which describes when an adversary exploits vulnerabilities in a system to grant themselves higher permission levels, allowing them potential access to restricted information or commands and even taking over that system entirely. The next red box contains hijack execution flow and native API, which was also found in the previous shellshock graph. Here, the way the native API executed programs or commands was again hijacked, which could also lead to the unauthorized elevation of privilege mentioned earlier. 

### Tcp.sf
![image](https://github.com/WangWNico/sf-lab/assets/146199594/68230669-7394-4b1e-8558-0870b6c5ee00)
TCP stands for Transmission Control Protocol and tcp.sf is the execution of the attack to take advantage of TCP's vulnerability that allows remote attackers to terminate network sessions. In the trace above the attack is accessing the server and clients as the vulnerability allows them to do so.
