![Logo](docs/images/CraterDogLogo.png)

### Importing the Modules
The following code shows a typical set of imports for using the _Bali Digital Notary™_ and how to initialize the notary API.
```
// import required modules
const debug = 1;  // debug level: [0..3]
const bali = require('bali-component-framework').api(debug);
const account = bali.tag();  // new account
const directory = 'config/';
const api = require('bali-digital-notary');
const securityModule = api.ssm(directory, debug);
const notary = api.notary(securityModule, account, directory, debug);
```

### Generating a Notary Key
The following code shows how to generate a new notary key and its associated public key. Notice that this code must be run within an asynchronous function since it makes calls on the notary API which is also an asynchronous API.
```
// generate a new notary key and associated public key
const publicKey = await notary.generateKey();

// print the public key to the console as a document
console.log(publicKey.toString());
[
    $protocol: v2
    $timestamp: <2019-11-25T20:36:36.038>
    $account: #V6LZ2B8WVXAZ0ZLLLQGAZPSHCX9GYYJB
    $publicKey: '6N83N0VR6MQ9XKGF45G63AP72BV4Y17DTVM4T45ADA07X0VA395H'
](
    $type: /bali/notary/Certificate/v1
    $tag: #S1VK1G2LXS1N50P6C4VF9J4XDW25BXHJ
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
    $document: [
        $protocol: v2
        $timestamp: <2019-11-25T20:36:36.038>
        $account: #V6LZ2B8WVXAZ0ZLLLQGAZPSHCX9GYYJB
        $publicKey: '6N83N0VR6MQ9XKGF45G63AP72BV4Y17DTVM4T45ADA07X0VA395H'
    ](
        $type: /bali/notary/Certificate/v1
        $tag: #S1VK1G2LXS1N50P6C4VF9J4XDW25BXHJ
        $version: v1
        $permissions: /bali/permissions/public/v1
        $previous: none
    )
    $protocol: v2
    $timestamp: <2019-11-25T20:36:36.052>
    $certificate: none
    $signature: '
        BCN6MC0X7MLVSQL6QPGZ5K1AWJW7DNWT110DNVLJ0MF73ZG823V7AB30TPF6
        GLSMC3FGACDVA7590L3RQZ1LCMQPFZN2G980S0QP21H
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
    $timestamp: <2019-11-25T20:36:36.119>
    $tag: #S1VK1G2LXS1N50P6C4VF9J4XDW25BXHJ
    $version: v1
    $digest: '
        MT4SRCNT2RC6VJMKM2A3FT0PCFWPC59A7CQ7XSGN7K4TK81DN4PZR4X1PDQH
        N0SFR518XKBQ2MKDP8DND0GQML1F221D3KYZTM466N0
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
    $document: [
        $timestamp: <2019-11-25T20:36:36.124>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95
    ](
        $type: /starbucks/types/Transaction/v2.3
        $tag: #35B2P4GNB32R5AD6HL984NNMRMKLNM0A
        $version: v1
        $permissions: /bali/permissions/Public/v1
        $previous: none
    )
    $protocol: v2
    $timestamp: <2019-11-25T20:36:36.127>
    $certificate: [
        $protocol: v2
        $timestamp: <2019-11-25T20:36:36.119>
        $tag: #S1VK1G2LXS1N50P6C4VF9J4XDW25BXHJ
        $version: v1
        $digest: '
            MT4SRCNT2RC6VJMKM2A3FT0PCFWPC59A7CQ7XSGN7K4TK81DN4PZR4X1PDQH
            N0SFR518XKBQ2MKDP8DND0GQML1F221D3KYZTM466N0
        '
    ]($type: /bali/notary/Citation/v1)
    $signature: '
        Z5Y6Z2D608KT4R4MV39KTTH5VFKKLFLKMFJ0NQGRWB567HA0DSNTAA0LGP4C
        PXRTBBDS379JBVRHBP00V2XFG3MQ71DS38F2KY0X42R
    '
]($type: /bali/notary/Document/v1)
```

### Validating a Notarized Document
The following code shows how to verify the authenticity of a notarized document. Again, this code must be run within an asynchronous function.
```
// prove the notarized transaction is authentic using the public key
var result = await notary.validDocument(transaction, publicKey);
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
    $timestamp: <2019-11-25T20:36:36.200>
    $tag: #35B2P4GNB32R5AD6HL984NNMRMKLNM0A
    $version: v1
    $digest: '
        301RF01FS4K3HBYPAF0DSJ4SW1KN3KZSACRSYDFKA2RFHC55W8TT4436LH3V
        GR23R6LZTPC2M7F08BYZ9JK1PHJKW0ZGYZFWYL81JBH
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
