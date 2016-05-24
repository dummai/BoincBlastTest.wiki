# Setting up BOINC server (as a VM image)

1. Download and install Oracle VM VirtualBox or other software that can run '.vdi' file onto a computer assigned to be the project server. (https://www.virtualbox.org/). Instructions for VirtualBox installation is [here.](https://www.virtualbox.org/wiki/Documentation)

2. Download a VM image pre-installed with BOINC server from [here.](https://boinc.berkeley.edu/dl/debian-7-boinc-server-140412.7z)

3. Set up a VM image as described in [instructions](https://www.virtualbox.org/wiki/Documentation). 
  * Network adaptor for the BOINC server VM should be "Bridged Adaptor" to assign a new and independent IP address to the VM.
  * The VM image may be stored in and loaded directly from a portable data storage device (e.g. External HDD, USB flash drive). This will facilitate a server configuration and data retrieval if the project server computer can be intermittently accessed.

4. Start the VM in VirtualBox. Use username 'boincadm' and password 'boincadmpw' to login (change password as soon as possible).

5. Setting IP address as 'static' is recommended if the server is needed to be disconnected and reconnected regularly. Otherwise, the IP address of the server might be changed, and the project must be recreated. Instructions of setting 'static' IP address is [here](https://github.com/dummai/BoincBlastTest/wiki/Setting-static-IP-address).
