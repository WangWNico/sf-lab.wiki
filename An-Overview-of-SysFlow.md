## A simplified overview of SysFlow:

<img width="360" alt="image" src="https://github.com/WangWNico/sf-lab/assets/16072242/30853dd9-b7a0-48a3-b46e-c4c7e716a9b6">\
Understanding a computer system is a bit like trying to suck a big grapefruit through a thin straw. We have two options: make the straw bigger or make the grapefruit smaller. In this case, we want to make the grapefruit smaller, which means simplifying the complex stuff in the computer system.

SysFlow is a special way of organizing information that helps us see how programs are interacting with the computer system. SysFlow is used along with "behavioral graphlets," which are small diagrams that show us more detailed information about what's happening. 

With all this information, we can do interesting things like tagging certain behaviors or using machine learning to learn more about how the computer system works. Consequently, we're able to get useful data out, such as alerts and info about what's happening in the computer system.

<img width="505" alt="image" src="https://github.com/WangWNico/sf-lab/assets/16072242/b00db12c-a051-4f21-af6d-34733ef0568b">\
Here we can see we have a file entity, process entity, as well as a container entity.

<b>File Entity:</b> Documents, programs, or data stored on a computer. Sysflow keeps an eye on which files are being accessed, read, or modified by processes. 

<b>Process Entity:</b> These are the running programs on the computer. Sysflow tracks various events related to processes, such as when a new process is started, when it ends, or when it performs certain actions like opening files or connecting to the internet. 

<b>Container Entity:</b> Containers are like virtual environments that hold specific sets of processes and files. Sysflow helps monitor what's happening inside these containers, which is crucial for managing software applications efficiently. 

Here are activities that can be run within SysFlow:

<b>Process Events and Flows:</b> These events and flows capture information about the behavior of processes, like how many threads they create or exit over time.

<b>File Flows:</b> This tracks the activity related to files, such as the number of files being accessed or modified by processes.

<b>File Events:</b> These are specific moments in time when something significant happens to a file, like when it's deleted or moved.

<b>Network Flows and Events:</b> Sysflow also monitors network activity, keeping tabs on data going in and out of the computer.

The object relational format helps organize more complex data which could be related to system events, processes, files, and more, into a structured format. As a result making it easier to manage and analyze the data efficiently.

<img width="1020" alt="Screenshot 2024-04-24 at 11 46 59 PM" src="https://github.com/WangWNico/sf-lab/assets/123707631/02fea66b-e8e9-491f-9191-1601322803ed">
Here is a graph demonstrating the role Sysflow plays in the conflict between an attacker and a threat hunter. Here, the attacker may send phishing emails to employees to try to steal sensitive information, hack into and compromise servers, or use social media to glean information employees were supposed to keep secret about their habits or company. In this graph, sysflow interacts with ELK, which stands for: Elasticsearch: A distributed, RESTful search and analytics engine designed for horizontal scalability, reliability, and real-time search.
Logstash: A data processing pipeline that ingests data from multiple sources, transforms it, and then sends it to a "stash" like Elasticsearch.
Kibana: A data visualization dashboard for Elasticsearch. It allows users to interact with data stored in Elasticsearch and to create dynamic dashboards and reports. Syflow is used to capture system events, such as process execution, file access, and network activity, to provide visibility into system behavior and security incidents. Integrating Sysflow with the ELK stack enables organizations to efficiently store, analyze, and visualize this telemetry data, which can reveal attacks from adversaries as well as provide suggestions for countermeasures from the MITRE ATT&CK® database.