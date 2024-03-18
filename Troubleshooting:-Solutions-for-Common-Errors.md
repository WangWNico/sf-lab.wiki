### Error: VirtualBox Installation Error

**Description:**
VirtualBox cannot be installed because the Microsoft Visual C++ 2019 Redistributable Package is missing.

**Solution:**
To resolve this issue, you need to download and install the Microsoft Visual C++ 2019 Redistributable Package. Follow the steps below:

1. Visit the [Microsoft Visual C++ Redistributable download page](https://learn.microsoft.com/en-US/cpp/windows/latest-supported-vc-redist?view=msvc-170).
2. Choose the appropriate package for your system architecture (ARM64, x86, or x64). For Windows, download and install both x86 and x64
3. Download the package and run the installer.
4. Follow the installation instructions provided by the installer.
5. Once the installation is complete, retry running VirtualBox.

### ERROR: failed to solve: failed to read dockerfile: open Dockerfile: no such file or directory

**Description:**
Docker can not find the Dockerfile in a given directory.

**Solutions**
1. Make sure current terminal directory is same as Dockerfile directory.
2. If Dockerfile has .txt or similar extension and you can not manually remove it, run `ren Dockerfile.txt Dockerfile` in the terminal

### Error: username is not in the sudoers file. This incident will be reported.

**Description:**
Cannot use the "sudo" command in the Linux terminal because the user is not permitted to perform administrative tasks.

**Solution:**
To resolve this issue, you need to edit the system's sudoers file and add the user's username to it. Follow the steps below:

Note: This should only be done if you have legitimate control over your system since this is by default a security measure.

1. Go to your Linux terminal and make sure you're in your home directory (you can just type `cd` by itself and press `enter` and you will be there).
2. Now, type in the command `su root` and press `enter`. Then type in the `root password` and press `enter`. This will grant you permission to work as the root and allow you to change permissions, remove any or all files, remove or install software, create, remove, and alter file systems, and other administrative tasks.
3. Once you're in, your command line should begin with a `#` not a `$` anymore. Now type in `nano /etc/sudoers` and press `enter`. This will bring you to the sudoers file that will allow you to give the user permission to use sudo. 
4. Then, go all the way down until you see `# User privilege specification`, and under that you will see `root ALL=(ALL:ALL) ALL`. Under root, you will add the `user's username followed by a space` and then `ALL=(ALL:ALL) ALL`. After making this change you will save these changes by pressing `CTRL+X` to exit, `Y` to save, and `enter` to modify the original sudoers file and use the one you just edited.
5. Now we will require you to go back to the home directory and type in the command `su root` and the `root password` to let you work as root once again.
6. To make sure the username was successfully added, we need to type in the command `cat /etc/sudoers` and go all the way down to `root ALL=(ALL:ALL) ALL`, and the username should be there under root followed by `ALL=(ALL:ALL) ALL`.
7. To go back to the home directory you can type in `exit` and press enter.
8. Finally, you can now try to use the sudo command and it should grant you access.

### Empty Jupyter Notebook
**Description:**
After typing in the token, the Jupyter Notebook is empty.

**Solution:**
If on Windows PowerShell the command should be `docker run --rm -d --name sfnb -v ${pwd}/pynb:/home/jovyan/work -p 8888:8888 sysflowtelemetry/sfnb` instead of `docker run --rm -d --name sfnb -v $(pwd)/pynb:/home/jovyan/work -p 8888:8888 sysflowtelemetry/sfnb` where the only difference is the brackets around pwd.

### Error: Empty Jupyter Notebook for Mac
**Description:**
On Mac, after inputting the token, the jupyter environment is empty.

**Solution:**
After you have copied the repository, you have you Cd in to the sf-labs directory and emulate rosetta2. The comamnd is `softwareupdate --install-rosetta` After that continue as normal. More in depth steps in the wiki, [here](https://github.com/WangWNico/sf-lab/wiki/How-to-use-sfnb-for-Apple-Silicon-Chips)