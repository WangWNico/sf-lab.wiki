## Installation:
Use pip3 to install the package sysflow-tools: https://pypi.org/project/sysflow-tools/

# About the Package: 
### Components:
sysprint: A command-line tool for reading and converting SysFlow traces into human-readable formats like JSON and CSV.
sysflow library: A Python library for data exploration and analytics with SysFlow, supporting Pandas dataframes and a native query language (sfql).
### Functionality:
Supports reading traces from local disk and S3-compliant object stores.
### APIs:
Provides programmatic APIs for SysFlow data access.
How to Use sysprint:
Run sysprint with trace files located in /mnt/data on the host.\
```sysprint /mnt/data/<trace>```\
For help and advanced options:\
```sysprint -h```
SysFlow Data Format:
Sysflow can abstract system event information to describe process behaviors and their relationships.
Sysflow is compact but still can provide broader visibility into container clouds.
## Sub-Projects in SysFlow:
sf-apis: Provides schemas and programmatic APIs in various languages.\
sf-collector: Monitors and collects system call data.\
sf-processor: Offers a policy engine for event processing, enrichment, and alert generation.\
sf-exporter: Bridges SysFlow data to S3-compliant storage systems.\
sf-deployments: Contains deployment packages for Docker, Helm, and OpenShift.\
sysflow: Documentation repository and issue tracker for the SysFlow framework.\