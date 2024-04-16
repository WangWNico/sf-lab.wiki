Open the LFOSSNA23.ipynb file in sfnb, instructions [here](https://github.com/WangWNico/sf-lab/wiki/How-to-use-sfnb).

Run until you get here
![Screenshot 2024-03-19 171744](https://github.com/WangWNico/sf-lab/assets/146199594/ea4ae5c9-59b3-4c7e-983c-a12cc2d6e7bb)

Where it says `apache = Graphlet('data/samples/shellshock.sf', defs=['policies/ttps.yaml'])`, you can replace `shellshock.sf` with different attacks from the samples folder and then run the code box to view how and where Sysflow identifies suspicious behaviors. 

### Shellshock.sf
![image](https://github.com/WangWNico/sf-lab/assets/146199594/e1c16c88-970f-484f-91da-a410790d040e)
The above image demonstrates how Sysflow recognizes the Shellshock attack. Shellshock.sf 

Highlighted in red are adversary tactics, techniques, and procedures (TTPs), recorded in the mitre database for detecting malicious activity.
For example, the first one labeled mitre:T1574 is recorded in the mitre database as [Hijack Execution Flow](https://attack.mitre.org/techniques/T1574/) and it is grouped with mitre:T1106 [Native API](https://attack.mitre.org/techniques/T1106/). The Native API functions may be hijacked and abused as a means of executing behaviors. The following 2 highlights are mitre:T1087 and its sub-technique, mitre:T1087.001, which are listed as [Account Discovery](https://attack.mitre.org/techniques/T1087/) and [Account Discovery: Local Account](https://attack.mitre.org/techniques/T1087/001/). In this example, shellshock was used to allow an adversary to get information on local user accounts.