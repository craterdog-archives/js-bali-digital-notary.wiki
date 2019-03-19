### Digital Notary Architecture
The following diagram shows the architecture of the digital notary project.
![Architecture](https://raw.githubusercontent.com/craterdog-bali/js-bali-digital-notary/master/docs/images/DigitalNotaryArchitecture.png)

The _Notary API_ provides a unified interface into a _Bali Digital Notary™_ that allows a client application to perform common digital notarization functions including the following:
 * Digitally _notarize_ (sign) a document using a private _notary key_ such that the authenticity of the notarized document can be verified by anyone at a later time.
 * Verify that the _notary seal_ (digital signature) on a notarized document is authentic using the publicly available _notary certificate_ that corresponds to the private notary key used to notarized the document.
 * Create a _document citation_ that references a notarized document in a way that ensures that the document cannot be modified without the changes being detected.
 * Verify that a cited document hasn't changed since the document citation was created.
 * Encrypt a document using the publicly available notary certificate associated with the intended recipient of the document.
 * Decrypt an encrypted document using your private notary key that corresponds to the publicly available notary certificate that encrypted the document.

The implementation of these functions is provided by security modules:
 * **Hardware Security Module (HSM)** - This module implements all of the security functions in a separate, tamper-proof hardware device. The private notary key is generated on this device and never leaves this device.
 * **Software Security Module (SSM)** - This module is implemented as a software library and provides all of the same security functions as the HSM including key management. Since it is in a software library, it is vulnerable to attack and should only be used for testing purposes.

Over time, the security protocol used by the digital notary modules will likely evolve due to security issues being addressed in specific algorithms or as larger key sizes become necessary. The notary API supports the ability to add new versions of the protocol while still handling notary certificate based requests that depend on earlier versions of the protocol.  All private notary key based requests must use the latest version of the protocol to enforce maximum security compliance.

The current version (v1) of the notary protocol uses the following algorithms:
```
v1: [
    $curve: "prime256v1"  -- AKA "secp256r1"
    $digest: "sha512"
    $signature: "sha512"
    $cipher: "aes-256-gcm"
]
```

### Digital Notary Interface
The following UML class diagram shows the details of each function provided by the notary API.
![Interface](https://raw.githubusercontent.com/craterdog-bali/js-bali-digital-notary/master/docs/images/DigitalNotaryInterface.png)

It also shows the attributes associated with some of the key component types that make up the API. Note, in reality, there are no corresponding JavaScript classes for these component types. Rather, each is implemented using a `bali.Catalog` class with the specified attributes. Also, the diagram shows the `NotaryCertificate` inheriting from the `NotarizedDocument`. In reality, the `NotaryCertificate` is just an example of a `NotarizedDocument` whose component attribute is another `bali.Catalog` with the attributes shown.

### Public Certificate Interface
A subset of the full digital notary interface is provided by this module for client applications that only need to be able to perform the security functions that involve publicly available notary certificates and keyless hashing algorithms. This includes the following functions:
 * `citeDocument(document)`
 * `citationMatches(citation, document)`
 * `documentIsValid(document, certificate)`
 * `encryptDocument(document, certificate)`

Since no private notary key is involved the software security module (SSM) is used to implement this interface. This allows services running in the cloud to use it without the need for a hardware security module (HSM).
