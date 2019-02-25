### A Quick Example
The following _NodeJS_ session shows a simple example covering a typical scenario using the _Bali Digital Notary™_.
```
// import required modules
const bali = require('bali-component-framework');
const notary = require('bali-digital-notary').api('test/config/');

// generate a new public-private key pair
const certificateDocument = notary.generateKeys();
console.log('certificate document: ' + certificateDocument);
  certificate document: [
      $protocol: v1
      $timestamp: <2019-02-25T16:36:59.121>
      $previous: [
          $protocol: v1
          $timestamp: <2019-02-25T13:54:36.094>
          $tag: #QAT7A2LG4VKF44WXHTB1WL1Z883H0CSW
          $version: v1
          $digest: '
              97TQ2QWT0NKHMVC6K3P0DCF841M58FNK6YP42T6PRCSA2FMX8ZNPVGPC2RPA
              KADFV8AH2VRC3PG0AAVQ4T9DFCYK0JJ2VXV06YFGCH8
          '
      ]
      $component: [
          $protocol: v1
          $timestamp: <2019-02-25T16:36:59.120>
          $publicKey: '
              0JTA3HBT66A31DJ90N60WZJK4H68PFX69ZGQ9B0R5MRNT9VWWK02XMKFHF53
              D1N2JXAP9Z9JFW52RSRS9QLW9N91RCZ5QNWPMF8D1WT8
          '
      ]($tag: #AZA36FSNS28Z639GXZ5AK67CBFQ7HCSX, $version: v2)
      $citation: [
          $protocol: v1
          $timestamp: <2019-02-25T13:54:36.094>
          $tag: #QAT7A2LG4VKF44WXHTB1WL1Z883H0CSW
          $version: v1
          $digest: '
              97TQ2QWT0NKHMVC6K3P0DCF841M58FNK6YP42T6PRCSA2FMX8ZNPVGPC2RPA
              KADFV8AH2VRC3PG0AAVQ4T9DFCYK0JJ2VXV06YFGCH8
          '
      ]
      $signature: '
          6120481FX9RWQWLY02R1LHN7VSQTYNND0KYV5DNDB13YTTMFWBBFP9RMYC12
          07ZSTTW1GKFC8FVV34HNRRJJPSA7V8ZC51KVW3YC2G413FBVTRPJ
      '
  ]

// extract the notary certificate
const notaryCertificate = certificateDocument.getValue('$component');

// create a transaction
const transaction = bali.catalog({
    $transactionId: bali.tag(),  // generate a new unique tag
    $timestamp: bali.moment(),  // now
    $consumer: bali.text('Derk Norton'),
    $merchant: bali.reference('https://www.starbucks.com/'),
    $amount: 4.95
});

// notarize the transaction with the private notary key
const transactionDocument = notary.notarizeDocument(transaction);
console.log('transaction document: ' + transactionDocument);

// prove the notarized transaction is authentic using the notary certificate
notary.documentIsValid(transactionDocument, notaryCertificate);

// generate a document citation for the notarized transaction
const transactionCitation = notary.citeDocument(transactionDocument);
console.log('transaction citation: ' + transactionCitation);

// prove the notarized document matches the document citation
notary.documentMatches(transactionDocument, transactionCitation);

```
