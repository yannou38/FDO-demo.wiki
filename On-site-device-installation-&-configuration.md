
### Client Owner
The client owner will get the extended ownership voucher, perform TO0 with the rendez-vous server and set the service information instructions to send to the device. The device will execute those instructions during TO2 (notably to install the final OS and the ETP Agent).

Note: the To0Scheduler component needs to be disabled to prevent the owner from triggering TO0 on its own.


```bash
#Perform TO0, using the UUID of the device the rendez-vous server should answer to with our information.
curl -D - --digest -u ${CLIENTOWNER_CREDS} -L -X GET "http://${CLIENTOWNER_IP}:8042/api/v1/to0/${UUID}"
#Set the instructions that the owner will send to the device during TO2
curl -D - --digest -u ${CLIENTOWNER_CREDS} -L -X POST "http://${CLIENTOWNER_IP}:8042/api/v1/owner/svi" -H 'Content-Type: text/plain' --data-raw '[{"exec" : ["ls","-la"] }]'
#Set the contact information the owner will put in the server when performing TO0. Usually, it point back to the client owner
curl -D - --digest -u ${CLIENTOWNER_CREDS} -L -X POST "http://${CLIENTOWNER_IP}:8042/api/v1/owner/redirect" -H 'Content-Type: text/plain' --data-raw '[["${CLIENTOWNER_IP}","owner.local",8042,3]] '
```



### Client Rendez-vous Server
The rendez-vous server doesn't do anything directly, but instead answer to the owner performing TO0 (storing the owner information, associated with a device UUID), and answer to the device performing TO1 with the matching owner information.




## TO1/TO2
Once the device get powered on, it will run TO1: trying to reach the rendezvous server and retrieve the owner contact instructions.

It will then run TO2: Trying to reach the owner. When contact get established, it will first verify the voucher, then it will exchange device information, retrieving a script to install the final OS, including the ETP Agent.

This script is located on a filer sever on the network, not specific in this demo, along with the necessary files to install the OS. This allow us to make a full OS in a closed network.



*****