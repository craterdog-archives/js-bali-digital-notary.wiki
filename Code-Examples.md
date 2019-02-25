### A Quick Example
The following _NodeJS_ session shows a simple example covering a typical scenario using the _Bali Digital Notary™_.
```
// import required modules
const bali = require('bali-component-framework');
const notary = require('bali-digital-notary').api();

// generate a new public-private key pair
const certificateDocument = notary.generateKeys();
console.log('certificate document: ' + certificateDocument);
certificate document: [
    $protocol: v1
    $timestamp: <2019-02-25T17:41:21.174>
    $component: [
        $protocol: v1
        $timestamp: <2019-02-25T17:41:21.171>
        $publicKey: '
            0KFPZ709GH7GP10R97WN2TBWAQ34YBL3MSJX24LNZBB63ZPAC7VLWL01FFBM
            B4H6K9HHR6WZ0ZZ4DBWGLB5AD0AZDTX7XPR8CVV3M64S
        '
    ](
        $tag: #2K8XAFAD3BXZ5FJHN573Q2P36SANJRQQ
        $version: v2
    )
    $citation: [
        $protocol: v1
        $timestamp: <2019-02-25T17:41:21.173>
        $tag: #2K8XAFAD3BXZ5FJHN573Q2P36SANJRQQ
        $version: v2
    ]
    $signature: '
        612H4830RT4MQKGD3FBQR2C1Y0QCKVSRSFWYP3Z7297GWTL72AVWSXS33W12
        204XQZ6VJR7FCV3L7P0GNM44ZVP8D5BJXRCBDYSNR2RW5KPJQ7CJ98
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
transaction document: [
    $protocol: v1
    $timestamp: <2019-02-25T17:41:21.239>
    $component: [
        $transactionId: #ZA1RK1MBLGLNAW5Q1485QNP873GRJXHV
        $timestamp: <2019-02-25T17:41:21.230>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95
    ](
        $tag: #3MZHTNWY9RWA1WMTW5MSLPDAK8347F9Q
        $version: v1
    )
    $citation: [
        $protocol: v1
        $timestamp: <2019-02-25T17:41:21.182>
        $tag: #2K8XAFAD3BXZ5FJHN573Q2P36SANJRQQ
        $version: v2
        $digest: '
            PYSQPZF6L1X7D4HD3SS7M1VL43B8ACZDBCXMHGWN491J43MDZH52RWWAPKRH
            8TY5SCSP6BF6RB1KXZGPC28PP5RW9X6BF1W46HMC1S0
        '
    ]
    $signature: '
        61304880ZC8CGFN3C9BWAP0LMXD3K91QN0CQ4562MQZWY9SM9H4BRV53D5BH
        4880MJMVT5Z8SQC9XM7VDB575V3B1A66393BRDFW67K4LBQ8A688FA6H
    '
]

// prove the notarized transaction is authentic using the notary certificate
notary.documentIsValid(transactionDocument, notaryCertificate);
true

// generate a document citation for the notarized transaction
const transactionCitation = notary.citeDocument(transactionDocument);
console.log('transaction citation: ' + transactionCitation);
transaction citation: [
    $protocol: v1
    $timestamp: <2019-02-25T17:41:21.281>
    $tag: #3MZHTNWY9RWA1WMTW5MSLPDAK8347F9Q
    $version: v1
    $digest: '
        CQ34T25435X7D0GCALQ4YV3FVD09P20AZ2N3TN0250XAKA3SRVT2QRA09KYM
        CYM68BSXT3F73WWRDKL2P5WX819K7WLJS800A42X9CH
    '
]

// prove the notarized document matches the document citation
notary.documentMatches(transactionDocument, transactionCitation);
true
```
