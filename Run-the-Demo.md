In the cloned repository, run the script to start all the VMs services.


```bash
./runEnv.sh
```
Then run the script that will automatically run the whole onboarding process.


```bash
./demoScript.sh -f
```


Here the steps that will be performed by the demo:


1. Create a new "device" VM in the factory network.
1. The device get provisioned by the PXE server with a minimal OS and a FDO image.
1. The device boot, perform TO0 then shutdown.
1. The factory owner retrieve the ownership voucher from the manufacturer.
1. The client owner retrieve the extended ownership voucher from the factory owner.
1. The device network is switched over to the client network.
1. The device boot a second time, perform TO1, TO2, retrieve a script to install the final OS during TO2, then execute this script to install the Final OS with the ETP Agent. 



*****