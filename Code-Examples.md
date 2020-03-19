<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Importing the Modules
The following code shows how to import the _Bali Digital Notary™_ package and how to initialize the notary API.
```
const debug = 1;  // debug level: [0..3]
const bali = require('bali-component-framework').api(debug);
const account = bali.tag();  // new account
const directory = 'config/';  // for testing purposes only
const notary = require('bali-digital-notary').test(account, directory, debug);
```
The `debug` level can be set to one of the following values:
 * 0 - no logging to `console.log` or `console.error` will occur
 * 1 - exceptions will be logged to `console.error`
 * 2 - additional validation of arguments passed into the API will occur
 * 3 - detailed information will be logged to `console.log`

Note that the above example uses a **test** version of the digital notary. The actual statements required
depends on whether the code resides in a client application or if it is part of a secure service.

#### Client Application
When implementing a client application that uses a BLE enabled hardware security module (HSM) use the
following declarations:
```
const hsm = require('bali-hsm-proxy').proxy(directory, debug);  // hardware security module proxy
const notary = require('bali-digital-notary').notary(hsm, account, directory, debug);
```

#### Service Implementation
When implementing a secure remote service use something like the following declarations:
```
const notary = require('bali-digital-notary').service(debug);
```

### Generating a Notary Key
The following code examples show how to generate a new _notary key_ and its associated _public key_.
```
const publicKey = await notary.generateKey();
console.log('public key: ' + publicKey);
```
This code (and **all** code in these examples) must be run within an **asynchronous** function since it makes
calls on the notary API which is also an asynchronous API. The _notary key_ is kept private within the digital notary
object whereas the _public key_ is returned within a _catalog_ component wrapper.

