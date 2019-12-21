![Logo](docs/images/CraterDogLogo.png)

### Importing the Modules
The following code shows a typical set of imports for using the _Bali Digital Notary™_ and how to initialize the notary API.
```
// import required modules
const debug = 1;  // debug level: [0..3]
const bali = require('bali-component-framework').api(debug);
const account = bali.tag();  // new account
const directory = 'config/';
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
    $publicKey: 'H455JS1F8JVBHB818FTWJ7CNNASFYWMD6M7XC9FHYAV5WKXHTZS0'
    $algorithms: [
        $digest: "SHA512"
        $signature: "ED25519"
    ]
](
    $type: /bali/notary/Certificate/v1
    $tag: #WBZ68SY27FX18LDRYZZRNNXGYVMC7YVJ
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
    $timestamp: <2019-12-21T02:17:31.745>
    $account: #3XXFZZ3B3QG4FZGYK2GT44Y4FXAY9T65
    $content: [
        $publicKey: 'H455JS1F8JVBHB818FTWJ7CNNASFYWMD6M7XC9FHYAV5WKXHTZS0'
        $algorithms: [
            $digest: "SHA512"
            $signature: "ED25519"
        ]
    ](
        $type: /bali/notary/Certificate/v1
        $tag: #WBZ68SY27FX18LDRYZZRNNXGYVMC7YVJ
        $version: v1
        $permissions: /bali/permissions/public/v1
        $previous: none
    )
    $certificate: none
    $signature: '
        6J7955DN9A76DMQWKBKJJWZ18T0RRP0S3W71NFYMG1LV73BPJGBG407HGG28
        YY4N53HJF8YR046KHJ632BTYDDT4WCN08HKKX528Y1R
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
    $timestamp: <2019-12-21T02:17:31.805>
    $tag: #WBZ68SY27FX18LDRYZZRNNXGYVMC7YVJ
    $version: v1
    $digest: '
        7LPLV7DN5G8S20VFZPWWQLK37C2NK780WR6SMMMTYCB6VHG06FYSR7KPXM6L
        B3VTLL38SLVFSQ0TTPLKPG2T7K6HQ5KVSAZLD3ZLGC0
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
    $timestamp: <2019-12-21T02:17:31.812>
    $account: #3XXFZZ3B3QG4FZGYK2GT44Y4FXAY9T65
    $content: [
        $timestamp: <2019-12-21T02:17:31.810>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95
    ](
        $type: /starbucks/types/Transaction/v2.3
        $tag: #3A4P7GH73WSHRR5JM2J9V20R7STQ7K37
        $version: v1
        $permissions: /bali/permissions/Public/v1
        $previous: none
    )
    $certificate: [
        $protocol: v2
        $timestamp: <2019-12-21T02:17:31.805>
        $tag: #WBZ68SY27FX18LDRYZZRNNXGYVMC7YVJ
        $version: v1
        $digest: '
            7LPLV7DN5G8S20VFZPWWQLK37C2NK780WR6SMMMTYCB6VHG06FYSR7KPXM6L
            B3VTLL38SLVFSQ0TTPLKPG2T7K6HQ5KVSAZLD3ZLGC0
        '
    ]($type: /bali/notary/Citation/v1)
    $signature: '
        6LZY8QLB051Q8VMR9M9G2HGBYS8GCXY5WD03QXZB9T20L5FQ7KQ5XYYSSK7M
        79YGCX3BVYM5XN2428JLD8RHPFSJQHHP1YDTC8D0A2H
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

// print the transaction ciation to the console as a document
console.log(citation.toString());
[
    $protocol: v2
    $timestamp: <2019-12-21T02:17:31.897>
    $tag: #3A4P7GH73WSHRR5JM2J9V20R7STQ7K37
    $version: v1
    $digest: '
        D3BP1BDW40SAF4M4Q9QP8SFNSQGJBBGG60J7VLFGYR670Y06Q321WQCYBRS7
        L30G0CZZ2C8628V7VVHA4WMNA25Y1743L7LG1FKM918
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
