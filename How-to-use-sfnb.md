The following command shows how to run sfnb.

`docker run --rm -d --name sfnb -p 8888:8888 sysflowtelemetry/sfnb`

To mount example notebooks and data files into Jupyter's work directory, git clone this repository locally, cd into it, and run:

**If on Linux, run:**\
`docker run --rm -d --name sfnb -v $(pwd)/pynb:/home/jovyan/work -p 8888:8888 sysflowtelemetry/sfnb`\
\
**Otherwise, if you are on Windows Powershell, run:**\
`docker run --rm -d --name sfnb -v ${pwd}/pynb:/home/jovyan/work -p 8888:8888 sysflowtelemetry/sfnb`

Then, open a web browser and point it to http://localhost:8888 (alternatively, the remote server name or IP where the notebook is hosted). To obtain the notebook authentication token, run  `docker logs sfnb`.

After running `docker logs sfnb` look for something like this in your terminal:
![image](https://github.com/WangWNico/sf-lab/assets/144490480/e7ea0f0c-ef5b-45bc-bac2-c3d5c67048e0)
Now see where it says token = : 
![image](https://github.com/WangWNico/sf-lab/assets/144490480/c9371c71-4a02-4452-a688-b15b45695ce7)

Copy the token after token = into the password or token text box on the browser.

Now you should be in a jupiter environment.