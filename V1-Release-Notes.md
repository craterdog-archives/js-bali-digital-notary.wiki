<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### [Version 1.12.2](https://www.npmjs.com/package/bali-digital-notary/v/1.12.2)
 * Updated the version of the dependency on the `bali-component-framework` to `1.15.0`.

### [Version 1.12.1](https://www.npmjs.com/package/bali-digital-notary/v/1.12.1)
 * Updated the version of the dependency on the `bali-component-framework` to `1.14.1`.

### [Version 1.12.0](https://www.npmjs.com/package/bali-digital-notary/v/1.12.0)
 * Updated the version of the dependency on the `bali-component-framework` to `1.14.0`.
 * Changed the signature of the `notary.signComponent()` function to `notary.notarizeDocument()` to make it higher level.

### [Version 1.11.0](https://www.npmjs.com/package/bali-digital-notary/v/1.11.0)
 * Updated the version of the dependency on the `bali-component-framework` to `1.13.1`.
 * Changed the `notary.documentIsValid()` function to `notary.documentValid()` to be consistent with security module API.
 * Split the `notary.generateKey()` function into two parts:
   * `notary.generateKey()` => unnotarizedCertificate
   * `notary.activateKey(notarizedCertificate)` => certificateCitation
 * Added a `bali.automaton` to enforce the state transitions including:
   * `$keyless` => `$pending` on `bali.generateKey()`
   * `$pending` => `$enabled` on `bali.activateKey()`
   * `$enabled` => `$keyless` on `bali.forgetKey()`

### [Version 1.10.0](https://www.npmjs.com/package/bali-digital-notary/v/1.10.0)
 * Changed `accountId` to `accountTag` since it does not contain a version number.

### [Version 1.9.0](https://www.npmjs.com/package/bali-digital-notary/v/1.9.0)
 * Moved the `v1/HSM` module to a new `bali-hsm-proxy` package.

### [Version 1.8.12](https://www.npmjs.com/package/bali-digital-notary/v/1.8.12)
 * Updated the version of the dependency on the `bali-component-framework` to `1.12.3`.

### [Version 1.8.11](https://www.npmjs.com/package/bali-digital-notary/v/1.8.11)
 * Updated the version of the dependency on the `bali-component-framework` to `1.12.2`.

### [Version 1.8.10](https://www.npmjs.com/package/bali-digital-notary/v/1.8.10)
 * Added calls to `bali.exception()` in each `v1/SSM` and `v1/HSM` function that catches exceptions.

### [Version 1.8.9](https://www.npmjs.com/package/bali-digital-notary/v/1.8.9)
 * Updated the dependencies to support version `1.12.0` of the `bali-component-framework`.

### [Version 1.8.8](https://www.npmjs.com/package/bali-digital-notary/v/1.8.8)
 * Removed the `HSM` dependency from the `index.js` file so that the packaging works with pure javascript.

### [Version 1.8.7](https://www.npmjs.com/package/bali-digital-notary/v/1.8.7)
 * Replaced the ed25519 library with a pure javascript version so that it will run in the cloud.

### [Version 1.8.6](https://www.npmjs.com/package/bali-digital-notary/v/1.8.6)
 * Fixed an attribute name in the rotateKeys exception structure.
 * Crystalized the relationship between a `DigitalNotary` and its security module.

### [Version 1.8.5](https://www.npmjs.com/package/bali-digital-notary/v/1.8.5)
 * Moved some `await` calls into `try-catch` blocks.

### [Version 1.8.4](https://www.npmjs.com/package/bali-digital-notary/v/1.8.4)
 * Removed encryption capabilities since they are really not used.
 * Changed the signing algorithm to `Ed25519` for better performance and simplicity on the remote HSM device.
 * Refactored the security module interface slightly to agree with the current hardware prototype.
 * Fixed a small bug in the api() parameter validation.
 * Added dependency on the bluetooth low energy (BLE) central library.
 * Had to switch to `abandonware/noble` to get round-trip to HSM working.
 * Added the ability to process requests that are longer than the maximum MTU of 512.
 * Fixed bug in `HSM.generateKey()` where the previous secret key was not getting passed during regeneration.
 * Split the generateKeys() function into separate functions for generating and rotating keys.

