![Logo](docs/images/CraterDogLogo.png)

### Digital Notary Architecture
The following diagram shows the architecture of the digital notary project.
![Architecture](docs/images/DigitalNotaryArchitecture.png)

The _Notary API_ provides a unified interface into the _Bali Digital Notary™_ that allows a client application
to perform common digital notarization functions including the following:
 * Digitally sign a document using a private _notary key_ resulting in a _notarized document_ such that the
authenticity of the notarized document can be verified by anyone at a later time.
 * Verify that the _notary seal_ (digital signature) on a notarized document is authentic using the public
_certificate_ that corresponds to the private notary key used to sign the document.
 * Create a _document citation_ that _cites_ a notarized document in a way that ensures that the document
cannot be modified later on without the changes being detected.
 * Verify that a cited document hasn't changed since the document citation was created.

The implementation of these functions is provided by two types of security modules:
 * **Hardware Security Module (HSM)** - This module implements all of the security functions in a separate,
tamper-proof hardware device. The private notary key is generated on this device and never leaves it.
 * **Software Security Module (SSM)** - This module is implemented as a software library and provides all of
the same security functions as the HSM including key management. Since it is in a software library, it is
vulnerable to attack and should only be used on a **physically** secure server, or on a client device for
**testing** purposes only.

Over time, the security protocol used by the digital notary modules will likely evolve due to security issues
being addressed in specific algorithms or as larger key sizes become necessary. The notary API supports the
ability to add new versions of the protocol while still handling public certificate based requests that depend
on earlier versions of the protocol.  All private notary key based requests must use the latest version of the
protocol to enforce maximum security compliance.

The current version (v2) of the notary protocol uses the following algorithms:
```
[
    $digest: "sha512"
    $signature: "ed25519"
]
```
There are no existing documents that were notarized using previous versions of the notary protocol so they are
no longer supported.

### Digital Notary Interface
The following UML class diagram shows the details of each function provided by the notary API.
![Interface](docs/images/DigitalNotaryInterface.png)

It also shows the attributes associated with some of the key component types that make up the API. Note, in
reality, there are no corresponding JavaScript classes for these component types. Rather, each is implemented
using a `bali.catalog` component type with the specified attributes.

### Public Certificate Interface
A subset of the full digital notary interface is provided by this module for client applications that only need
to be able to perform the security functions that involve publicly available public certificates and keyless
hashing algorithms. This includes the following functions:
 * `validDocument(document, certificate)`
 * `citeDocument(document)`
 * `citationMatches(citation, document)`

Since no private notary key is involved the software security module (SSM) may be used to implement this
interface. This allows services running in the cloud to use it without the need for a hardware security module
(HSM).
