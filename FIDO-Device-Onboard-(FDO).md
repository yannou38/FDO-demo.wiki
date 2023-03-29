
# In a Nutshell
FDO is a protocol that allows a device to establish a trusted connection with a service or platform; and permits the late binding of device credentials so that one manufactured device may onboard, without modification, to many different IOT platforms.

The protocol uses an ownership voucher, transferred between the different actors of the supply, from the manufacturer to the final user. At each transfer of ownership, the credentials (public key) of the new owner are added to the voucher, which is then signed by the previous owner. At on-boarding time, the device verifies the signatures of the voucher in sequence until it reaches the last one. Then, it challenges the service to prove ownership of the device by providing a proof of the last public key (done using the owner's private key). The device also provides a proof of the Device public key available in the voucher using its own private key to prove its identity to the service, using an Entity Attestation Token (EAT).

To provide the device with the address to its on-boarding service, the protocol uses a RendezVous server. The address to contact the RendezVous server is provided to the device at manufacturing. It can be an IP address or a DNS name. It is possible to have the device try multiple addresses until it can connect to a RendezServer.


# General description / purpose


Abstract from the FDO specification:

An automatic onboarding protocol for IoT devices. Permits late binding of device credentials, so that one manufactured device may onboard, without modification, to many different IOT platforms.


## Definitions
 **Onboarding** is the process by which a device establishes a trusted connection with a service or a platform.




# High level operation
![](images/storage/image2022-7-11_15-19-42.png)




# Key concept and terms

## Protocols
The standard defines 4 protocols:



|  _Device Initialize Protocol (DI)_  | DI | Insertion of FIDO Device Onboard credentials into device during the manufacturing process. | 
|  _Transfer Ownership Protocol 0 (TO0)_  | TO0 | FIDO Device Onboard Owner identifies itself to Rendezvous Server. Establishes the mapping of GUID to the Owner IP address. | 
|  _Transfer Ownership Protocol 1 (TO1)_  | TO1 | Device identifies itself to the Rendezvous Server. Obtains mapping to connect to the Owner’s IP address. | 
|  _Transfer Ownership Protocol 2 (TO2)_  | TO2 | Device contacts Owner. Establishes trust and then performs Ownership Transfer. | 

Note: DI is a non-normative protocol and is only provided by the specification as an example.

![](images/storage/fig-entities-interaction.png)


## Ownership voucher
The Ownership Voucher is a structured digital document that links the Manufacturer with the Owner. It is formed as a chain of signed public keys, each signature of a public key authorizing the possessor of the corresponding private key to take ownership of the Device or pass ownership through another link in the chain.





*****