### [Version 1.8.3](https://www.npmjs.com/package/bali-digital-notary/v/1.8.3)
 * Changed the signature for the `notary.documentIsValid()` function to take the unwrapped certificate instead of the notarized document version of the certificate.

### [Version 1.8.2](https://www.npmjs.com/package/bali-digital-notary/v/1.8.2)
 * Refactored the `SSM` and `HSM` modules to only depend on primitive types so that it will be easier to implement the real hardware security module.
 * Fine tuned the protocol selection to use the specified security module if it's version matches the version required.

### [Version 1.8.1](https://www.npmjs.com/package/bali-digital-notary/v/1.8.1)
 * Replaced symbols with global names for attributes that require a global namespace.

### [Version 1.8.0](https://www.npmjs.com/package/bali-digital-notary/v/1.8.0)
 * Changed the `certificate` parameter type from a bare catalog to a notarized document since a certificate is not consistent without its signature.

### [Version 1.7.1](https://www.npmjs.com/package/bali-digital-notary/v/1.7.1)
 * Renamed `account` parameters to `accountId` to avoid confusion with the account information.

### [Version 1.7.0](https://www.npmjs.com/package/bali-digital-notary/v/1.7.0)
 * Centralized the parameter checking functionality into the `notary.DigitalNotary` module and removed the debug flag from the HSM and SSM modules.
 * Renamed some of the API functions that deal with components so that the names reflect this.

### [Version 1.6.7](https://www.npmjs.com/package/bali-digital-notary/v/1.6.7)
 * Added unit test to validate a certificate after key regeneration.

### [Version 1.6.6](https://www.npmjs.com/package/bali-digital-notary/v/1.6.6)
 * Removed the need to call the `notary.initializeAPI()` function explicitly. It is now called automatically as needed.

### [Version 1.6.5](https://www.npmjs.com/package/bali-digital-notary/v/1.6.5)
 * Moved the `$previous` and `$permissions` document attributes into the parameters for the document. This way they are available to the end client after the notary seal has been validated and removed.

### [Version 1.6.4](https://www.npmjs.com/package/bali-digital-notary/v/1.6.4)
 * Added an optional `permissions` parameter to `notary.notarizeDocument()`. This parameter specifies a citation to a document that contains the permissions for accessing the new document. If no permissions are specified, the new document is available to anyone.

### [Version 1.6.3](https://www.npmjs.com/package/bali-digital-notary/v/1.6.3)
 * Changed the `.ndoc` suffix for documents to `.bali` since there is no difference in format at this point.

### [Version 1.6.2](https://www.npmjs.com/package/bali-digital-notary/v/1.6.2)
 * Renamed `notary.publicAPI()` back to `notary.api()` since it represents the full API not just the public API.

### [Version 1.6.1](https://www.npmjs.com/package/bali-digital-notary/v/1.6.1)
 * Fixed a typo in the README.md file.
 * Added missing documentation to the index.js file. 
 * Refactored the digital notary API to provide two separate APIs: one public API that does not depend on a key pair; and one private that does.
 * Created software security module (SSM) and hardware security module (HSM) modules that implement identical interfaces. The SSM can be used for testing or for a service running in the cloud.  The HSM is for use by a local client.

### [Version 1.6.0](https://www.npmjs.com/package/bali-digital-notary/v/1.6.0)
 * Modified the notary API to be asynchronous since it depends on an external device (the HSM).
 * Added robust argument validation to the notary API and integrated with the latest version of the `bali.exception()` interface.
 * Added an optional `debug` parameter to the `notary.api()` function that turns on exception logging.
 * Changed `notary.supportedProtocols()` function to `notary.getProtocols()` to be consistent with the function naming convention.

