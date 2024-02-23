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