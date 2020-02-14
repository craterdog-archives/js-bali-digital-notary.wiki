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

### Private Notary Keys
Most of the digital notary interface functions involve the use of the private notary key.
This includes the following functions:
 * `generateKey()` - This function generates a new private notary key and its associated public key that will is
returned wrapped in a public certificate.
 * `activateKey(certificate)` - This function uses the specified notarized public certificate to activate the
private notary key.  The public key wrapped by the public certificate must be the one associated with the private
notary key.
 * `generateCredentials(salt)` - This function generates a notarized credentials document containing the
specified random salt value. The credentials can be used to authenticate a client with the Bali Nebula™.
 * `notarizeDocument(content)` - This function digitally signs the specified document content using the private
notary key. The resulting document contains the content along with a document citation to the public certificate
that can be used to validate the signature, and the signature itself.
 * `validDocument(document, certificate)` - This function determines whether or not the notary seal on the
specified notarized document is valid with respect to the specified public certificate.
 * `refreshKey()` - This function refreshes the current private notary key, replacing it with a new private notary
key. The corresponding new public certificate that has been notarized using the **old** private notary key is
returned. By notarizing the new certificate using the old notary key, a _chain of authenticity_ is maintained
across all versions of the notary key. A notary key should be refreshed after about 100 notarization operations.
 * `forgetKey()` - This function erases all traces of the private notary key and its associated public certificate.

### Public Certificates
A subset of the full digital notary interface provided by this module is for client applications that only need
to be able to perform the security functions that involve public certificates and keyless hashing algorithms.
This includes the following functions:
 * `validDocument(document, certificate)` - This function uses the specified public certificate to determine the
authenticity of the specified notarized document.
 * `citeDocument(document)` - This function returns a document citation to the specified notarized document. The
citation contains a digital digest of the document so that it can be used later on to prove that the document
has not be modified in any way.
 * `citationMatches(citation, document)` - This function determines whether or not the specified citation matches
the specified notarized document.

Since no private notary key is required by these functions, the software security module (SSM) may be used to
implement them without the need for generating a private notary key.

Also note that any notarized document may be validated even after the private notary key that notarized it has
been destroyed. Only the associated public certificate is required for validation and the public certificates
live forever in the Bali Nebula™.

