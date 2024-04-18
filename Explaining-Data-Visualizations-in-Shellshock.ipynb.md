Shellshock.ipynb can be viewed [here](https://github.com/WangWNico/sf-lab/blob/main/pynb/ShellShock.ipynb). 

**Trace Visualization**
![image](https://github.com/WangWNico/sf-lab/assets/146199594/34d4a901-19e6-4f38-ae23-c537363869d2)
The above image represents the trace of the Shellshock.sf attack on Sysflow. This visualization is helpful as it allows Sysflow users to see the depth of the attack and the areas that have been compromised. When viewing on Jupyter Lab users can zoom in to view specific information on what information was accessed by the attacker.

**Alternate Trace Visualization**
![image](https://github.com/WangWNico/sf-lab/assets/146199594/3c82f2d3-5b5a-4f93-bce8-5b6d0ad43457)
This visualization allows users to see what area of data and infrastructure have been impacted in a more compressed visual. If you drag your mouse over certain areas you can also see a more detailed description of what elements have been compromised.

**Parent and Child Visualization**
![image](https://github.com/WangWNico/sf-lab/assets/146199594/c87a91de-9608-478b-a657-43378722b09e)
The above visualization shows what areas were accessed by the attacker and how access to parents nodes that represent processes allow for unauthorized access to respective child nodes. As is seen in the analytic above, access to /usr/sbin/apache2 causes its many sub-processes to be vulnerable as well.
