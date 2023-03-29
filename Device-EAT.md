
# Description
In FDO, the Device uses EAT (Entity Attestation Token) mechanism to authenticate itself to servers. EAT is a standard used in IoT to recognize device at enrollment. EAT is based on asymmetric cryptography to trust claims declared by an entity.


# Working
![](images/storage/Capture.PNG)

The Entity generates key  pair at manufacturing. The private key never leaves the Device and the public key is export to Entity Manufacturer. When the Entity connects to the Relying Party, it receives a nonce (Random data) and it responds with some claims and nonce. This response is signed by Entity private key. The Relying Party gets the Entity's public key from the Entity Manufacturer by undefined means. It verifies that the claims are produced by Entity without modification.


## Claims
Claims are info about the Entity. such as ID, software version, hardware info.


## Nonce
Nonce is used to protect EAT against reply attack. Thanks to the Nonce, the data to sign changed each time, so that signature is different each time.




# EAT and FDO
FDO uses EAT to authenticate the Device to the Rendezvous and the Onboarding servers:


* The FDO Device is the EAT Entity.
* The FDO Manufacturer server is the EAT Entity Manufacturer.
* The FDO Onbording and Rendezvous servers are the EAT Relying Parties.

The servers check the private key and the certificate used to sign EAT Token (TO1.ProveToRV and TO2.ProveDevice). This certificate must be trusted with association of Server's CA store and Ownership Voucher's Device certificate chain (OwnershipVoucher.OVDeviceCertChainOrNull).



*****