**Meeting 1**
<br>
https://ibm.webex.com/recordingservice/sites/ibm/recording/playback/8c2218d4ace5103cafdfaaf3ebc9ab5b
<br>
Password: iJdFpBe7
<br>
Content: Demo of how the red team and blue team should operate, including the setup for Docker and Jupyter
Note: this was the only recorded meeting.

2/09/2024

So, a reasonable team organization would be: 

team lead, responsible for planning tasks, tracking and summarizing progress, setting up and moderating meetings, etc. (you can even play rotations)
data collection (red team) (responsible for running attack scenarios on Linux VM and collecting SysFlow traces)
data analytics and visualization (blue team) (responsible for developing analytics and visualization for threat hunting, to show how you can quickly uncover the attacks recorded by the data collection team)

The red and blue teams should dovetail; the blue team has to quickly analyze and provide feedback on the quality of the data the red team generates. The teams should sync often and plan what attacks to execute based on the observability capabilities (of SysFlow) and analytics that you want to demonstrate at the end. So, while the red team gets things set up (there is a learning curve), the blue team can work on the existing attacks available in sf-labs to learn the programmatic APIs (there is a learning curve) and the teams can discuss together what candidate attack scenarios from vulnhub you would like to run. I can help you select those once you have a shortlist. To do this, you need to have an understanding of what SysFlow captures. The Collab notebook from our OSSNA talk is a great place to start.

2/13/2024

Btw, if you are interested in learning more about cybersecurity terminology, there is a lot of good material online. For example, the U.S. NIST defines Red/Blue teams in their glossary: https://csrc.nist.gov/glossary/term/red_team_blue_team_approach
Some folks even like to define a 3rd class, called the purple team 🙂 
https://www.crowdstrike.com/cybersecurity-101/red-team-vs-blue-team/

2/27/2024

Hey Folks, just some of the commands we used today!  For the Blue team:
Make sure to download the repo:  git clone https://github.com/sysflow-telemetry/sf-lab
cd into the sf-lab directory.  But NOT into the pynb directory.   On windows the command is. Folks on windows should use powershell to do this:

docker run --rm -d --name sfnb -v ${pwd}/pynb:/home/jovyan/work -p 8888:8888 sysflowtelemetry/sfnb

on Linux:

docker run --rm -d --name sfnb -v $(pwd)/pynb:/home/jovyan/work -p 8888:8888 sysflowtelemetry/sfnb


