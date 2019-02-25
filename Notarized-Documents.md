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

Notice that the notarized document has the following primary attributes:
 * `$protocol` - This attribute captures the version of the notary protocol that was used to notarized the document.
 * `$timestamp` - This attribute records the date and time (in UTC) the document was notarized.
 * `$previous` - This optional attribute is a document citation that references the previous version of the notarized document.
 * `$component` - This attribute is the Bali component that makes up the main content of the document being notarized. It can even be another notarized document that is nested inside the main document implying that the original document was notarized multiple times using different notary keys.
 * `$citation` - This attribute is a document citation that references the public notary certificate which can be used to validate the authenticity of the notarized document.
 * `$signature` - This attribute is a digital signature of the document that was created using the private notary key of the party that notarized the document.

The last two attributes make up the _notary seal_ which can be used to verify the authenticity of the document at any time using the notary certificate referenced by the `$citation` attribute. If the citation reference a different notary certificate, or the contents of the notarized document have been modified since it was notarized, the `$signature` attribute will not match and the notarized document is not authentic.
