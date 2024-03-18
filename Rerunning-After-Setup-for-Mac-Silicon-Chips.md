The Mac Set up is a bit weird once you close the environment. 

After you close it and try to re-enter the environment you may be greeted with errors, its best to close out the old images on docker and reset. You can do this on the docker app. 

You can find it in the containers section on the top left.
<img width="1440" alt="Screenshot 2024-03-17 at 8 02 43 PM" src="https://github.com/WangWNico/sf-lab/assets/149893605/0b13c345-473c-4082-9226-7845fa26fc8a">

Just hit the trashcan icon and it'll bring up the option to delete. Once you do that be sure to delete the old image too. Click on images and hit the trashcan for that one too.  
<img width="1440" alt="Screenshot 2024-03-17 at 8 04 35 PM" src="https://github.com/WangWNico/sf-lab/assets/149893605/b74f7433-c678-43eb-bb0f-80f1c7a42676">

Once you do that, exit any previous activities in your terminal. 
You should still have sf-labs installed on your machine if you run the `ls` command and you should see it. Cd into the sf-labs `cd sf-labs` and then you have to emulate rosetta2 again, so run the aforementioned command again, `softwareupdate --install-rosetta ` 
<img width="1207" alt="Screenshot 2024-03-17 at 8 23 11 PM" src="https://github.com/WangWNico/sf-lab/assets/149893605/1cdf9057-0824-4305-9ca6-f1cec5128370">

After you're done with that you can run the command `sf-lab % docker run --rm -d --name sfnb -v $(pwd)/pynb:/home/jovyan/work -p 8888:8888 sysflowtelemetry/sfnb` this will take a couple of seconds to fully install everything. You might get this warning still but it will be fine the rosetta2 emulation will handle that. 
<img width="1089" alt="Screenshot 2024-03-17 at 8 26 31 PM" src="https://github.com/WangWNico/sf-lab/assets/149893605/6fa17dc4-7932-4a7f-a790-d80c9e3b9722">

After that continue with our final step, you run `docker logs sfnb`
HOWEVER, do note you might come across this:
<img width="480" alt="Screenshot 2024-03-17 at 8 31 59 PM" src="https://github.com/WangWNico/sf-lab/assets/149893605/520dd0ed-10f3-4af1-9fba-dc6ab96c6181">

This is fine, just rerun the command `docker logs sfnb` and you'll get your token
<img width="1310" alt="Screenshot 2024-03-17 at 8 32 56 PM" src="https://github.com/WangWNico/sf-lab/assets/149893605/732e7df5-fca9-41f4-9a65-20b760095f3c">

From there, just go back to http://localhost:8888/ and from there you're all solid

*** Note there are other ways to re-enter the environment but this is the one I found that was quick and worked everytime ***



