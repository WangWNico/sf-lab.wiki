A closer look into MITRE ATT&CK Tree Graphs:
For a more in-depth view of how sysflow and MITRE ATT&CK's work together, lets look at an example:
<img width="618" alt="image" src="https://github.com/WangWNico/sf-lab/assets/16072242/095f36d8-1ddd-4760-9a9b-90c9585270ba">

Say we pass into the graphlet, a shellshock.sf trace to see how SysFlow behaves:

<img width="242" alt="image" src="https://github.com/WangWNico/sf-lab/assets/16072242/7c6724ca-c51d-4ad6-87da-04b8318b51b7">

Here we can see the Apache webserver which is operated in CGI mode (Common Gateway Interface), which means that Apache is configured to execute scripts or programs dynamically in response to a client requests.

<img width="405" alt="image" src="https://github.com/WangWNico/sf-lab/assets/16072242/21a3ff8f-80fb-4908-b1bf-212ddef8b4c4">

Here we can see the EXEC that occurs from the vulnerable CGI mode, therefore, letting the attacker inject an HTTP variable and dupe the process into calling an interactive shell. We can see the red node, which shows that it is malicious or a threat to the system, this particular node has a lot of data encoded into it.

<img width="242" alt="image" src="https://github.com/WangWNico/sf-lab/assets/16072242/45167dec-6424-46c6-b02e-95611673b5aa">

From left to right, we can see the user, the user ID, the group, the group ID, and the TTY.
From further following this graph we can see that the attacker from the reverse shell, calls a cat (LINUX command to read a file) to reveal valuable information such as the user password:

<img width="464" alt="image" src="https://github.com/WangWNico/sf-lab/assets/16072242/025a8a10-5a9e-4c48-a4bb-5e54affa2a70">

Sysflow can further go in depth into the graphlet and go look at environment variables given the example here. Here is the CGI binary that is being injected with the malicious payload. If you look further into detail you can see the depths of how this malicious stunt was carried out:

<img width="790" alt="image" src="https://github.com/WangWNico/sf-lab/assets/16072242/76c1b870-c164-4e82-8c69-d423027449ec">

This is just one example of how SysFlow and MITRE ATT&CK tree graphs can aid in being able to defend our company or product to malicious threats.


# Components of a MITRE ATT&CK Tree:
## Tactics:
If you were to go to the highest level, the tree would be organized into tactics, which represents the overarching objectives that attacker aims to achieve during an attack. Each tactic serves as a category under which related techniques are grouped.
## Techniques:
Techniques are the specific methods or procedures that adversaries use to accomplish their tactical objectives. Each technique is grouped under their respective tactics.
## Sub-Techniques:
Sub-techniques provide additional detail to techniques. They usually represent variations or specific implementations of techniques. Sub-techniques are grouped under their parent techniques.
# Visualization:
The MITRE ATT&CK tree is usually visualized as an interactive navigational interface and consists of expandable, or collapsible, nodes representing tactics, techniques, and sub-techniques. Any user can navigate through the tree structure by expanding nodes to reveal their child nodes (techniques or sub-techniques) and collapsing them to hide any details that are not needed.

# Expandable/Collapsible Nodes:
Nodes representing tactics, techniques, and sub-techniques are expandable and collapsible. Clicking on a node expands it to reveal its child nodes and clicking again collapses it to hide the details.
## Usage:
MITRE ATT&CK trees are used for various purposes in cybersecurity, including:
Analysis and Research: Researchers and analysts use the tree to explore and analyze adversary behaviors and tactics in detail.\
Threat Intelligence: Threat intelligence teams leverage the tree to map observed cyber threats and attacks to specific tactics and techniques.\
Defensive Strategy: Security practitioners use the tree to develop defensive strategies, including threat detection, prevention, and response, based on known adversary tactics and techniques.\
Training and Education: Cybersecurity professionals and organizations use the tree for training and educational purposes to enhance their understanding of adversary behaviors and improve their defensive capabilities.