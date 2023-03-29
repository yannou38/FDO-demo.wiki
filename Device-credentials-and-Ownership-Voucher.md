


### Manufacturer
The manufacturer is contacted by the device performing DI, and provide it with credentials while saving that same information. Later, it can give this information to an owner, and use an owner certificate and this information to generate an ownership voucher.

The most important REST API calls are here:


```bash
#Retrieve device information that performed DI. result is a JSON Array of JSON Object
curl -D - --digest -u ${MANUFACTURER_CREDS} -L -X GET "http://${MANUFACTURER_IP}:8039/api/v1/deviceinfo/100000"
#Sample result : [{"serial_no":"BC1EB342","timestamp":"2022-07-06 10:34:00.98","uuid":"7e7019b8-112d-4ef0-a03d-d60bc69c5ce7","alias":"SECP256R1"}]

#Generate an ownership voucher using owner certificate and device serial number
curl -D - --digest -u ${MANUFACTURER_CREDS} -L -X POST "http://${MANUFACTURER_IP}:8039/api/v1/mfg/vouchers/${SERIAL_NO}" -H 'Content-Type: text/plain' --data-raw $CERTIFICATE"

#Set the rendez-vous information that will be set in the device during DI, so the device know who to contact for TO1
curl -D - --digest -u ${MANUFACTURER_CREDS} -L -X POST "http://${MANUFACTURER_IP}:8039/api/v1/rvinfo" -H 'Content-Type: text/plain' --data-raw "[[[2, "${RENDEZVOUS_IP}"], [3,8040], [12, 1], [2, "${RENDEZVOUS_IP}"], [4, 8041]] ]"
```

### Factory Owner
The Factory owner perform the steps necessary to generate an ownership voucher for a device that performed DI, and will store this voucher.

Note: the To0Scheduler component needs to be disabled to prevent the owner from triggering TO0 on its own.

The most important REST API calls are here:


```bash
#Return a certificate from the owner for a device having this alias
curl -D - --digest -u ${FACTORYOWNER_CREDS} -L -X GET "http://${FACTORYOWNER_IP}:8042/api/v1/certificate?alias=SECP256R1" -H 'Content-Type: text/plain'
#Store an ownership voucher
curl -D - --digest -u ${FACTORYOWNER_CREDS} -L -X POST "http://${FACTORYOWNER_IP}:8042/api/v1/owner/vouchers" -H 'Content-Type: text/plain' --data-raw "$VOUCHER"
```




*****