The resulting public key is displayed below in _[Bali Document Notation](https://github.com/craterdog-bali/js-bali-component-framework/wiki/Document-Notation)™_.
```
public key: [
    $publicKey: 'D2BH3YMSGP1K1DAPFWN4HKFQ8TVD531HNJ899VX14P7Y1F7ZFBL0'
    $algorithms: [
        $digest: "SHA512"
        $signature: "ED25519"
    ]
](
    $type: /bali/notary/Certificate/v1
    $tag: #PY2TPFXM3TFM57Q5QW13CCPNKANX74VY
    $version: v1
    $permissions: /bali/permissions/public/v1
    $previous: none
)
```

### Creating the Associated Public Certificate
The next code examples show how to _notarize_ the new public key using the new notary key to create a _public certificate_.
```
const certificate = await notary.notarizeDocument(publicKey);
console.log('certificate: ' + certificate);
```

The resulting notarized public certificate is displayed below.
```
certificate: [
    $protocol: v2
    $timestamp: <2020-02-02T16:26:45.402>
    $account: #A7NYL25P7179Z1HH7NCHF0XPWANF47VM
    $content: [
        $publicKey: 'D2BH3YMSGP1K1DAPFWN4HKFQ8TVD531HNJ899VX14P7Y1F7ZFBL0'
        $algorithms: [
            $digest: "SHA512"
            $signature: "ED25519"
        ]
    ](
        $type: /bali/notary/Certificate/v1
        $tag: #PY2TPFXM3TFM57Q5QW13CCPNKANX74VY
        $version: v1
        $permissions: /bali/permissions/public/v1
        $previous: none
    )
    $certificate: none
    $signature: '
        8V20KTJN2LMN5TG3L89WZQ8HLX6R2JL80FHMH2B5JV2TQ1X49WF1CZLDPXT1
        A0RFB9V09GWP33X0LYQQA5MQKC2D2ZFVSLD4ANTXY20
    '
]($type: /bali/notary/Document/v1)
```
Notice that the component containing the public key has been embedded as the content within a _document_ that contains
additional information about the _account_ that owns the document, and a _digital signature_ that can be used to verify the
authenticity of the document using the embedded public key.

### Activating the Notary Key
A notary key must be _activated_ using its associated notarized public certificate before it can be used to
notarize additional documents. The next example shows how to do this.
```
var citation = await notary.activateKey(certificate);
console.log('certificate citation: ' + citation);
```

A _document citation_ referencing the public certificate is returned. It is displayed below.
```
certificate citation: [
    $protocol: v2
    $tag: #PY2TPFXM3TFM57Q5QW13CCPNKANX74VY
    $version: v1
    $digest: '
        D4V07V6RBGBV6GSJM54AZMQW6P73B3KT3M26RN3TM74X184GNDDKY0TMA9AM
        0594SNB0QYVPT2M9YGR83DM29F0FT0NGHCACNRFCG58
    '
]($type: /bali/notary/Citation/v1)
```
Each document citation contains attributes describing the version of the _security protocol_ used to create the
citation, the _unique tag_ and _version string_ for the cited document, and a _digital digest_ (fingerprint) of the
cited document that can be used to verify that the document has not been modified or corrupted since it was
created. If even a single character in the cited document is changed, the digital digest in the document citation
won't match.

### Notarizing a Document
The next code example shows how to create and notarize an example transaction document. First, we create a new catalog
component using a JavaScript object containing the attributes that define the transaction.
```
const catalog = bali.catalog({
    $timestamp: bali.moment(),  // now
    $consumer: bali.text('Derk Norton'),
    $merchant: bali.reference('https://www.starbucks.com/'),
    $amount: bali.component('4.95($currency: $USD)')
}, {
    $type: bali.component('/starbucks/types/Transaction/v2.3'),
    $tag: bali.tag(),
    $version: bali.version(),
    $permissions: bali.component('/bali/permissions/Public/v1'),
    $previous: bali.NONE
});
```
The catalog is also _parameterized_ using a second JavaScript object containing standard attributes that are required
by all documents that are to be notarized. These include the _type_ of document, the _unique tag_ and _version
string_ that identify the document, a named reference to the _permissions_ that define who is allowed to access
the document, and finally, a citation to the previous version of the document if one exists (in this case it doesn't).

Once we have defined a catalog component containing the transaction information, we can notarize it as follows.
```
const transaction = await notary.notarizeDocument(catalog);
console.log('transaction: ' + transaction);
```

The result is a notarized document.
```
transaction: [
    $protocol: v2
    $timestamp: <2020-02-02T16:26:45.477>
    $account: #A7NYL25P7179Z1HH7NCHF0XPWANF47VM
    $content: [
        $timestamp: <2020-02-02T16:26:45.469>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95($currency: $USD)
    ](
        $type: /starbucks/types/Transaction/v2.3
        $tag: #HSPJ9GJ347D6D294YS0R6TQW33GDCSRS
        $version: v1
        $permissions: /bali/permissions/Public/v1
        $previous: none
    )
    $certificate: [
        $protocol: v2
        $tag: #PY2TPFXM3TFM57Q5QW13CCPNKANX74VY
        $version: v1
        $digest: '
            D4V07V6RBGBV6GSJM54AZMQW6P73B3KT3M26RN3TM74X184GNDDKY0TMA9AM
            0594SNB0QYVPT2M9YGR83DM29F0FT0NGHCACNRFCG58
        '
    ]($type: /bali/notary/Citation/v1)
    $signature: '
        S0YQ9Q5JYJMAFCGR39BV0JN7JQ1LJWCFR8D4QK761SVZ1S80AKNVNBR54VB9
        WBS080MYA7N443WD4SVDA32814QD03TFG623NV91T0H
    '
]($type: /bali/notary/Document/v1)
```
Notice that the structure of this notarized document is the same as the notarized public certificate. However,
in this document, the `$certificate` attribute contains a document citation to the public certificate that can be
used to validate the _digital signature_ on this document.

In the notarized public certificate, the `$certificate` attribute was set to `none` since it is not possible to create
a document citation to a document before that document exists and in the case of the notarized public certificate,
that document would be attempting to cite itself.

### Validating a Notarized Document
Now let's look at how one goes about validating a notarized document.
```
const isValid = await notary.validDocument(transaction, certificate);
console.log('is valid: ' + isValid);
```
It's very easy, we just pass to the notary the notarized document for the transaction, along with the notarized
public certificate cited within the transaction document. The digital notary knows how to use the public key within
the public certificate to validate the digital signature within the transaction document. Because the public
certificate is the same one that was generated and notarized by our digital notary, the signature should be valid.

```
is valid: true
```
And it is.

### Citing a Notarized Document
Just as we have a document citation to our notarized public certificate, we can create a document citation to our
newly notarized transaction document.
```
citation = await notary.citeDocument(transaction);
console.log('transaction citation: ' + citation);

```

The resulting document citation for the transaction is displayed below.
```
transaction citation: [
    $protocol: v2
    $tag: #HSPJ9GJ347D6D294YS0R6TQW33GDCSRS
    $version: v1
    $digest: '
        4N4VC1SWN3VWWX3QDH0AJD1MNQ7MNPK7VX0RHLLV376B5RZML0Q7Z05SAR11
        2PJFZXMX5JSTZ9R5XRHRQMXG95BRWTB74LYXTAXT1P8
    '
]($type: /bali/notary/Citation/v1)
```
It has the same attributes as any other document citation including the citation for our public certificate.
The values of the identifying attributes and the digital digest are different of course since it is citing a different document.

### Validating a Document Citation
Similar to using a public certificate to validate the digital signature in a notarized document, we can use the digital digest in a document citation to verify that the cited document has not been modified.
```
const citationMatches = await notary.citationMatches(citation, transaction);
console.log('citation matches: ' + citationMatches);
```
In this case, the document citation and cited document are passed to the digital notary to see if it matches.

```
citation matches: true
```
Which of course it does.
