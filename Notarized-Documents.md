### Notarized Documents

### A Quick Example
The easiest way to understand notarized documents is to look some examples:
```
[
    $protocol: v1
    $timestamp: <2019-02-24T22:41:18.843>
    $previous: [
        $protocol: v1
        $tag: #ZFZAGZK4LGVB8PM5CSJXZFAVHQ2QBKNQ
        $version: v2.3
        $digest: '
            JB2NG73VTB957T9TZWT44KRZVQ467KWJ2MSJYT6YW2RQAYQMSR861XGM5ZCD
            CPNJYR612SJT9RFKHA9YZ5DJMLYC7N3127AY4QDVJ38
        '
    ]
    $component: [
        $transactionId: #3FB7S7B9NN2YTDXWDHJFJ69MXRQCV2AD
        $timestamp: <2019-02-24T22:41:18.837>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95
    ](
        $tag: #ZFZAGZK4LGVB8PM5CSJXZFAVHQ2QBKNQ
        $version: v2.4
    )
    $citation: [
        $protocol: v1
        $timestamp: <2019-02-24T22:41:18.821>
        $tag: #DGVDRJJ51V2QM87FP6F5V79BTJ2G4VTG
        $version: v1
        $digest: '
            S3DD79Q1TBFKC4C6J7GZXP8KB6TFFT210CFLA82H5M90X7GBAP2SXLGP0XSZ
            CPNAV3FZRBQR1GD5994PJ3A5FLVYXY1SGLKSAZWJYRH
        '
    ]
    $signature: '
        61304880VZ3Y2Y6X9NWQMSCMQ4PBZACNRZPB8L1HDC9P4ZK4SZZAR3CMZFC0
        4880V18C2VJL19B15SHXJVMVZYZ0V6CSZVF00ZV21DPFAQSYJCGGPPNH
    '
]
```

Notice that the notarized document has the three main attributes discussed above: the component being notarized; a digital signature created by the private notary key; and a document citation to the public notary certificate that can be used to validate the notarized document.

