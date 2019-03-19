### Importing the Modules
The following code shows a typical set of imports for using the _Bali Digital Notary™_.
```
// import required modules
const bali = require('bali-component-framework');
const account = getAccount() || bali.tag();  // new account
const notary = require('bali-digital-notary').api(account);
```

### Generating a Notary Key
The following code shows how to initialize the API and generate a new notary key. Notice that this code must be run within an asynchronous function since it makes calls on the notary API which is also an asynchronous API.
```
// initialize the notary API
await notary.initializeAPI();

// generate a new notary key
const certificateDocument = await notary.generateKey();

// print the notary certificate document to the console as a Bali document
console.log('certificate document: ' + certificateDocument);
  certificate document: [
      $protocol: v1
      $timestamp: <2019-02-26T20:08:01.291>
      $document: [
          $protocol: v1
          $timestamp: <2019-02-26T20:08:01.288>
          $account: #7R5ZRFQPFXFWWBMSSLS317ZBF9M7SH6F
          $publicKey: '
              0JJ9103APWMBRR34Q9YBT50JK8B9X50B33HFA73J259SL51X9YRCZM6CX8Y6
              14SATAA96D718LST0MFJAX8APJM8FNLB85HHBZ0STWS7
          '
      ](
          $tag: #80VM8RQKFZ07LF9Y3G334LMD4PW6JZ3P
          $version: v1
      )
      $signature: '
          612H4880K38RF3CLDQNFLBCRR6NGKNR6V273Y0P3ZD0SFALAY9GY932V27A0
          480NB20T3SPAGQ7XAYTT3DY4X97R6AYRM5YBS8J877QSZRAZQX4SF0
      '
  ]

// extract the notary certificate
const notaryCertificate = certificateDocument.getValue('$document');

// print the notary certificate to the console as a Bali document
console.log('notary certificate: ' + notaryCertificate);
  notary certificate: [
        $protocol: v1
        $timestamp: <2019-02-26T20:08:01.288>
        $account: #7R5ZRFQPFXFWWBMSSLS317ZBF9M7SH6F
        $publicKey: '
            0JJ9103APWMBRR34Q9YBT50JK8B9X50B33HFA73J259SL51X9YRCZM6CX8Y6
            14SATAA96D718LST0MFJAX8APJM8FNLB85HHBZ0STWS7
        '
    ](
        $tag: #80VM8RQKFZ07LF9Y3G334LMD4PW6JZ3P
        $version: v1
    )
```

### Notarizing a Document
The following code shows how to create and notarize a transaction document. Notice that this code too must be run within an asynchronous function since it makes calls on the notary API.
```
// create a transaction
const transaction = bali.catalog({
    $transactionId: bali.tag(),  // generate a new unique tag
    $timestamp: bali.moment(),  // now
    $consumer: bali.text('Derk Norton'),
    $merchant: bali.reference('https://www.starbucks.com/'),
    $amount: 4.95
});

// notarize the transaction with the private notary key
const transactionDocument = await notary.notarizeDocument(transaction);

// print the notarized transaction document to the console as a Bali document
console.log('transaction document: ' + transactionDocument);
  transaction document: [
      $protocol: v1
      $timestamp: <2019-02-26T20:08:01.357>
      $document: [
          $transactionId: #GSMXFXH8P1G8V3NB999882MGM87R7WNQ
          $timestamp: <2019-02-26T20:08:01.346>
          $consumer: "Derk Norton"
          $merchant: <https://www.starbucks.com/>
          $amount: 4.95
      ](
          $tag: #1W6MM5AXMLG0LND1X73A1T458X3AD1GB
          $version: v1
      )
      $citation: [
          $protocol: v1
          $timestamp: <2019-02-26T20:08:01.304>
          $tag: #80VM8RQKFZ07LF9Y3G334LMD4PW6JZ3P
          $version: v1
          $digest: '
              BS6STNVH69N759XF328YM98TQAXGZDRCP5KZFYNBW1CJS2R1ADM4F3V83183
              J4TWDH8VC7CD4H9YW5NBTN37M503HDMKP750L02Z460
          '
      ]
      $signature: '
          61204803X8XBKZA0H9NKDX6HY8FGT29JM76CPWCFV03VA5WHGMHR45KJ7W12
          0QRA6V5DP8L4ZGHLP5VWTX7KKSKRCFKHF87QPH0ZBHJ531N7XGGC
      '
  ]
```

### Verifying a Notarized Document
The following code shows how to verify the authenticity of a notarized document. Again, this code must be run within an asynchronous function.
```
// prove the notarized transaction is authentic using the notary certificate
await notary.documentIsValid(transactionDocument, notaryCertificate);
  true
```

### Citing a Notarized Document
The following code shows how to create a citation to a document. Again, this code must be run within an asynchronous function.
```
// generate a document citation for the notarized transaction
const transactionCitation = await notary.citeDocument(transactionDocument);

// print the transaction citation to the console as a Bali document
console.log('transaction citation: ' + transactionCitation);
  transaction citation: [
      $protocol: v1
      $timestamp: <2019-02-26T20:08:01.387>
      $tag: #1W6MM5AXMLG0LND1X73A1T458X3AD1GB
      $version: v1
      $digest: '
          2CXJ3KC3Q8GW4K4CTN775T64J4KNZ97SY7DBFWCFMP0YHRZ313PRVRMFPT0Q
          T5RBDGLYXB3RCX7K6H40G374NFYZRKFC22JS2ZHK3R8
      '
  ]
```

### Verifying a Document Citation
The following code shows how to verify that the document cited by a citation has not changed since it was cited. Again, this code must be run within an asynchronous function.
```
// prove the notarized document matches the document citation
await notary.citationMatches(transactionCitation, transactionDocument);
  true
```

### Encrypting a Document
The following code shows how to encrypt a document using the public notary certificate of the account that will be able to decrypt it. Again, this code must be run within an asynchronous function.
```
// encrypt a document using the public key in the notary certificate
var document = bali.text('This is a top secret document! Shhh...');
const aem = await notary.encryptDocument(document, notaryCertificate);

// print the authenticated encrypted message (AEM) to the console as a Bali document
console.log('aem: ' + aem);
  aem: [
      $protocol: v1
      $timestamp: <2019-02-26T20:30:13.751>
      $seed: '
          0HP12TQNZ45NPDN64QCQZ4CQVPZ9MTNP2G8C7F02R27JDTDTSTXV3TV3X7KJ
          60F3XMPDDQSA7X835C26YZW0NG4BBSA0ZWND6V9HKYBT
      '
      $iv: 'JBR39S3YNCTJBBKGM75H'
      $auth: '3WSR2V2D2Z27S8803FRMTW9T3R'
      $ciphertext: '
          D9GVJWZLRLP0ZCFTAGQXK8ZYLZACV815BC5LBXANV9AG8WQNP7MVHVPT3YR7
          1H0
      '
  ]
```

### Decrypting an Encrypted Document
The following code shows how to decrypt an [authenticated encrypted message](https://en.wikipedia.org/wiki/Authenticated_encryption) (AEM) using the private notary key associated with the public notary certificate that was used to encrypt it. Again, this code must be run within an asynchronous function.
```
// decrypt the authenticated encrypted document using the private notary key
document = await notary.decryptDocument(aem);

// print the decrypted document to the console as a Bali document
console.log('document: ' + document);
  document: "This is a top secret document! Shhh..."
```
