To transfer the Ownership Voucher, it's necessary for the factory owner and client owner to communicate.


```bash
#Get the certificate of the client owner
CLIENTOWNER_CERTIFICATE=$(curl -D - --digest -u ${CLIENTOWNER_CREDS} -L -X GET "http://${CLIENTOWNER_IP}:8042/api/v1/certificate?alias=SECP256R1" -H 'Content-Type: text/plain' | grep -zo "\-\-\-\-\-.*\-\-\-\-\-")
#Give that certificate to the factory owner along with the device UUID to get an extended voucher
EXTENDED_VOUCHER=$(curl -D - --digest -u ${FACTORYOWNER_CREDS} -L -X POST "http://${FACTORYOWNER_IP}:8042/api/v1/resell/${UUID}" -H 'Content-Type: text/plain' --data-raw "$CLIENTOWNER_CERTIFICATE" | grep -zo "\-\-\-\-\-.*\-\-\-\-\-")
#Insert that voucher in the client owner database
curl -D - --digest -u ${CLIENTOWNER_CREDS} -L -X POST "http://${CLIENTOWNER_IP}:8042/api/v1/owner/vouchers" -H 'Content-Type: text/plain' --data-raw "$EXTENDED_VOUCHER"
```


We noted that in a real life scenario, we would like to set up a central "owner" of all products that get out of factories and that provide a public access for ownership vouchers extension, to isolate the factories from the clients. This owner should obviously never perform any TO0.



*****