**Description:**
VirtualBox cannot be installed for MacOs systems with M1 and M1 chips ARM models

**Solution:**
To resolve this issue, you need to download and install VMWare and an Ubuntu Desktop Image. Follow the steps below:

1. Visit the VMWare Virtual Machine download page, you will be required to make an account, this is important.
   Here: https://www.vmware.com/products/fusion/fusion-evaluation.html
2. Choose the appropriate package for your system architecture (ARM64, x86, or x64). Make sure you hit the Fusion 13 Pro 
   for macOS not the player unless you want to pay for the commercial license. 
3. Download the package and run the installer.
4. After opening VMWare, you'll be prompted for a license code. Click the "Get Free Commercial License" and you'll be taken to the homepage.
   Log in and you will be given a commercial license code to upload to the VMWare Software.
5. The next thing you will see is to upload a desktop image. To install the Ubuntu Desktop Image, you can find
   one here. This one is for 64-bit ARMV and AARCH archetypes - https://cdimage.ubuntu.com/jammy/daily-live/current/
   This installation will take you some time so be prepared to wait around 15 minutes.
5. Once the installation is complete, go back to VMWare upload the desktop image and click the play image when prompted to. 
   After, open the terminal and run DPKG to ensure Ubuntu is all good. 