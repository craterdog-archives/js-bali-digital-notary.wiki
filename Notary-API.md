### Digital Notary Architecture
The following diagram shows the architecture of the digital notary project.
![Architecture](https://raw.githubusercontent.com/craterdog-bali/js-bali-digital-notary/master/docs/images/DigitalNotaryArchitecture.png)

The notary API provides a unified interface into the digital notary that allows a client application to perform common digital notarization functions including:
 * digitally notarize (sign) a document using a private key such that the authenticity of the notarized document can be proven later on
 * verify the notary seal (digital signature) on a notarized document using the public certificate that corresponds to the private key that notarized the document
 * create a document citation that references a notarized document in a way that ensures the document cannot change later on without the changes being detected
 * verify that a cited document hasn't changed since the document citation was created
 * encrypt a message using a public certificate
 * decrypting a message using the private key that corresponds to the public certificate that encrypted it

The implementation of these functions is divided into modules, one for the functions that use a public certificate, and the other for the functions that require access to the private key.

A [_hardware security module_](https://en.wikipedia.org/wiki/Hardware_security_module) (HSM) protects the private key in tamper-proof hardware that is physically separated from the rest of the digital notary and client application by an [_air gap_](https://en.wikipedia.org/wiki/Air_gap_(networking)). This prevents any rogue software running in an application from gaining access to the private key.

Notice, that the diagram also shows a "mock HSM" that can be used for testing purposes but should **never** be used in a production application.

And finally, over time, the security protocol used by the digital notary module will likely evolve due to security issues being addressed in specific algorithms or as larger key sizes become necessary. The notary API supports the ability to add new versions of the protocol while still handling public certificate based requests that depend on earlier versions of the protocol.  All private key based requests must use the latest version of the protocol to enforce maximum security compliance.

The current version (v1) of the notary protocol uses the following algorithms:
```
notary.CURVE = 'prime256v1';  // AKA 'secp256r1'
notary.DIGEST = 'sha512';
notary.SIGNATURE = 'sha512';
notary.CIPHER = 'aes-256-gcm';
```

### Digital Notary Interface
The following UML class diagram shows the details of each function provided by the notary API.
![Interface](https://raw.githubusercontent.com/craterdog-bali/js-bali-digital-notary/master/docs/images/DigitalNotaryInterface.png)

It also shows the attributes associated with some of the key component types that make up the API. Note, in reality, there are no corresponding JavaScript classes for these component types. Rather, each is implemented using a `bali.Catalog` class with the specified attributes. Also, the diagram shows the `NotaryCertificate` inheriting from the `NotarizedDocument`. In reality, the `NotaryCertificate` is just an example of a `NotarizedDocument` whose component attribute is another `bali.Catalog` with the attributes shown.
