![Logo](docs/images/CraterDogLogo.png)

### A Quick Example
The easiest way to understand document citations is to look an example:
```
[
    $protocol: v2
    $timestamp: <2019-11-25T20:36:36.200>
    $tag: #35B2P4GNB32R5AD6HL984NNMRMKLNM0A
    $version: v1
    $digest: '
        301RF01FS4K3HBYPAF0DSJ4SW1KN3KZSACRSYDFKA2RFHC55W8TT4436LH3V
        GR23R6LZTPC2M7F08BYZ9JK1PHJKW0ZGYZFWYL81JBH
    '
]($type: /bali/notary/Citation/v1)
```

Document citations are used to reference a notarized document in a way that ensures that the notarized document cannot be changed after the citation was created without the changes being detected. Each document citation has the following primary attributes:
 * `$protocol` - This attribute captures the version of the notary protocol that was used to generate the citation.
 * `$timestamp` - This attribute records the date and time (in UTC) the document citation was generated.
 * `$tag` - This attribute uniquely identifies the cited document.
 * `$version` - This attribute determines which version of the notarized document was cited.
 * `$digest` - This attribute captures a unique _fingerprint_ for the cited document that can be reproduced at any time to verify that the contents of the document have not changed.

The digital notary uses a special algorithm when generating the `$digest` attribute that makes it so that if even a single character is changed in the referenced document, the `$digest` attributes is completely different.