### [Version 1.5.0](https://www.npmjs.com/package/bali-digital-notary/v/1.5.0)
 * Removed the leading `#` character from the filenames generated from tags to make them more URL friendly. Since this changes the underlying filestructure naming conventions the package version was bumped to 1.5.0.

### [Version 1.4.8](https://www.npmjs.com/package/bali-digital-notary/v/1.4.8)
 * Updated the package dependency on the `bali-component-framework` package to version 1.9.6.

### [Version 1.4.7](https://www.npmjs.com/package/bali-digital-notary/v/1.4.7)
 * Updated the package dependency on the `bali-component-framework` package to version 1.9.5.
 * Cleaned up the configuration management (especially when a test directory is specified) to make it simpler.
 * Added an `account` tag parameter to the constructor for the API. The account tag will link each instance of the notary API to a specific paid account within the Bali Nebula™.

### [Version 1.4.4](https://www.npmjs.com/package/bali-digital-notary/v/1.4.4)
 * Refactored the code so that it will be easier to add new versions of the notary protocol and support multiple versions at the same time.

### [Version 1.4.3](https://www.npmjs.com/package/bali-digital-notary/v/1.4.3)
 * Updated the package dependency on the `bali-component-framework` package to version 1.9.4.
 * Removed the `V1` string from the `v1/` classes so that the version number isn't used in the `notary.DigitalNotary` method implementations.
 * Renamed the `$function` exception attribute to `$procedure` since it is a more general term for a function or method.

### [Version 1.4.2](https://www.npmjs.com/package/bali-digital-notary/v/1.4.2)
 * Updated the package dependency on the `bali-component-framework` package to version 1.9.3.
 * Replaced all `throw new Error()` statements with `throw bali.exception()` to make exception handling consistent throughout and much easier to understand what is causing an exception.
 * Removed the `bali.Reference` version of a document citation to simplify the module.
 * Changed `notary` interface to use components instead of strings. The generalized interface was nice but confusing since it mixed Bali and non-Bali objects.
 * Replaced the "one-off" `notary.NotarizedDocument` class with a `bali.Catalog` for consistency.
 * Changed format of test private key configuration to parameterize the '$tag' and '$version' attributes to be consistent with the public certificate format.
 * Split out `notary.notarizeComponent()` and `notary.citeDocument()` into two different functions.
 * Renamed some attributes in notarized documents. Also renamed `notary.notarizeComponent()` to `notary.notarizeDocument()`.

### [Version 1.4.1](https://www.npmjs.com/package/bali-digital-notary/v/1.4.1)
 * Updated the package dependency on the `bali-component-framework` package to version 1.9.2.
 * Added a top level `index.js` file that simplifies the exported API for the digital notary.
 * Hid the `notary.NotarizedDocument` class from the exported interface.
 * Integrated the `bali.Exception` class into this module for consistent exception handling.

### [Version 1.3.24](https://www.npmjs.com/package/bali-digital-notary/v/1.3.24)
 * Updated the package dependency on the `bali-component-framework` package to version 1.8.9.

### [Version 1.3.22](https://www.npmjs.com/package/bali-digital-notary/v/1.3.22)
 * Updated the package dependency on the `bali-component-framework` package to version 1.8.7.

### [Version 1.3.20](https://www.npmjs.com/package/bali-digital-notary/v/1.3.20)
 * Updated the package dependency on the `bali-component-framework` package to version 1.8.5.

### [Version 1.3.15](https://www.npmjs.com/package/bali-digital-notary/v/1.3.15)
 * Updated the package dependency on the `bali-component-framework` package to version 1.7.4.

### [Version 1.3.8](https://www.npmjs.com/package/bali-digital-notary/v/1.3.8)
 * Updated the package dependency on the `bali-component-framework` package to version 1.6.1.

### [Version 1.3.7](https://www.npmjs.com/package/bali-digital-notary/v/1.3.7)
 * Updated the package dependency on the `bali-component-framework` package to version 1.6.0.

### [Version 1.3.6](https://www.npmjs.com/package/bali-digital-notary/v/1.3.6)
 * Updated the package dependency on the `bali-component-framework` package to version 1.5.2.

