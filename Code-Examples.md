![Logo](docs/images/CraterDogLogo.png)

### Importing the Modules
The following code shows a typical set of imports for using the _Bali Digital Notary™_ and how to initialize the notary API.
```
// import required modules
const debug = 1;  // debug level: [0..3]
const bali = require('bali-component-framework').api(debug);
const account = bali.tag();  // new account
const directory = 'config/';  // for testing purposes only
const notary = require('bali-digital-notary').test(account, directory, debug);
```

### Generating a Notary Key
The following code shows how to generate a new notary key and its associated public key. Notice that this code must be run within an asynchronous function since it makes calls on the notary API which is also an asynchronous API.
```
// generate a new notary key and associated public key
const publicKey = await notary.generateKey();

// print the public key to the console as a document
console.log(publicKey.toString());
[
    $publicKey: '2Z71M0RGP17V41897B84S9W2Q7FL9KX25JJQTL3XRJKZJ3TKCTK0'
    $algorithms: [
        $digest: "SHA512"
        $signature: "ED25519"
    ]
](
    $type: /bali/notary/Certificate/v1
    $tag: #W9Q9Z8Z971RPQJ2WFQ0YHZVWPGPZDJ6T
    $version: v1
    $permissions: /bali/permissions/public/v1
    $previous: none
)
```

### Creating the Associated Notary Certificate
The following code shows how to notarize the new public key using the new notary key to create the notarized certificate. Notice that this code too must be run within an asynchronous function since it makes calls on the notary API.
```
// notarize the public key to create the notary certificate
const certificate = await notary.notarizeDocument(publicKey);

// print the notarized certificate to the console as a document
console.log(certificate.toString());
[
    $protocol: v2
    $timestamp: <2020-01-28T17:04:09.098>
    $account: #QSKT1QTJ2FZ5B7F2XSYL7RYWXX2AMRSK
    $content: [
        $publicKey: '2Z71M0RGP17V41897B84S9W2Q7FL9KX25JJQTL3XRJKZJ3TKCTK0'
        $algorithms: [
            $digest: "SHA512"
            $signature: "ED25519"
        ]
    ](
        $type: /bali/notary/Certificate/v1
        $tag: #W9Q9Z8Z971RPQJ2WFQ0YHZVWPGPZDJ6T
        $version: v1
        $permissions: /bali/permissions/public/v1
        $previous: none
    )
    $certificate: none
    $signature: '
        29CVW5H00JS6Y52J175RLX0QM8D3QX9X5G140KQ0ZWAGP88AJXWKZ75AC7TX
        WKF58CLH5LT3Z4TRXQ2MCKZS3V610RGLPCBYFQ0D030
    '
]($type: /bali/notary/Document/v1)
```

### Activating the Notary Key
The following code shows how to activate a new notary key using its associated notarized certificate. Again, this code must be run within an asynchronous function since it makes calls on the notary API.
```
// activate the notary key using its certificate
var citation = await notary.activateKey(certificate);

// print the certificate citation to the console as a document
console.log(citation.toString());
[
    $protocol: v2
    $tag: #W9Q9Z8Z971RPQJ2WFQ0YHZVWPGPZDJ6T
    $version: v1
    $digest: '
        K2DHXQVZBB30H2N1091D70219LH6G69BK6T2GW6YBT7TPBYFPSN26W6SMG7S
        SA10ZBYDN1SSMXZBX1AX08Q93JQ5PQVWCZBWVQ94DBH
    '
]($type: /bali/notary/Citation/v1)
```

### Notarizing a Document
The following code shows how to create and notarize a transaction document. Again, this code must be run within an asynchronous function since it makes calls on the notary API.
```
// create a transaction
var transaction = bali.catalog({
    $timestamp: bali.moment(),  // now
    $consumer: bali.text('Derk Norton'),
    $merchant: bali.reference('https://www.starbucks.com/'),
    $amount: 4.95
}, {
    $type: bali.component('/starbucks/types/Transaction/v2.3'),
    $tag: bali.tag(),
    $version: bali.version(),
    $permissions: bali.component('/bali/permissions/Public/v1'),
    $previous: bali.NONE
});

// notarize the transaction with the private notary key
transaction = await notary.notarizeDocument(transaction);

// print the notarized transaction to the console as a document
console.log(transaction.toString());
[
    $protocol: v2
    $timestamp: <2020-01-28T17:04:09.174>
    $account: #QSKT1QTJ2FZ5B7F2XSYL7RYWXX2AMRSK
    $content: [
        $timestamp: <2020-01-28T17:04:09.171>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95
    ](
        $type: /starbucks/types/Transaction/v2.3
        $tag: #7544JH021G78LVD8D1CV292ZZWQFD938
        $version: v1
        $permissions: /bali/permissions/Public/v1
        $previous: none
    )
    $certificate: [
        $protocol: v2
        $tag: #W9Q9Z8Z971RPQJ2WFQ0YHZVWPGPZDJ6T
        $version: v1
        $digest: '
            K2DHXQVZBB30H2N1091D70219LH6G69BK6T2GW6YBT7TPBYFPSN26W6SMG7S
            SA10ZBYDN1SSMXZBX1AX08Q93JQ5PQVWCZBWVQ94DBH
        '
    ]($type: /bali/notary/Citation/v1)
    $signature: '
        XWVVP2ZAG3SJVRX3FS13N9AKDTAH9J3NZ10P23BC432K6HVXZL7BZ27SC779
        5DXT5GB5HVNWBTCV1GBWY2A5C9YT42F03ZJBH2J2T28
    '
]($type: /bali/notary/Document/v1)
```

### Validating a Notarized Document
The following code shows how to verify the authenticity of a notarized document. Again, this code must be run within an asynchronous function.
```
// prove the notarized transaction is authentic using the public key
var result = await notary.validDocument(transaction, certificate);
console.log(result);
true
```

### Citing a Notarized Document
The following code shows how to create a citation to a document. Again, this code must be run within an asynchronous function.
```
// generate a document citation for the notarized transaction
citation = await notary.citeDocument(transaction);

// print the transaction citation to the console as a document
console.log(citation.toString());
[
    $protocol: v2
    $tag: #7544JH021G78LVD8D1CV292ZZWQFD938
    $version: v1
    $digest: '
        LH88BFK8DSFB2YXGHL3KA1S8BHT9S3MD07124KZMJW15GP8K8TCC4WD1NT9W
        RY52LAKRB065DCTW3VYT4TMX7F4H89TNDZ6F954Q090
    '
]($type: /bali/notary/Citation/v1)
```

### Validating a Document Citation
The following code shows how to verify that the document cited by a citation has not changed since it was cited. Again, this code must be run within an asynchronous function.
```
// prove the notarized document matches the document citation
result = await notary.citationMatches(citation, transaction);
console.log(result);
true
```
