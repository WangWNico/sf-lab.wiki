Entering the command terminal, run this:
`docker run --rm -d --name sfnb -p 8888:8888 sysflowtelemetry/sfnb`

This should run sfnb on your Mac device, after you're done with that you have to run this command in order for docker to run with the correct 

Currently, the docker image is only available for amd64 platform which is only possible to run on M2 processor through emulation. So you have to run this command to emulate Rosetta2. 

FIRST: Make sure you CD into your sf-labs directory or else the update won't work. 
This command is:
`softwareupdate --install-rosetta`
After you run this, you should get a successful download that looks like this
<img width="1231" alt="Screenshot 2024-03-12 at 5 29 47 PM" src="https://github.com/WangWNico/sf-lab/assets/149893605/466950ae-0133-4866-a0a0-90fbbfd6d49b">

After, you can run this command:
`docker run --rm -d --name sfnb -v $(pwd)/pynb:/home/jovyan/work -p 8888:8888 sysflowtelemetry/sfnb`

You'll see that you may get some warnings like I did, don't worry the update will take care of that just keep going as so and it should look something similar to this.
<img width="1071" alt="Screenshot 2024-03-12 at 5 33 37 PM" src="https://github.com/WangWNico/sf-lab/assets/149893605/0c5a9ad2-f2a5-4aa0-b919-fc95ec3652f6">

Then, open a web browser and point it to http://localhost:8888 (alternatively, the remote server name or IP where the notebook is hosted). To obtain the notebook authentication token, then run `docker logs sfnb`

After that you can copy your token here:
<img width="623" alt="Screenshot 2024-03-12 at 5 32 27 PM" src="https://github.com/WangWNico/sf-lab/assets/149893605/24a5f8ec-4fb6-4bc1-a5b6-fe59813474ac">

Once you copy that token you can provide to the localhost and you should be in your jupyter environment
