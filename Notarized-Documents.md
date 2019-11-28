![Logo](docs/images/CraterDogLogo.png)

### A Quick Example
The easiest way to understand notarized documents is to look an example:
```
[
    $content: [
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

Notice that the notarized document has the following primary attributes:
 * `$content` - This attribute is the component that makes up the main content of the document being digitally signed. It can even be another notarized document that is nested inside the main document implying that the original document was signed multiple times using different notary keys.
 * `$protocol` - This attribute captures the version of the notary protocol that was used to digitally sign the document.
 * `$timestamp` - This attribute records the date and time (in UTC) the document was digitally signed.
 * `$certificate` - This attribute is a document citation that references the public notary certificate which can be used to validate the authenticity of the digitally signed document.
 * `$signature` - This attribute is a digital signature of the document that was created using the private notary key of the party that digitally signed the document.

The last two attributes make up the _notary seal_ which can be used to verify the authenticity of the notarized document at any time using the notary certificate referenced by the `$certificate` attribute. If the citation references a different notary certificate, or the contents of the notarized document have been modified since it was digitally signed, the `$signature` attribute will not match and the notarized document is not authentic.