### [Version 1.3.5](https://www.npmjs.com/package/bali-digital-notary/v/1.3.5)
 * Updated the package dependency on the `bali-component-framework` package to version 1.5.1.

### [Version 1.3.4](https://www.npmjs.com/package/bali-digital-notary/v/1.3.4)
 * Updated the package dependency on the `bali-component-framework` package to version 1.5.0.
 * Changed the packaging build plugin to `webpack` to handle ES6 features especially `const`.

### [Version 1.3.3](https://www.npmjs.com/package/bali-digital-notary/v/1.3.3)
 * Updated the package dependency on the `bali-component-framework` package to version 1.4.14.

### [Version 1.3.2](https://www.npmjs.com/package/bali-digital-notary/v/1.3.2)
 * Updated the package dependency on the `bali-component-framework` package to version 1.4.13.

### [Version 1.3.1](https://www.npmjs.com/package/bali-digital-notary/v/1.3.1)
 * Updated the package dependency on the `bali-component-framework` package to version 1.4.12.

### [Version 1.3.0](https://www.npmjs.com/package/bali-digital-notary/v/1.3.0)
 * Changed the elliptic curve algorithm to "prime256v1" also known as "secp256r1". The signature size changed from four lines to two but otherwise, the client code cannot tell the difference once new a new key and certificate have been generated.

### [Version 1.2.8](https://www.npmjs.com/package/bali-digital-notary/v/1.2.8)
 * Updated the package dependency on the `bali-component-framework` package to version 1.4.10.

### [Version 1.2.7](https://www.npmjs.com/package/bali-digital-notary/v/1.2.7)
 * Updated the package dependency on the `bali-component-framework` package to version 1.4.9.
 * The `ecdsa-with-SHA1` signature algorithm is no longer supported by the node/crypto module.  Changed it to use `sha512`.

### [Version 1.2.6](https://www.npmjs.com/package/bali-digital-notary/v/1.2.6)
 * Updated the package dependency on the `bali-component-framework` package to version 1.4.8.

### [Version 1.2.5](https://www.npmjs.com/package/bali-digital-notary/v/1.2.5)
 * Updated the package dependency on the `bali-component-framework` package to version 1.4.7.

### [Version 1.2.4](https://www.npmjs.com/package/bali-digital-notary/v/1.2.4)
 * Updated the package dependency on the `bali-component-framework` package to version 1.4.5.

### [Version 1.2.3](https://www.npmjs.com/package/bali-digital-notary/v/1.2.3)
 * Updated the package dependency on the `bali-component-framework` package to version 1.4.4.

### [Version 1.2.2](https://www.npmjs.com/package/bali-digital-notary/v/1.2.2)
 * Updated the package dependency on the `bali-component-framework` package to version 1.4.3.

### [Version 1.2.1](https://www.npmjs.com/package/bali-digital-notary/v/1.2.1)
 * Removed `notary.NotarizedDocument` from the index.js file.
 * Added a `notary.api.parseDocument(string)` method to the API to allow the importing of a NotarizedDocument from a string.

### [Version 1.2.0](https://www.npmjs.com/package/bali-digital-notary/v/1.2.0)
 * Refactored the notary interface and notary document format. A notarized document now has only a single notary seal and the document content is any string. This allows notarized documents to be nested.
 * Updated the package dependencies to the latests versions of each package.

### [Version 1.1.3](https://www.npmjs.com/package/bali-digital-notary/v/1.1.3)
 * Updated the package dependency on the `bali-component-framework` package to version 1.4.0.

### [Version 1.1.2](https://www.npmjs.com/package/bali-digital-notary/v/1.1.2)
 * Updated the package dependency for the `bali-component-framework` to version 1.3.0.

### [Version 1.1.1](https://www.npmjs.com/package/bali-digital-notary/v/1.1.1)
 * Simplified the README file.

### [Version 1.1.0](https://www.npmjs.com/package/bali-digital-notary/v/1.1.0)
 * This is the initial version of this package.
