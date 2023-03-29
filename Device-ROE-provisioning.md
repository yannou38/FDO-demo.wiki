

The PXE Server Provision a device without OS with a minimal one (uos) along with a docker image containing the FDO agent.

Three directories are important in this VM :  


* Edge-Software-Provisioner is the PXE server.


* FDOAgentImageAlpine  is the directory containing the dockerfile to build the FDO agent image.
* uosBuilder is the directory containing the dockerfiles to build the minimal OS that will be used both as live OS then minimal OS (more on that later).

In detail, this is what happens when a device boot on the network of the PXE server:


1. The PXE server deliver the boot file (./Edge-Software-Provisioner/data/srv/tftp/pxelinux.cfg_legacy/default). In this boot file an entry is automatically selected, providing a vmlinuz, initrd to the device in order to boot a live OS, and pass some kernel arguments around.
1. The device launch this live OS, then look at the kernel parameters. It will then retrieve a bootstrap script (./Edge-Software-Provisioner/data/usr/share/nginx/html/profile/UOS_FDO/bootstrap.sh) and run it. This script format the device hard drive, install the vmlinuz and initrd with a boot file (./Edge-Software-Provisioner/data/usr/share/nginx/html/profile/UOS_FDO/files/extlinux.conf) and an archive of the FDO agent image ./Edge-Software-Provisioner/data/usr/share/nginx/html/profile/UOS_FDO/files/fdodevice.tar.gz). The device then reboot.
1. The device launch again, this time loading the minimal OS. The kernel parameters are now different, so the minimal OS will execute a bootstrap script that was ignored until now (./uosBuilder/dockerfiles/uos/bash/bootstrap). This script will run the FDO Agent Image to perform DI, then shutdown. Later, when it will boot in the client network, it will try to perform TO1 and TO2. If at any point it retrieved a script named installOS from the FDO Agent, it will run that script.



*****