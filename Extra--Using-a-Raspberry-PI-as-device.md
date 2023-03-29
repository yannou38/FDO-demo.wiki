There are two ways to use a raspberry pi as a device: Building a FDO Agent image on it and running it as with a device VM, or using a SDK built in C.


### Setting up the environment
I used VirtualBox to create some VMs running the various FDO services (one manufacturer, two owners, one rdv server). I used Ubuntu, then installed the services along with openssh and net-tools (one to be able to remote on the hosts, the other for easier access to network information). In VirtualBox, set them in bridged mode.

Once you installed the services, check that services IPs are correct (things to look at : manufacturer service.yml → rendezvous info, rendezvous info → subject names, demoscript → edit IPs there using the output of ifconfig on each VM)


### Using the FDO Agent image (Java)
you can find specially made image (i tried 2 RPI, the RPI 2 model B, run on armv7, the RPI 4 on armv8) in the Install folder, search for the FDO agent matching your architecture.

run FDO Agent once, it should do DI


```bash
docker run --mount source=fdovolume,target=/persist fdodevice:armv7
```
run the demoscript to handle the ownership voucher part, and run preconfiguration with it to configure the owner.


```bash
./demoscript.sh -p -o -r
```
run the FDO Agent again, it should finish TO2


```bash
docker run --mount source=fdovolume,target=/persist fdodevice:armv7
```

### Using the C SDK
I also did a test using [this repository](https://github.com/secure-device-onboard/client-sdk-fidoiot) 

install a fresh raspbian  **64** bit install (the client won't build on 32 bit), update it 


```bash
sudo apt update && sudo apt upgrade
```
then follow the [instructions in docs/linux.md](https://github.com/secure-device-onboard/client-sdk-fidoiot/blob/master/docs/linux.md) to build everything needed.

then set the instruction for the manufacturer IP in order to perform DI, and launch the sdk to do DI


```bash
echo -n http://${MANUFACTURER_IP}:8039 > data/manufacturer_addr.bin
./build/linux-client
```
Then  **EDIT** demoscript to replace SECP256R1 by SECP384R1 (the sdk don't use the same security by default than the java so we need to adapt the script)

run the demoscript to handle the ownership voucher part, and run preconfiguration with it to configure the owner then perform TO0


```bash
./demoscript.sh -p -o -r
```
run the client sdk again to perform TO1 & TO2


```bash
./build/linux-client
```

### Notes :
Be wary of any firewalls that could prevent the machines to communicate, ensure the communication is both ways by pinging from the RPI to the VMs and from the VMs to the RPI. It would be a good idea to run some ssh from the host running the demoscript to each machine to register the ssh keys and ensure that connection is working.

Edit demoscript.sh to change/remove the service instructions in the -p part of the code, as the install_os script will not work on this architecture.

The FDO Agent image should be downloaded on the RPI and built on it directly. You will need to download docker on the RPI, for this run those commands


```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```
Also, for some reason the voucher was sometimes not storing itself properly in the VOUCHER and EXTENDED_VOUCHER variable so if you have troubles running the script it might be a good idea to run the instructions manually and paste the voucher in the command instead of using the variable.



*****