<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### A Quick Example
The easiest way to understand notarized documents is to look an example:
```
[
    $protocol: v2
    $timestamp: <2020-02-02T16:26:45.477>
    $account: #A7NYL25P7179Z1HH7NCHF0XPWANF47VM
    $content: [
        $timestamp: <2020-02-02T16:26:45.469>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95($currency: $USD)
    ](
        $type: /starbucks/types/Transaction/v2.3
        $tag: #HSPJ9GJ347D6D294YS0R6TQW33GDCSRS
        $version: v1
        $permissions: /bali/permissions/Public/v1
        $previous: none
    )
    $certificate: [
        $protocol: v2
        $tag: #PY2TPFXM3TFM57Q5QW13CCPNKANX74VY
        $version: v1
        $digest: '
            D4V07V6RBGBV6GSJM54AZMQW6P73B3KT3M26RN3TM74X184GNDDKY0TMA9AM
            0594SNB0QYVPT2M9YGR83DM29F0FT0NGHCACNRFCG58
        '
    ]($type: /bali/notary/Citation/v1)
    $signature: '
        S0YQ9Q5JYJMAFCGR39BV0JN7JQ1LJWCFR8D4QK761SVZ1S80AKNVNBR54VB9
        WBS080MYA7N443WD4SVDA32814QD03TFG623NV91T0H
    '
]($type: /bali/notary/Document/v1)
```

Notice that the notarized document has the following primary attributes:
 * `$protocol` - This attribute captures the version of the notary protocol that was used to digitally sign
the document.
 * `$timestamp` - This attribute records the date and time (in UTC) the document was digitally signed.
 * `$account` - This attribute is a unique tag for the account that owns the document.
 * `$content` - This attribute is the component that makes up the main content of the document being digitally
signed. It can even be another notarized document that is nested inside the main document implying that the
original document was signed multiple times using different notary keys.
 * `$certificate` - This attribute is a document citation that references the public notary certificate which
can be used to validate the authenticity of the digitally signed document.
 * `$signature` - This attribute is a digital signature of the document that was created using the private
notary key of the party that digitally signed the document.

The last two attributes make up the _notary seal_ which can be used to verify the authenticity of the notarized
document at any time using the notary certificate referenced by the `$certificate` attribute. If the citation
references a different notary certificate, or the contents of the notarized document have been modified since
it was digitally signed, the `$signature` attribute will not match and the notarized document is not authentic.
