
# Description
The Ownership Voucher is the main element used FDO to authenticate stockholder. This is a document signed by all owners each time it is transferred. The previous owner signs the next owner public key to approve transfer.


## Specification
[FIDO Device Onboard Specification 1.1 (fidoalliance.org) - The Ownership Voucher](https://fidoalliance.org/specs/FDO/FIDO-Device-Onboard-PS-v1.1-20220419/FIDO-Device-Onboard-PS-v1.1-20220419.html#OVIntro)


## Structure

```
;; Ownership Voucher top level structure
OwnershipVoucher = [
    OVProtVer:      protver,           ;; protocol version
    OVHeaderTag:    bstr .cbor OVHeader,
    OVHeaderHMac:   HMac,              ;; hmac[DCHmacSecret, OVHeader]
    OVDevCertChain: OVDevCertChainOrNull,
    OVEntryArray:   OVEntries
]

;; Ownership Voucher header, also used in TO1 protocol
OVHeader = [
    OVHProtVer:        protver,        ;; protocol version
    OVGuid:            Guid,           ;; guid
    OVRVInfo:          RendezvousInfo, ;; rendezvous instructions
    OVDeviceInfo:      tstr,           ;; DeviceInfo
    OVPubKey:          PublicKey,      ;; mfg public key
    OVDevCertChainHash:OVDevCertChainHashOrNull
]

;; Device certificate chain
;; use null for Intel® EPID.
OVDevCertChainOrNull     = X5CHAIN / null  ;; CBOR null for Intel® EPID device key

;; Hash of Device certificate chain
;; use null for Intel® EPID
OVDevCertChainHashOrNull = Hash / null       ;; CBOR null for Intel® EPID device key

;; Ownership voucher entries array
OVEntries = [ * OVEntry ]

;; ...each entry is a COSE Sign1 object with a payload
OVEntry = CoseSignature
$COSEProtectedHeaders //= (
    1: OVSignType
)
$COSEPayloads /= (
    OVEntryPayload
)
;; ... each payload contains the hash of the previous entry
;; and the signature of the public key to verify the next signature
;; (or the Owner, in the last entry).
OVEntryPayload = [
    OVEHashPrevEntry: Hash,
    OVEHashHdrInfo:   Hash,  ;; hash[GUID||DeviceInfo] in header
    OVEExtra:         null / bstr .cbor OVEExtraInfo
    OVEPubKey:        PublicKey
]

OVEExtraInfo = { * OVEExtraInfoType: bstr }
OVEExtraInfoType = int

;;OVSignType = Supporting COSE signature types
```

# Use example
![](images/storage/ownership-voucher-chain.png)

This next section details Ownership Voucher use in an example:


* The Manufacturer signs the Device GUID, some Device info and the next owner public key.
* The Manufacturer sends the Ownership Voucher header to the Device. The Device generates a secret and hashes the header with HMAC using this secret. It stores secret and sends HMAC output to the Manufacturer.
* The Manufacturer adds HMAC result to the initial Ownership Voucher.
* The last public key's owner is the current Device Owner.
* If current Device Owner sells the Device to another, he signs same GUID, same Device info and next owner public key. (In next picture, Manufacturer A sells the Device to Distributor B who sells it to Retailer C who sells it to Owner D).
* The last Owner (Owner D in our example) puts the Ownership Voucher and his private key into the Onboarding server.
* When the Device boots up and contacts the Onboarding server, he gets the Ownership Voucher info and begin to inspect it:
    * The Onboarding server sends the Ownership Voucher's header and HMAC output to the Device. The Device computes header HMAC with secret.
    * If computed HMAC is same as received HMAC, header is not modified, then GUID and first public key can be trusted.
    * The Device computes the Ownership Voucher first public key fingerprint.
    * It compares computed fingerprint to store fingerprint stored by manufacturer at first step. If fingerprints are same, the Device can trust this public key sign.
    * The Device verifies first Ownership Voucher sign entry (Manufacturer A part). If sign is valid, the Device trusts the Ownership Voucher's Device GUID, Device info and next public key (Distributor B).
    * The Device can verify that Device GUID is identical to his GUID. So Ownership Voucher is build to this Device.
    * The Device verifies Distributor B sign and trusts next public key (Retailer C).
    * The Device verifies Retailer C sign and trusts next public key (Owner D). It is the last Ownership Voucher entry, then Owner D is the current Owner.
    * The Device challenges Onboarding server to verify that server has current Owner private key. If it has, Device authenticates Onboarding server as its legit communication endpoint.
    * The Onboarding server authenticates Device with EAT (Entity Attestation Token) mechanism. It trusts Device public key with Ownership Voucher's OVDevCertChainOrNull field.

    


# Ownership Voucher and identity
The Ownership Voucher does not provide identity info. Someone can prove his Ownership Voucher belonging with its private key. But it is not possible to identify an (Intermediate) owner only with Ownership Voucher.







*****