### A Quick Example
The following _NodeJS_ session shows a simple example covering a typical scenario using the _Bali Digital Notary™_.
```
// import required modules
const bali = require('bali-component-framework');
const notary = require('bali-digital-notary').api('test/config/');

// generate a new public-private key pair
const certificateDocument = notary.generateKeys();
console.log('certificate document: ' + certificateDocument);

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
