![Logo](docs/images/CraterDogLogo.png)

### Importing the Modules
The following code shows a typical set of imports for using the _Bali Digital Notary™_.
```
// import required modules
const bali = require('bali-component-framework');
const accountId = getAccountId() || bali.tag();  // new accountId
const notary = require('bali-digital-notary').api(accountId);
```

### Generating a Notary Key
The following code shows how to initialize the API and generate a new notary key. Notice that this code must be run within an asynchronous function since it makes calls on the notary API which is also an asynchronous API.
```
// generate a new notary key
const certificateDocument = await notary.generateKey();

// print the notary certificate document to the console as a Bali document
console.log('certificate document: ' + certificateDocument);
  certificate document: [
      $component: [
          $protocol: v1
          $timestamp: <2019-04-09T02:58:27.484>
          $accountId: #H86MAYLP8KS2M1T1J8XTFMR681569KLK
          $publicKey: '
              0LGVK1VZVDJ6XT20D6QYXHPVKP707NX6MTZBWBWKTLSW69WSFVKTPFT8S5ZH
              F5JVPT1Q50FKJPL9SK8M8QS8084ALQJBFP0QF0LK2G8R
          '
      ](
          $type: /bali/types/Certificate/v1
          $tag: #8S04J0PC7354M5LKBAYKZX42Z0TKMV35
          $version: v1
          $permissions: /bali/permissions/Public/v1
          $previous: none
      )
      $protocol: v1
      $timestamp: <2019-04-09T02:58:27.489>
      $certificate: none
      $signature: '
          6120480LFGL12PJMJLC8DKTJ1Z21JATGKJCH06R9FMZ9ZVF8D059XVWYD012
          05Z1TLVTKFWAJ580YHBRG6JFTT8VHKZM0666DSGPR1GRVSVWAFK6
      '
  ](
      $type: /bali/types/Document/v1
  )

// extract the notary certificate
const notaryCertificate = certificateDocument.getValue('$component');

// print the notary certificate to the console as a Bali document
console.log('notary certificate: ' + notaryCertificate);
  notary certificate: [
      $protocol: v1
      $timestamp: <2019-04-09T02:58:27.484>
      $accountId: #H86MAYLP8KS2M1T1J8XTFMR681569KLK
      $publicKey: '
          0LGVK1VZVDJ6XT20D6QYXHPVKP707NX6MTZBWBWKTLSW69WSFVKTPFT8S5ZH
          F5JVPT1Q50FKJPL9SK8M8QS8084ALQJBFP0QF0LK2G8R
      '
  ](
      $type: /bali/types/Certificate/v1
      $tag: #8S04J0PC7354M5LKBAYKZX42Z0TKMV35
      $version: v1
      $permissions: /bali/permissions/Public/v1
      $previous: none
  )
```

### Notarizing a Document
The following code shows how to create and notarize a transaction document. Notice that this code too must be run within an asynchronous function since it makes calls on the notary API.
```
// create a transaction
const transaction = bali.catalog({
    $timestamp: bali.moment(),  // now
    $consumer: bali.text('Derk Norton'),
    $merchant: bali.reference('https://www.starbucks.com/'),
    $amount: 4.95
}, bali.parameters({
    $type: bali.parse('/starbucks/types/Transaction/v2.3'),
    $tag: bali.tag(),
    $version: bali.version(),
    $permissions: bali.parse('/bali/permissions/Public/v1'),
    $previous: bali.NONE
}));

// notarize the transaction with the private notary key
const transactionDocument = await notary.signComponent(transaction);

// print the notarized transaction document to the console as a Bali document
console.log('transaction document: ' + transactionDocument);
  transaction document: [
      $component: [
          $timestamp: <2019-04-09T02:58:27.509>
          $consumer: "Derk Norton"
          $merchant: <https://www.starbucks.com/>
          $amount: 4.95
      ](
          $type: /starbucks/types/Transaction/v2.3
          $tag: #35D2JDFMXS34PA5MQASM5X09NK63JM9F
          $version: v1
          $permissions: /bali/permissions/Public/v1
          $previous: none
      )
      $protocol: v1
      $timestamp: <2019-04-09T02:58:27.512>
      $certificate: [
          $protocol: v1
          $timestamp: <2019-04-09T02:58:27.501>
          $tag: #8S04J0PC7354M5LKBAYKZX42Z0TKMV35
          $version: v1
          $digest: '
              A1VLWA97AZVPRCBLKT5SR00AMG4JY948RCYCLGZPVCCM0400HMAH48CJ2R7Q
              WAXV1N0TTGLQ1878DW05MYP18MQDSZ46VZWA0GDY828
          '
      ](
          $type: /bali/types/Citation/v1
      )
      $signature: '
          6120481SR3CJB39YNKD7VYWFJ42JCRXAQDCDY8GQAF1XWTJW6626D2S5Y412
          03PTBJQWNDBXJ78B06FX24A3SYCVNWQ6NHF01TXV3Y9P7Z5HV7T2
      '
  ](
      $type: /bali/types/Document/v1
  )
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
      $timestamp: <2019-04-09T02:58:27.522>
      $tag: #35D2JDFMXS34PA5MQASM5X09NK63JM9F
      $version: v1
      $digest: '
          1KWBJYPKBBVLPJQNVD1ZKHY35AA1JV560QXDBD1L4CS8R3SH02SVZBL9TFCW
          6AY2DZ4KZ0FVDK17QJXPVWX4CDZK958D5MVK78PT9M0
      '
  ](
      $type: /bali/types/Citation/v1
  )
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
// encrypt a message using the public key in the notary certificate
var message = bali.text('This is a top secret message! Shhh...');
const aem = await notary.encryptComponent(message, notaryCertificate);

// print the authenticated encrypted message (AEM) to the console as a Bali document
console.log('aem: ' + aem);
  aem: [
      $protocol: v1
      $timestamp: <2019-04-09T02:58:27.525>
      $seed: '
          0LMAMF296RKZN6LNJ2N75PZ45FCGHA109L64MSS3PYMHA9BAC4YK79J253CQ
          PRKJ9B45VQVSD7JF9DBWZQMX2AP7PYLWXNHH4NQH2DA5
      '
      $iv: 'PJ27FHFN0GB7GRABVVQH'
      $auth: '6Q5PGJ3FSDJ9GNRD7BD40AW8B4'
      $ciphertext: '
          KXJKL4PKS4CYBPNT25D7VT6RNBFL59TFBRQTDQTPM7RHY6GZY8MYLGW4FDN7
          WA8
      '
  ]($type: /bali/types/AEM/v1)
```

### Decrypting an Encrypted Document
The following code shows how to decrypt an [authenticated encrypted message](https://en.wikipedia.org/wiki/Authenticated_encryption) (AEM) using the private notary key associated with the public notary certificate that was used to encrypt it. Again, this code must be run within an asynchronous function.
```
// decrypt the authenticated encrypted message using the private notary key
message = await notary.decryptComponent(aem);

// print the decrypted message to the console as a Bali document
console.log('message: ' + message);
  message: "This is a top secret message! Shhh..."
```
