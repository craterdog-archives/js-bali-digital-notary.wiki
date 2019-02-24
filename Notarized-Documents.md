### Notarized Documents

### A Quick Example
The easiest way to understand notarized documents is to look some examples:
```
[
    $protocol: v1
    $previous: [
        $protocol: v1
        $tag: #3K3AFLJNYQ2M3VKFGL3JJYY9CYV5BHSL
        $version: v2.3
        $digest: '
            JB2NG73VTB957T9TZWT44KRZVQ467KWJ2MSJYT6YW2RQAYQMSR861XGM5ZCD
            CPNJYR612SJT9RFKHA9YZ5DJMLYC7N3127AY4QDVJ38
        '
    ]
    $component: [
        $transactionId: #7CX9WQ0MNDKL65H12KYA1LB3XYB02VDR
        $timestamp: <2019-02-23T00:50:50.185>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95
    ](
        $tag: #3K3AFLJNYQ2M3VKFGL3JJYY9CYV5BHSL
        $version: v2.4
    )
    $citation: [
        $protocol: v1
        $tag: #5ZP0WTWWDZGKKX7PRTNB6AJMQYZFPGN8
        $version: v1
        $digest: '
            G7FB3NQZV3PY1D7ZLPGYTK68VLPPL4HD1F3RA3LT4X9LKDG87SN404PZCNQ6
            PQM0AA6L3JNJR5WX0S2QP31V7WG6FBJKRXDZWW27F30
        '
    ]
    $signature: '
        612H4880P8VKT9SQW5TZNQ901T5DMWTJ83MYM5WMGB5T9MP8YV47XN1XXMAH
        481F8LA94F2HMG7QHMJYFY2B832B2BZ0VW7FCQ62WB4QK9TX2DGFK0
    '
]
```

Notice that the notarized document has the three main attributes discussed above: the component being notarized; a digital signature created by the private notary key; and a document citation to the public notary certificate that can be used to validate the notarized document.

And speaking of document citations, we can create a document citation for the example notarized document:
```
[
    $protocol: v1
    $tag: #3K3AFLJNYQ2M3VKFGL3JJYY9CYV5BHSL
    $version: v2.4
    $digest: '
        SAYP6H5KLZK12FCTZ4G8VT416WBMRW5VCS6V5ALX7LZD1Y6X7SYTT0FPRRAP
        ZAG8A5V0FBKCC0J0AFT21J654RLQNMF3PNX2FKH4VK0
    '
```

Notice that both the notarized document and each document citation contains a `$protocol` attribute. This is the version of the notarization protocol used by the notary that created the notarized document and document citations.

