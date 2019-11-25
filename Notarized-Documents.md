![Logo](docs/images/CraterDogLogo.png)

### A Quick Example
The easiest way to understand notarized documents is to look an example:
```
[
    $document: [
        $transaction: #VAWDRN6C4WPR2XLN9QKQYCW8HG6ATWJ7
        $timestamp: <2019-11-25T17:42:51.494>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95
    ](
        $type: /acme/types/Transaction/v2.3
        $tag: #ZRV1LQZ14GGH4Q35P65LAAYY8WWRM1KB
        $version: v1
        $permissions: /bali/permissions/public/v1
        $previous: none
    )
    $protocol: v2
    $timestamp: <2019-11-25T17:42:51.496>
    $certificate: [
        $protocol: v2
        $timestamp: <2019-11-25T17:42:51.424>
        $tag: #XQPCQCGT672MSQ5JMNLQLFDT7FG057RZ
        $version: v1
        $digest: '
            51XAL82XRCF5NBG3N182P0C97HFSYWGQZ4JFJ6HNN8AFQFR9JZXG7PFLRG8W
            3YAGVTV6PPH0KQADB62XN71126AZ0JXLJ4GZ510L4H8
        '
    ]($type: /bali/notary/Citation/v1)
    $signature: '
        YFCQ5MV0DSG6FMBXXV2GPF1F3FRV0T2Z4AWY93GZYFWZ901YRNPQAC7CNTA1
        MD2HWMVNYTZ5B8Y49KWVSH8LHMYZT25N6HNCCR9RT28
    '
]($type: /bali/notary/Document/v1)
```

Notice that the notarized document has the following primary attributes:
 * `$document` - This attribute is the document that makes up the main content being digitally signed. It can even be another notarized document that is nested inside the main document implying that the original document was signed multiple times using different notary keys.
 * `$protocol` - This attribute captures the version of the notary protocol that was used to digitally sign the document.
 * `$timestamp` - This attribute records the date and time (in UTC) the document was digitally signed.
 * `$certificate` - This attribute is a document citation that references the public notary certificate which can be used to validate the authenticity of the digitally signed document.
 * `$signature` - This attribute is a digital signature of the document that was created using the private notary key of the party that digitally signed the document.

The last two attributes make up the _notary seal_ which can be used to verify the authenticity of the notarized document at any time using the notary certificate referenced by the `$certificate` attribute. If the citation references a different notary certificate, or the contents of the notarized document have been modified since it was digitally signed, the `$signature` attribute will not match and the notarized document is not authentic.
