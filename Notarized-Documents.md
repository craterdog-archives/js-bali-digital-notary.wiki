### A Quick Example
The easiest way to understand notarized documents is to look an example:
```
[
    $protocol: v1
    $timestamp: <2019-02-24T22:45:24.056>
    $previous: [
        $protocol: v1
        $timestamp: <2019-02-24T22:41:18.843>
        $tag: #N214BBTBG3ABM842X3LZS9VPHYRQ9A6G
        $version: v2.3
        $digest: '
            JB2NG73VTB957T9TZWT44KRZVQ467KWJ2MSJYT6YW2RQAYQMSR861XGM5ZCD
            CPNJYR612SJT9RFKHA9YZ5DJMLYC7N3127AY4QDVJ38
        '
    ]
    $component: [
        $transactionId: #P8PPV06MGMR45Y4CZ32PGXVY24PQH9N0
        $timestamp: <2019-02-24T22:45:24.046>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95
    ](
        $tag: #N214BBTBG3ABM842X3LZS9VPHYRQ9A6G
        $version: v2.4
    )
    $citation: [
        $protocol: v1
        $timestamp: <2019-02-24T22:45:24.039>
        $tag: #RL7CFBLB3G122K2A73H4FG9467V4SPJZ
        $version: v1
        $digest: '
            XLL3Y7XYG31FYSF6QHWCAMASKFVFVATJHM2LSD5NX1X037D23458AA67ZNPK
            5C4CATMY9059DQD0AGQVC2B8LZPYLJB8SCF7YWCM0B0
        '
    ]
    $signature: '
        61204803X8YAPMZDXPMPD2VS1DKJ5PYKJ04QTNM48GKYKNWYKDZ3Y64K8012
        0W334HN5B95V5N4QVZD1438R7SD3F0PMFGJGK9K7PQVKS25QZ7K5
    '
]
```

Notice that the notarized document has the following main attributes:
 * `$protocol` - the version of the notary protocol used to notarized the document
 * `$timestamp` - a timestamp of when the document was notarized
 * `$previous` - an optional document citation to the previous version of the notarized document
 * `$component` - the component being notarized
 * `$citation` - a document citation to the public notary certificate that can be used to validate the notarized document
 * `$signature` - a digital signature created by the private notary key

The last two attributes make up the _notary seal_ which can be used to verify the authenticity of the document.


